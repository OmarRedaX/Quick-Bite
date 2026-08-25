# Cross-Service API & Event Integration

This document covers only the **integration surface** between the three
services — the endpoints and events they use to talk to each other. It does
not restate each service's full public API (customer/restaurant/admin-facing
routes); those are documented in each service's own repository.

## Trust models in play

Two unrelated authentication mechanisms are used depending on who's calling:

1. **End-user JWT** (cookie `access_token`, occasionally
   `Authorization: Bearer` on Analytics) — issued only by Core Service,
   verified locally by whichever service receives the request, using a
   shared `ACCESS_SECRET`. Used for all customer/restaurant/admin/agent-
   facing endpoints on all three services.
2. **Internal API key** (header `api-key`) — a static shared secret
   (`INTERNAL_API_KEY` on Core's side, `CORE_INTERNAL_API_KEY` on the
   caller's side) used exclusively for service-to-service calls into Core's
   `/internal/*` endpoints. Not a JWT, not tied to any individual user.

A request can be valid under one mechanism and invalid under the other —
they are checked independently by different middleware.

## Internal HTTP endpoints (Core Service → callers)

All under Core Service, gated by the `api-key` header:

| Method & path | Called by | Request | Response (shape) |
|---|---|---|---|
| `GET /internal/branches` | Order Service | — | list of branches |
| `GET /internal/branches/:id` | Order Service | — | branch detail (60s Redis-cached on Core) |
| `GET /internal/branches/:id/products` | Order Service | — | products + prices for that branch |
| `POST /internal/branches/:id/reserve-stock` | Order Service | product/quantity list | reservation result |
| `POST /internal/branches/:id/release-stock` | Order Service | product/quantity list | release confirmation |
| `GET /internal/rbac/permissions?role=<role>` | Order Service, Analytics Service | — | `{ data: { permissions: string[] } }` (5-min Redis-cached on Core) |
| `GET /customer/addresses/internal/:id` | Order Service | — | customer address detail |
| `GET /user/internal/agents/:id` | Order Service | — | delivery-agent detail |

Analytics Service only ever calls the RBAC permissions endpoint — it has no
need for branch/stock/address data.

## Event contracts (RabbitMQ)

Two independently-owned topic exchanges on one shared broker. Full topology
(queues, bindings, DLQs) is in
[`../architecture/communication.md`](../architecture/communication.md); this
table is the event-type reference for anyone building a new consumer.

### `core.events` (published by Core Service, consumed by Order Service)

| Event type | Meaning |
|---|---|
| `product.stock.changed` | A product's stock level changed |
| `product.price.changed` | A product's price changed |
| `branch.updated` | A branch's details changed |
| `branch.deactivated` | A branch was deactivated |
| `restaurant.suspended` | A restaurant was suspended |
| `rbac.permissions_changed` | A role's permission set changed — triggers cache invalidation in any consumer's local RBAC cache |

### `order.events` (published by Order Service, consumed by Analytics Service)

| Event type | Meaning | Handled by Analytics today? |
|---|---|---|
| `order.placed` | Order created (COD immediately, or online after payment capture) | **Yes** — upserts `agg_restaurant_day` |
| `order.accepted` | Restaurant accepted the order | No — received, deduped, acked, ignored |
| `order.rejected` | Restaurant rejected the order | No |
| `order.delivered` | Delivery agent completed delivery | No |
| `order.cancelled` | Order was cancelled | No |
| `payment.completed` | Online payment captured | No |
| `payment.failed` | Online payment failed | No |

The five "No" rows are a real, current gap between what's published and
what's consumed — not a documentation error on this side. Analytics
Service's own repo tracks the remaining handlers/aggregates as planned work.

### Event envelope

```json
{
  "eventId": "uuid",
  "eventType": "order.placed",
  "occurredAt": "ISO-8601 timestamp",
  "aggregateType": "order",
  "aggregateId": "uuid",
  "region": "eg",
  "payload": { "...": "event-type-specific" }
}
```

Example `order.placed` payload fields actually read by Analytics Service
today (`app/analytics/eventhandlers/handlers.go`) — note it ignores several
fields Order Service includes, such as `orderId`, `branchId`, and line items:

```json
{
  "restaurantId": 123,
  "total": 4599,
  "currency": "EGP",
  "placedAt": "2026-08-25T10:00:00Z"
}
```

`total` is an integer in minor currency units (matching both services'
"money as integer minor units, never decimal" convention).

## What is intentionally not covered here

Each service's full customer/restaurant/admin-facing REST API (routes,
request/response DTOs, validation rules) is documented in that service's own
repository and is out of scope for this root repo, per the project's
documentation-ownership rules — this file exists only to describe how the
services depend on each other.
