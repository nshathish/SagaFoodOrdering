# Saga Food Ordering

A hands-on learning project for the **Saga pattern**, built as a small food-ordering backend
made of three independent services, each written in a different language.

## What we are trying to do

Placing an order needs three services to agree:

1. **Order service** records the order.
2. **Payment service** charges the customer.
3. **Restaurant service** accepts or rejects the order.

Each service owns its **own database**, so there is no single database transaction that can
cover all three steps. Instead we use a **saga**: a sequence of small local transactions, where
each service commits its own step and publishes an event. If a later step fails, the earlier
steps are undone by **compensating actions** (for example, refunding a payment and cancelling
the order).

The services never call each other directly. They communicate only through events on a
message broker (Redpanda, which is Kafka-compatible), following shared contracts in `contracts/`.
Writing each service in a different language proves they are truly independent: they only
depend on the event contract, not on each other's code.

### Goals

- Learn the saga pattern by building it, starting with **choreography** (services react to
  events), then later an **orchestrator**.
- Get production-style experience: idempotent consumers, at-least-once delivery, failure
  handling, local Docker-based environments, and contract testing across languages.
- Deliberately break things (restaurant rejections, payment timeouts, crashed services) and
  watch the saga recover.

## Milestone 1 scope (choreography)

**Happy path**

```
POST /orders -> Order (PENDING) -> OrderCreated
            -> Payment charges   -> PaymentCompleted
            -> Restaurant accepts -> RestaurantAccepted
            -> Order = CONFIRMED
```

**Failure path (compensation)**

```
... -> Restaurant rejects -> RestaurantRejected
    -> Payment refunds     -> PaymentRefunded
    -> Order = CANCELLED
```

The restaurant rejects any order containing an item whose SKU includes `reject-me`, so the
failure path can be tested on demand.

## Services and tech

| Service              | Language / framework     | Owns                     | Publishes                                   | Consumes                                      |
|----------------------|--------------------------|--------------------------|---------------------------------------------|-----------------------------------------------|
| `order-service`      | Go                       | `orders` DB              | `OrderCreated`                              | Payment and Restaurant events                 |
| `payment-service`    | .NET 8 (ASP.NET Core)    | `payments` DB            | `PaymentCompleted`, `PaymentFailed`, `PaymentRefunded` | `OrderCreated`, `RestaurantRejected` |
| `restaurant-service` | Spring Boot 3 (Java 21)  | `restaurant` DB          | `RestaurantAccepted`, `RestaurantRejected`  | `PaymentCompleted`                            |

Infrastructure (via Docker Compose): Redpanda + Redpanda Console, one PostgreSQL instance with
three separate databases.

## Folder structure

```
Github.SagaFoodOrdering/
├── contracts/                      # Source of truth for events (language-neutral)
│   ├── schemas/                    # JSON Schema: envelope + one file per event
│   ├── examples/                   # Sample JSON payload per event
│   └── asyncapi.yaml               # Topics, publishers and consumers
├── order-service/                  # Go
│   ├── cmd/order/main.go
│   ├── internal/
│   │   ├── order/                  # Domain, HTTP handlers, event handlers
│   │   ├── events/                 # Go types matching contracts/
│   │   └── platform/               # Config, logging, Kafka, DB plumbing
│   ├── migrations/
│   ├── go.mod
│   └── Dockerfile
├── payment-service/                # .NET 8
│   ├── src/Payment.Api/
│   ├── tests/Payment.Tests/
│   ├── migrations/
│   ├── PaymentService.sln
│   └── Dockerfile
├── restaurant-service/             # Spring Boot 3, Java 21
│   ├── src/main/java/.../restaurant/
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   └── db/migration/           # Flyway migrations
│   ├── src/test/java/
│   ├── pom.xml
│   ├── mvnw / mvnw.cmd
│   └── Dockerfile
├── deploy/
│   ├── docker-compose.yml          # Redpanda, Postgres, all three services
│   └── postgres/init.sql           # Creates orders, payments, restaurant DBs
├── docs/                           # Specs and design notes
├── .gitignore
└── README.md
```

## Prerequisites

- Docker Desktop
- Go 1.26+
- .NET 8 SDK
- JDK 21 (Maven wrapper included in the project)

## Running locally

```powershell
docker compose -f deploy/docker-compose.yml up --build
```

- Redpanda Console: http://localhost:8080
- Order API: `POST http://localhost:8081/orders`

## Roadmap

- [ ] M1: Choreography saga (happy path + restaurant rejection with refund)
- [ ] Idempotent consumers (`processed_events` table)
- [ ] Transactional outbox
- [ ] Failure injection (timeouts, random rejections, crashes)
- [ ] Orchestrated version (hand-rolled, then Temporal)
- [ ] Observability with OpenTelemetry
- [ ] Kubernetes deployment (later, once learned)
