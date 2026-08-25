# Quick Bite

Quick Bite is a food ordering and delivery platform built as a set of
independently developed and deployed **microservices**. This repository is
the system-level entry point: it documents how the services fit together,
links to each service's own repository, and explains how to run the system
end to end. It does not contain application code itself.

> Product vision and requirements live in [`PRD/`](PRD) and the original
> schema sketches in [`ERD/`](ERD). This README and `docs/` describe the
> **current, implemented** architecture — verified directly against each
> service's source code — which in places differs from the original design
> sketches (called out where relevant).

## What Quick Bite does

Customers browse restaurants, order food (online payment or cash on
delivery), and track delivery in real time. Restaurants manage their menu,
staff, and incoming orders under a per-restaurant role model (owner /
manager / staff). Delivery agents accept and fulfill delivery tasks.
Restaurant dashboards can query historical order analytics.

## Architecture

Three services, each owning its own database, communicating over a mix of
synchronous internal HTTP calls and asynchronous events on a shared RabbitMQ
broker.

```mermaid
flowchart TB
    subgraph Clients["Customer / Restaurant / Delivery / Admin apps"]
        C[Client apps]
    end

    C -->|"HTTPS: auth, users,\nrestaurants, products, RBAC"| CORE["Core Service\nNode.js / Express"]
    C -->|"HTTPS: orders, payments,\ndelivery + WebSocket"| ORDER["Order Service\nNode.js / Express"]
    C -->|"HTTPS: analytics reads"| ANALYTICS["Analytics Service\nGo / chi"]

    ORDER -- "internal HTTP (api-key)\nbranches, stock, RBAC, addresses" --> CORE
    ANALYTICS -- "internal HTTP (api-key)\nRBAC permissions" --> CORE

    CORE -- publishes --> COREEX([core.events exchange])
    COREEX -- "catalog changes\n(cache invalidation)" --> ORDER
    ORDER -- publishes --> ORDEREX([order.events exchange])
    ORDEREX -- "order.placed, payment.completed, ..." --> ANALYTICS

    CORE --> CPG[("Postgres\nquickbite_core")]
    CORE --> CREDIS[("Redis")]
    ORDER --> OPG[("Postgres, region-sharded\n(e.g. eg, ksa)")]
    ORDER --> OREDIS[("Redis")]
    ANALYTICS --> MONGO[("MongoDB\nquickbite_analytics")]

    ORDER -.-> KASHIER[["Kashier\npayment provider"]]
    CORE -.-> MAILJET[["Mailjet\ntransactional email"]]

    COREEX -.- MQ[("shared RabbitMQ broker")]
    ORDEREX -.- MQ
```

Every arrow above is backed by code found in the three service repositories —
see [`docs/architecture/overview.md`](docs/architecture/overview.md) for the
full audit trail. Notably: **Order Service both consumes from and publishes
to RabbitMQ** — it consumes `core.events` from Core (to invalidate cached
copies of core data) and separately publishes to its own `order.events`
exchange, which Analytics Service consumes. Core Service only ever publishes;
Analytics Service only ever consumes.

## Services

### Core Service
Repository: https://github.com/OmarRedaX/Quick-bite-Core-service

Owns identity and the platform catalog: user accounts, authentication
(register/login/refresh, password reset via OTP, restaurant-invite
acceptance), restaurants, branches, products, and the **restaurant-level RBAC
catalog** (roles, permissions, restaurant members, per-branch access) that
Order Service and Analytics Service both depend on. It is the sole issuer of
JWTs used across the whole system, and the only service that publishes to
`core.events`. It exposes a set of `/internal/*` HTTP endpoints, protected by
a shared-secret `api-key` header, that the other two services call directly
(branch/stock lookups, RBAC permission lookups, customer-address lookups).

- Stack: TypeScript, Express 5, Postgres (Knex, no ORM), Redis, RabbitMQ (publisher only)
- Runs as two processes: an HTTP API server and a separate outbox-drain worker

### Order Service
Repository: https://github.com/OmarRedaX/Quick-bite-Order-service

Owns transactional state: order placement and lifecycle, payments (Kashier
online payments + cash on delivery), delivery-agent presence and assignment,
restaurant running balances and payouts, and real-time order/delivery status
over WebSocket (Socket.IO). Its Postgres database is **sharded by region**
(one full cluster per region, e.g. `eg`, `ksa`). It validates the JWTs Core
issues locally (shared signing secret, no round-trip call to Core), calls
Core's internal endpoints synchronously for catalog data it doesn't own, and
runs its own transactional outbox that publishes order/payment lifecycle
events to `order.events` for Analytics Service to consume.

- Stack: TypeScript, Express 5, Postgres (Knex, region-sharded), Redis, RabbitMQ (consumer + publisher), Socket.IO, Kashier
- Runs as two processes: an HTTP API server and a background worker
  (assignment tick + outbox drain)

### Analytics Service
Repository: https://github.com/OmarRedaX/Quick-Bite-analytics-service

A read-only, eventually-consistent aggregation sink. It consumes
`order.placed` events published by Order Service and maintains a
day-grained `agg_restaurant_day` rollup per restaurant in MongoDB, exposed
through a single authenticated query endpoint
(`GET /api/v1/analytics/restaurants/{id}/days`). It is a pure leaf node in
the system: it never publishes events and is never called synchronously by
Core or Order. It validates JWTs the same way Order does (shared signing
secret) and resolves RBAC permissions from Core's internal endpoint.

- Stack: Go, `chi` router, MongoDB (official driver, no ODM), RabbitMQ (consumer only)
- Currently implements one vertical slice end to end; several documented
  event handlers/endpoints (payment/delivery aggregates) are scaffolded but
  not yet built — see that repo's own docs for the exact status

## Service relationships

| Caller | Callee | Mechanism | Purpose |
|---|---|---|---|
| Order Service | Core Service | Sync HTTP, `api-key` header | Branch/product/stock lookups, stock reserve/release, RBAC permission lookup, customer-address lookup |
| Analytics Service | Core Service | Sync HTTP, `api-key` header | RBAC permission lookup |
| Core Service | Order Service | Async, `core.events` exchange | Catalog changes (stock, price, branch, restaurant status, permission changes) so Order can invalidate its caches |
| Order Service | Analytics Service | Async, `order.events` exchange | Order/payment lifecycle events for aggregation |

Core Service is never a caller — it only serves internal HTTP requests and
publishes events. Analytics Service is never called synchronously by anyone
and never publishes anything. Full contract details, including exact event
types and payload shapes, are in
[`docs/api/integration.md`](docs/api/integration.md).

## Technology stack

| Concern | Core Service | Order Service | Analytics Service |
|---|---|---|---|
| Language | TypeScript / Node.js | TypeScript / Node.js | Go |
| HTTP framework | Express 5 | Express 5 | chi v5 |
| Database | PostgreSQL (Knex) | PostgreSQL, region-sharded (Knex) | MongoDB |
| Cache | Redis | Redis | — |
| Messaging | RabbitMQ (publisher) | RabbitMQ (consumer + publisher) | RabbitMQ (consumer) |
| Auth | Issues JWTs, bcrypt, OTP | Verifies JWTs (shared secret) | Verifies JWTs (shared secret) |
| Real-time | — | Socket.IO | — |
| External integrations | Mailjet (email) | Kashier (payments) | — |
| Containerization | none | none | none |
| Automated tests | none | none | none |

None of the three services currently ships a Dockerfile, docker-compose file,
or automated test suite — this is a real, current constraint, not an
oversight in this documentation. See
[`docs/deployment/infrastructure.md`](docs/deployment/infrastructure.md).

## Data flow: placing an order (cash on delivery)

1. Client calls `POST /orders` on Order Service with a customer JWT (issued
   earlier by Core Service).
2. Order Service validates branch/stock/pricing via a synchronous internal
   call to Core Service, and resolves the caller's RBAC permissions (cached).
3. Order Service writes the order and an outbox event row in a single
   Postgres transaction (region-sharded by the order's region).
4. A background worker drains the outbox and publishes `order.placed` to the
   `order.events` RabbitMQ exchange.
5. Analytics Service's consumer picks up `order.placed`, dedupes it, and
   upserts that restaurant's day-level aggregate in MongoDB.
6. Order Service also pushes live status updates to connected clients over
   Socket.IO as the order moves through its lifecycle (accepted → preparing →
   ready → assigned → picked up → delivered).

Online payments follow the same shape, with an additional Kashier checkout
session and webhook step before the order/payment events are emitted. Full
walkthroughs, including the Core → Order catalog-sync flow, are in
[`docs/architecture/data-flows.md`](docs/architecture/data-flows.md).

## Running the system

There is no Docker Compose setup today — each service is started as one or
more directly-executed processes against locally installed infrastructure.
Prerequisites, exact commands (taken verbatim from each service's own
`package.json`/`go.mod`), and a recommended startup order are in
[`docs/development/local-setup.md`](docs/development/local-setup.md).

At a high level, you need running instances of PostgreSQL, MongoDB, Redis,
and RabbitMQ, then to start each service's API process (and, for Core and
Order, its separate background worker process) pointed at that
infrastructure via its own `.env` file.

## Environment configuration

Each service configures itself from its own `.env` file — none are checked
into any repository, and none are reproduced here. `docs/development/local-setup.md`
lists the required variable **names**, grouped by concern (database,
Redis, RabbitMQ, JWT secrets, internal API key, third-party providers), for
each service, without exposing any values. The two Node services share the
same JWT signing secret value (`ACCESS_SECRET`) by design, since Core issues
tokens that Order and Analytics both verify locally — that value must be
identical across all three `.env` files in any environment you run.

## Documentation

- [`docs/architecture/overview.md`](docs/architecture/overview.md) — service boundaries, database ownership, auth model
- [`docs/architecture/communication.md`](docs/architecture/communication.md) — sync/internal-API and async/event contracts in detail
- [`docs/architecture/data-flows.md`](docs/architecture/data-flows.md) — order placement, payment, catalog sync, analytics read
- [`docs/development/local-setup.md`](docs/development/local-setup.md) — prerequisites, env vars, real run commands
- [`docs/deployment/infrastructure.md`](docs/deployment/infrastructure.md) — what infrastructure exists today vs. recommended next steps
- [`docs/api/integration.md`](docs/api/integration.md) — cross-service HTTP and event contracts
- [`implementation-plan.md`](implementation-plan.md) — how this repository's documentation was built and verified
