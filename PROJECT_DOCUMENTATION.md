# Resilient Checkout API Documentation

Resilient Checkout API models an order flow in which a client can retry, buyers can compete for inventory, and a payment can be recorded even if checkout loses the response. The application uses PostgreSQL to coordinate stock reservations, deduplicate requests, and persist both orders and simulated payment outcomes.

## Architecture and source layout

The application is a single Spring Boot process with an HTTP API and a scheduled recovery job. It uses Spring MVC and Spring Security at the HTTP boundary, Spring Data JPA for orders and products, and JDBC for the advisory lock and payment ledger. PostgreSQL supplies the transaction and locking semantics. Flyway owns the schema, and Hibernate validates it at startup.

| Component | Responsibility |
| --- | --- |
| [`api`](src/main/java/com/example/order/api) | Validates requests, exposes catalog and order endpoints, and maps domain errors to HTTP problem details. |
| [`service`](src/main/java/com/example/order/service) | Coordinates checkout, applies payment outcomes, and adjusts inventory within the caller’s transaction. |
| [`domain`](src/main/java/com/example/order/domain) and [`repository`](src/main/java/com/example/order/repository) | Define order and product state, locking queries, customer-scoped lookups, and recovery queries. |
| [`integration`](src/main/java/com/example/order/integration) | Defines the payment gateway interface, implements the PostgreSQL-backed simulator, and applies Resilience4j retry and circuit breaker policies. |
| [`job`](src/main/java/com/example/order/job) | Finds eligible pending orders, claims them, and invokes reconciliation. |
| [`config`](src/main/java/com/example/order/config) | Sets up Basic authentication, validates recovery settings, and seeds the demo catalog. |
| [`exception`](src/main/java/com/example/order/exception) | Represents missing orders and products, stock shortages, and request-key conflicts. |
| [Migrations](src/main/resources/db/migration) and [tests](src/test/java/com/example/order) | Manage schema changes and verify application behavior. |

Java 21, Spring Boot 4.1.3, Resilience4j 2.3.0, and other build dependencies are defined in [`pom.xml`](pom.xml). The [Dockerfile](Dockerfile) packages the API in a Maven build stage and runs the JAR as a non-root user in a Java 21 runtime image. [Compose](docker-compose.yml) starts the API and PostgreSQL 15 for local use.

## HTTP API

| Method and route | Access | Behavior |
| --- | --- | --- |
| `GET /actuator/health` | Public | Reports overall application health. |
| `GET /actuator/health/readiness` | Public | Reports application readiness and database health. |
| `GET /api/products?page=0` | Basic auth | Lists 25 products per page, ordered by ID. Pages are zero-based and accepted through page 1000. |
| `POST /api/orders` | Basic auth | Creates an order or returns the existing order for a matching request key. |
| `GET /api/orders/{id}` | Basic auth | Returns the current order state for the authenticated owner. |

Checkout accepts `application/json` and requires an `Idempotency-Key` header of 1–128 ASCII letters, digits, periods, underscores, or hyphens. The request body requires a positive integer `productId` and an integer `quantity` from 1 to 100. The optional `paymentScenario` defaults to `SUCCESS`. The demo profile also enables `DECLINE` and `TIMEOUT_AFTER_CHARGE`. The customer ID comes from the authenticated principal.

```json
{
  "productId": 1,
  "quantity": 1,
  "paymentScenario": "TIMEOUT_AFTER_CHARGE"
}
```

The response includes the order ID, product ID, quantity, total, currency (`USD`), order status, payment reference, and timestamps. A new order returns `201 Created` and a `Location` header, including when the payment is pending or declined. A replay returns `200 OK` with the existing order’s current state. The HTTP status describes the order request, while the response body reports the payment outcome.

| Status | Meaning |
| --- | --- |
| `400 Bad Request` | Request validation failed or a demo-only scenario was requested outside the demo profile. |
| `401 Unauthorized` | A protected route was called without valid credentials. |
| `404 Not Found` | The product or order was absent, or the order belonged to a different customer. |
| `409 Conflict` | Available stock was insufficient, or a customer reused a key with different request details. |

Order and catalog access is stateless. Spring Security loads two configured users into an in-memory user store and encodes their passwords. Order lookup queries by both order ID and customer ID, so callers receive the same response for a missing order and another customer’s order.

## Checkout and transaction boundaries

1. **Reserve inventory.** [`OrderService`](src/main/java/com/example/order/service/OrderService.java) starts a transaction and acquires a PostgreSQL transaction-scoped advisory lock derived from the authenticated customer and request key. It checks for an existing order before attempting to reserve stock. A replay must match the product, quantity, and payment scenario. A matching replay returns without submitting another payment. Different customers have independent key namespaces.
2. **Save the pending order.** For a new request, [`InventoryService`](src/main/java/com/example/order/service/InventoryService.java) acquires a pessimistic write lock on the product row, checks stock, and deducts the quantity. The service calculates the order total with `BigDecimal`, saves the order as `PAYMENT_PENDING`, and schedules its first recovery attempt. The stock change and order insert commit together. If the transaction rolls back, both changes are rolled back.
3. **Submit payment after commit.** Checkout calls the simulator synchronously after the reservation transaction finishes. The order ID identifies the payment attempt. The simulator writes its outcome in an independent transaction, modeling the case where a provider commits a payment before checkout receives a response.
4. **Finalize the order.** When payment returns a definitive outcome, checkout opens a new transaction and takes a pessimistic write lock on the order. A success sets the payment reference and marks the order `PAID`. A confirmed decline locks the associated product, restores stock, and marks the order `FAILED`. Both paths clear the next-attempt time. A second finalizer acquires the order lock, sees the terminal state, and returns without applying the outcome again.

The request-key lock coordinates replays, the product lock protects inventory across independent orders, and the order lock guards the final state transition. Acquiring the request-key lock first lets a replay find its original order even after that order reserved the last unit. An order retains its key for its lifetime. A rejected request that never commits a reservation leaves the key available. Hash collisions can serialize unrelated requests, while the database uniqueness constraint still applies to the original customer and key values.

## Payment simulation and resilience

[`PaymentClient`](src/main/java/com/example/order/integration/PaymentClient.java) implements the gateway interface using the `simulated_payments` table. The insert uses `ON CONFLICT (order_id) DO NOTHING`, so overlapping submissions converge on one stored result. On a duplicate, the simulator reads the existing row and checks that its amount matches the new submission.

| Scenario | Ledger behavior | Initial checkout outcome |
| --- | --- | --- |
| `SUCCESS` | Commits `SUCCEEDED` with a new payment reference. | `PAID` |
| `DECLINE` | Commits `DECLINED` without a reference. | `FAILED`, with stock restored |
| `TIMEOUT_AFTER_CHARGE` | Commits `SUCCEEDED` and then throws an unknown-outcome exception on the first submission. | `PAYMENT_PENDING`, with stock held |

[`PaymentIntegrationService`](src/main/java/com/example/order/integration/PaymentIntegrationService.java) uses separate Resilience4j circuit breakers for submission and lookup. Each breaker records the outcome of a logical call after its retry policy runs. Selected database access failures become temporary payment unavailability and get up to three total attempts with 100 ms between attempts. A confirmed decline is a normal result. A lost-response exception goes directly to reconciliation. The breakers use a sliding window of 10 calls, a minimum of 5 calls, a 50% failure threshold, and a five-second wait in the open state.

## Recovery after a failure

[`PaymentReconciliationJob`](src/main/java/com/example/order/job/PaymentReconciliationJob.java) runs with a two-second fixed delay by default. It reads up to 25 due pending orders, ordered by next attempt time and ID. A conditional update claims each order only if it is still pending and due. The claim advances its next-attempt time by 30 seconds by default, which acts as a lease. Reconciliation checks the ledger and submits under the original order ID if no attempt is recorded. It then uses the same locked finalization path as the request.

| Point of failure | Recovery behavior |
| --- | --- |
| Before the reservation commits | The transaction rolls back and the client can retry checkout. |
| After the reservation commits and before payment submission | The worker finds no ledger record and submits using the original order ID. |
| After payment commits and before the order is finalized | The worker retrieves the stored outcome and reference, then finalizes the order. |
| During a worker attempt or while payment is unavailable | The order stays pending. It becomes eligible again when the lease expires. |

A newly reserved order becomes due after five seconds by default. A slow worker can overlap another attempt if its lease expires. The simulator’s primary key and order-row lock protect the payment outcome and stock in that case.

## Data model and schema upgrades

| Table | Purpose and constraints |
| --- | --- |
| `products` | Catalog item with a unique SKU, price, and available stock. Price and stock are nonnegative. |
| `orders` | Customer, request key, product, quantity, total, payment scenario, outcome, and timestamps. The schema enforces unique customer-plus-key pairs, a product foreign key, positive quantities, valid statuses and scenarios, and scheduling and reference rules for new orders. |
| `simulated_payments` | Independent ledger with one row per order ID. Successful payments carry a unique UUID reference. Declines carry no reference. |

A partial index on `orders(next_attempt_at, id)` covers scheduled pending orders. Legacy pending orders without a payment scenario have no next-attempt time and are excluded from automatic settlement. Legacy terminal orders retain their state.

On a fresh database, Flyway runs [V1](src/main/resources/db/migration/V1__checkout_schema.sql) and [V2](src/main/resources/db/migration/V2__checkout_invariants_and_payment_recovery.sql). For the original Hibernate-managed schema, Flyway can baseline it at version 0. V1 tolerates the existing tables. V2 replaces the old global key constraint with customer-scoped uniqueness, interprets legacy timestamps as UTC, and adds the recovery fields and ledger. Back up the database before upgrading. Records that violate the new constraints require correction before the migration can finish. To read legacy orders, configure a username that matches the original stored customer ID.

## Running and configuring the service

Use the [README quick start](README.md#quick-start) to run both services in Docker. Compose publishes the API on `127.0.0.1:8080` and PostgreSQL on `127.0.0.1:5433` by default. The demo profile seeds 50 laptops and 50 keyboards by SKU. Existing catalog rows retain their stock across restarts.

To run the API with local Java 21, start PostgreSQL first. Keep port 8080 free and use the Maven wrapper.

```bash
docker compose up -d --wait postgres
./mvnw spring-boot:run -Dspring-boot.run.profiles=demo
```

Stop the local Java process with Ctrl+C before tearing down PostgreSQL. After `./mvnw -B -ntp verify`, the packaged JAR can also be run with `java -jar target/checkout-api.jar --spring.profiles.active=demo`.

| Settings | Purpose |
| --- | --- |
| `CHECKOUT_DB_URL`, `CHECKOUT_DB_USER`, `CHECKOUT_DB_PASSWORD` | JDBC connection settings. Compose sets the API JDBC URL to its internal PostgreSQL service. The default application profile requires a database password. |
| `CHECKOUT_ALICE_USERNAME`, `CHECKOUT_BOB_USERNAME`, `CHECKOUT_ALICE_PASSWORD`, `CHECKOUT_BOB_PASSWORD` | Configure the two local accounts. The default application profile requires both passwords. The demo defaults are `alice:alice-local-demo` and `bob:bob-local-demo`. |
| `CHECKOUT_HTTP_PORT`, `CHECKOUT_DB_PORT` | Override Compose’s host port mappings. If only PostgreSQL runs in Docker on a custom port, set the host application’s JDBC URL and the test JDBC URL accordingly. |
| `checkout.recovery.enabled`, `checkout.recovery.poll-millis`, `checkout.recovery.batch-size`, `checkout.recovery.initial-delay-seconds`, `checkout.recovery.lease-seconds` | Control the scheduler, poll interval, maximum batch size, initial eligibility delay, and claim lease. |

The defaults live in [`application.properties`](src/main/resources/application.properties) and [`application-demo.properties`](src/main/resources/application-demo.properties). The application binds to loopback by default. Compose overrides the bind address inside the API container and still publishes the host port on loopback.

## Verification and operating limits

The [integration suite](src/test/java/com/example/order/OrderProcessIntegrationTest.java) uses real PostgreSQL, an isolated schema, and MockMvc for HTTP coverage. It checks request validation, ownership, last-unit contention, concurrent replays and payment submissions, stock restoration, payment recovery, and legacy migration. The test scheduler is disabled and recovery is invoked directly for deterministic assertions. The [unit tests](src/test/java/com/example/order/integration/PaymentIntegrationServiceTest.java) cover retry limits, ambiguous outcomes, and breaker isolation. To run the suite against a custom database, set `CHECKOUT_TEST_DB_URL`, `CHECKOUT_TEST_DB_USER`, and `CHECKOUT_TEST_DB_PASSWORD` for a user with schema creation privileges. The [CI workflow](.github/workflows/ci.yml) also checks scheduled recovery over HTTP.

The simulator and checkout share a PostgreSQL instance, so a database outage affects both. Initial payment submission is synchronous, and the worker holds stock while a payment outcome remains uncertain. The project uses local accounts and simulated payments. A production integration would require a payment provider with explicit idempotency and lookup guarantees, stronger identity and transport controls, and an operational process for unresolved orders.
