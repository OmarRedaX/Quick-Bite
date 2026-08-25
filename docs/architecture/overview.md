# Architecture Overview

This document describes the Quick Bite system as it is actually implemented,
verified against the source code of all three service repositories on
2026-08-25. Where the design sketches in [`../../ERD`](../../ERD) or a
service's own docs diverge from its code, the code is treated as the source
of truth and the divergence is noted explicitly.

## Services and boundaries

| Service | Owns | Does not own |
|---|---|---|
| **Core Service** | Users, authentication, restaurants, branches, products, restaurant-level RBAC catalog (roles/permissions/members/branch access) | Orders, payments, delivery, analytics |
| **Order Service** | Orders, payments, delivery-agent presence/assignment, restaurant balances/payouts, real-time order status | Users, restaurants, products, RBAC catalog (consumes Core's) |
| **Analytics Service** | Day-level order/revenue aggregates | Everything transactional — it never writes to any other service's data |

Each service owns exactly one database and never reads or writes another
service's database directly. Cross-service data needs are satisfied either by
a synchronous internal HTTP call or by consuming an event — never by shared
tables or shared connection strings.

## Database ownership

- **Core Service** — one PostgreSQL database (`quickbite_core`), accessed via
  Knex (query builder, no ORM). Migrations under the service's own
  `src/migrations/`.
- **Order Service** — PostgreSQL, **sharded by region** at the connection
  level: a full, independent cluster per region (currently `eg`, `ksa`),
  selected at runtime by a `region` resolver. Migrations run per region. An
  archive cluster per region is configured in env but no worker code
  populates it yet (planned, not built).
- **Analytics Service** — one MongoDB database (`quickbite_analytics`),
  accessed via the official Go driver directly (no ODM). Schemaless;
  indexes are ensured idempotently at boot instead of using migrations.

No service runs its schema/migrations against another service's database.
Logical references between services (e.g. an order's `restaurant_id`,
`customer_id`, or `product_id`, all of which live in Core's database) are
validated by calling the owning service, not by a foreign key.

## Authentication model

Core Service is the **only** issuer of JWTs. It signs both an access and a
refresh token (`ACCESS_SECRET` / `REFRESH_SECRET`) on login/refresh and
delivers them as httpOnly cookies. The token payload carries everything a
downstream service needs to authorize a request without another network
call: `{ userId, role, email, restaurantId?, restaurantRole?, branchIds? }`.

Order Service and Analytics Service each verify that access token **locally**
using the same `ACCESS_SECRET` value — there is no "validate this token with
Core" call. This means:

- The three services must be configured with an **identical** `ACCESS_SECRET`
  value in any environment for auth to work at all.
- A user session is fully self-contained in the token; revocation before
  natural expiry is not centrally enforced across services (neither Order nor
  Analytics currently re-checks token validity against Core).
- Order reads the token from the `access_token` cookie only; Analytics reads
  the cookie first, then falls back to an `Authorization: Bearer` header
  (relevant for non-browser/API clients calling Analytics directly).

## Authorization (RBAC) model

Core Service owns the canonical permission catalog: `roles`, `permissions`,
and `role_permissions` tables, seeded not just with Core's own resources but
also with Order Service's resources (`orders`, `payments`, `deliveries`,
`finance` — seeded into Core's database by an Order-Service-authored
migration comment, confirming Core is the single centralized RBAC store for
the whole system). Core exposes this via
`GET /internal/rbac/permissions?role=...`.

Both Order Service and Analytics Service resolve a caller's effective
permissions by calling that endpoint and caching the result in-process for a
short TTL (Order: 1 hour, invalidated on a `rbac.permissions_changed` event
from Core; Analytics: 5 minutes by default, invalidation code exists but is
currently unused). `system_admin` bypasses RBAC checks entirely in all three
services.

This is a **separate trust mechanism** from JWT auth above: calls from Order
or Analytics to Core's `/internal/*` endpoints (including the RBAC lookup)
are authenticated with a static shared-secret HTTP header, `api-key`,
compared against `INTERNAL_API_KEY` (Core) / `CORE_INTERNAL_API_KEY`
(Order/Analytics) — not a JWT.

## Communication patterns

See [`communication.md`](communication.md) for the full contract-level detail
(exact endpoints, exchange/queue names, event types, payload shapes). In
summary:

- **Synchronous**: Order → Core and Analytics → Core, both plain HTTPS
  request/response with `api-key` auth. Core never calls out to either.
- **Asynchronous**: a single shared RabbitMQ broker hosts two independent
  topic exchanges — `core.events` (published by Core, consumed by Order) and
  `order.events` (published by Order, consumed by Analytics). Each exchange
  is declared, along with its consumer's queue and dead-letter queue, by the
  service that owns it.

## Infrastructure dependencies

- PostgreSQL — one cluster for Core, N region-clusters for Order
- MongoDB — one instance/database for Analytics
- Redis — used independently by Core and Analytics's caches/idempotency/
  presence data; each service has its own Redis connection config (no
  evidence of a shared Redis instance or namespace)
- RabbitMQ — one shared broker, two independently-owned exchanges
- Kashier — external payment provider, used only by Order Service
- Mailjet — external transactional email provider, used only by Core Service

No containerization (Docker/Compose/Kubernetes) exists in any of the three
service repos or this one today — see
[`../deployment/infrastructure.md`](../deployment/infrastructure.md) for what
that means in practice and what would need to be added.
