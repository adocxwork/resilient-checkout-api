# Resilient Checkout API

A Java checkout API that protects inventory under concurrent orders and recovers when a simulated payment succeeds but its response is lost. Run the demo locally with Docker Compose and no payment account or API keys.

**Java 21 · Spring Boot · PostgreSQL · Flyway · Spring Security · Resilience4j**

[Quick start](#quick-start) · [Manual tests](#manual-tests) · [Automated tests](#automated-tests) · [Technical documentation](PROJECT_DOCUMENTATION.md)

## What it handles

| Scenario | Result |
| --- | --- |
| A customer retries checkout | The same key and request return the existing order. Reusing the key with different purchase details returns a conflict. |
| Two buyers compete for the last unit | A PostgreSQL product row lock serializes the stock check and reservation. |
| A payment is declined | Checkout records the decline and restores stock in one transaction. |
| A payment succeeds but the response is lost | The order stays pending. A recovery worker settles it with the original payment reference once it reads the durable ledger. |

## Architecture

One Spring Boot application runs the REST API, payment simulator, and recovery worker. The simulator uses the same PostgreSQL database as checkout and commits its payment record in a separate transaction.

```mermaid
flowchart LR
    Client --> API["Checkout API"]
    subgraph App["Spring Boot application"]
        API --> Orders["Order service"]
        Worker["Recovery worker"] --> Orders
        Orders --> Payments["Payment simulator"]
    end
    subgraph Data["PostgreSQL"]
        Checkout[("Orders and inventory")]
        Ledger[("Simulated payment ledger")]
    end
    Orders -->|Reserve and finalize| Checkout
    Worker -->|Find and claim due orders| Checkout
    Payments -->|Record or look up payment| Ledger
```

Checkout commits the reservation before submitting payment. The order ID deduplicates simulator submissions, and a separate transaction locks the order before applying the outcome. Submission and lookup have independent circuit breakers. [Read the transaction, API, and migration details](PROJECT_DOCUMENTATION.md).

## Quick start

With Docker running and the Compose plugin available, clone the repository and start the API and PostgreSQL. The demo profile seeds a laptop and keyboard on a fresh database.

```bash
git clone https://github.com/adocxwork/resilient-checkout-api.git
cd resilient-checkout-api
docker compose up --build --wait
curl -fsS http://127.0.0.1:8080/actuator/health/readiness
```

Expect `{"status":"UP"}`. If startup fails, run `docker compose logs api postgres`. For local Java startup or custom database settings, see [Running and configuring the service](PROJECT_DOCUMENTATION.md#running-and-configuring-the-service).

## Manual tests

Run the blocks in order in one Bash or Zsh terminal. The setup uses the local demo account and creates a fresh set of request keys on each run.

```bash
BASE=http://127.0.0.1:8080
AUTH=alice:alice-local-demo
PRODUCT_ID=1
RUN_ID="demo-$(date +%s)-$$"

catalog() {
  curl -fsS -w '\n' -u "$AUTH" "$BASE/api/products"
}

checkout() {
  curl -sS -i -w '\n' -u "$AUTH" -H 'Content-Type: application/json' \
    -H "Idempotency-Key: $RUN_ID-$1" --data "$2" "$BASE/api/orders"
}

catalog
```

On a fresh database, `DEMO-LAPTOP` is product `1` and has 50 units. If you reused a database, set `PRODUCT_ID` to the laptop’s ID from the catalog. Run the walkthrough with at least two units available.

### 1. Create an order

```bash
BODY="{\"productId\":$PRODUCT_ID,\"quantity\":1}"
checkout order "$BODY"
catalog
```

Expect `201 Created` with a `Location` header, `PAID` status, and one fewer laptop in stock.

### 2. Replay the order and check for a key conflict

```bash
checkout order "$BODY"
checkout order "{\"productId\":$PRODUCT_ID,\"quantity\":2}"
catalog
```

Expect `200 OK` with the same order ID and payment reference for the replay. The changed quantity returns `409 Conflict`. Stock stays at the level shown in step 1.

### 3. Request more stock than is available

```bash
checkout stock "{\"productId\":$PRODUCT_ID,\"quantity\":100}"
```

Expect `409 Conflict` with an insufficient-stock message for the seeded inventory.

### 4. Simulate a decline

```bash
catalog
checkout decline "{\"productId\":$PRODUCT_ID,\"quantity\":1,\"paymentScenario\":\"DECLINE\"}"
catalog
```

Expect `201 Created` with `FAILED` status. The two catalog responses show the same stock because the confirmed decline releases the reservation.

### 5. Recover a lost payment response

Run this block to create a pending order. It saves the order URL from the response automatically.

```bash
RESPONSE=$(checkout timeout "{\"productId\":$PRODUCT_ID,\"quantity\":1,\"paymentScenario\":\"TIMEOUT_AFTER_CHARGE\"}")
printf '%s\n' "$RESPONSE"
ORDER_PATH=$(printf '%s\n' "$RESPONSE" | awk 'tolower($1) == "location:" { sub(/\r$/, "", $2); print $2; exit }')
```

Expect `201 Created` with `PAYMENT_PENDING` status. Wait about five to eight seconds, then run this block in the same terminal.

```bash
curl -fsS -w '\n' -u "$AUTH" "$BASE${ORDER_PATH:?Checkout returned no order URL}"
```

Expect `PAID` with a payment reference. If it’s still pending, repeat the status request after a few seconds.

## Automated tests

With Java 21 and Docker available, run the Maven wrapper. It uses `unzip` on Unix. On Windows, use `mvnw.cmd`.

```bash
docker compose up -d --wait postgres
./mvnw -B -ntp verify
```

The suite has **11 PostgreSQL integration tests and 3 unit tests** covering concurrent retries, last-unit contention, decline compensation, payment recovery, customer isolation, and migration. The integration tests use a disposable schema. [GitHub Actions workflow](.github/workflows/ci.yml)

## Teardown and data management

**Stop and keep the demo database**

```bash
docker compose down
```

**Discard demo data and generated build files**

Run these commands from the repository root.

```bash
docker compose down --volumes
rm -rf -- target/
```

The reset deletes local orders, payments, and stock changes. Both Docker images remain available for the next demo.
