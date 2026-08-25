# Service Communication Contracts

Detailed contract-level reference for how the three services actually talk to
each other. See [`overview.md`](overview.md) for the higher-level model and
[`../api/integration.md`](../api/integration.md) for the endpoint/event
catalog written for integration consumers.

## Synchronous: internal HTTP

Both Order Service and Analytics Service call a set of `/internal/*` (or
`/api/internal/*`) endpoints exposed by Core Service. These are separate from
Core's public API and are gated by a shared-secret `api-key` header rather
than end-user JWT auth — a request without a valid `api-key` is rejected
before it reaches any route handler.

Client-side implementation:
- Order Service: `src/lib/core-client/` (`core-client.ts`, `branch.client.ts`,
  `address.client.ts`, `rbac.client.ts`) — plain `fetch`, retried 3× with
  exponential backoff, base URL from `CORE_SERVICE_BASE_URL`.
- Analytics Service: `lib/coreclient/` (Go) — same idea, retries on 5xx only
  (never on 4xx), timeout from `CORE_HTTP_TIMEOUT_MS` (default 5000ms), base
  URL from `CORE_SERVICE_BASE_URL`.

Server-side: Core's `/internal/*` router group is guarded by
`requireInternalApiKey` middleware, comparing the `api-key` header against
`INTERNAL_API_KEY`.

Endpoints actually called:

| Endpoint (on Core Service) | Called by | Purpose |
|---|---|---|
| `GET /internal/branches`, `GET /internal/branches/:id` | Order Service | Branch lookup during order placement (hot path — 60s Redis-cached on Core's side) |
| `GET /internal/branches/:id/products` | Order Service | Product/price lookup for an order |
| `POST /internal/branches/:id/reserve-stock` | Order Service | Reserve stock when an order is placed |
| `POST /internal/branches/:id/release-stock` | Order Service | Release stock on cancellation/rejection |
| `GET /internal/rbac/permissions?role=...` | Order Service, Analytics Service | Resolve a role's permission set (5-min cached on Core's side too) |
| `GET /customer/addresses/internal/:id` | Order Service | Delivery-address lookup for an order |
| `GET /user/internal/agents/:id` | Order Service | Delivery-agent lookup |

Core Service has no outbound HTTP client code anywhere in its source — it is
never the caller in a synchronous integration.

## Asynchronous: RabbitMQ

One RabbitMQ broker is shared, but each service owns and declares its own
topology (exchange, queue, bindings, DLX/DLQ) — there is no shared exchange.

### `core.events` — published by Core Service

- **Exchange**: `core.events` (topic, durable), declared by Core.
- **Producer pattern**: transactional outbox. Every domain mutation that
  needs to notify other services writes a row to Core's own `events_outbox`
  table in the *same* database transaction as the mutation. A separate
  worker process (`src/worker.ts` in core-service, run via `npm run worker`)
  polls that table on a cron schedule (`OUTBOX_DRAIN_CRON`, default: every
  second) and publishes to the exchange with publisher confirms.
- **Event types**: `product.stock.changed`, `product.price.changed`,
  `branch.updated`, `branch.deactivated`, `restaurant.suspended`,
  `rbac.permissions_changed`.
- **Consumer**: Order Service. Queue `order-service.core-events`, bindings
  `product.#`, `branch.#`, `restaurant.#`, `rbac.#`, DLQ
  `order-service.core-events.dlq`. Dedupe via Redis `SETNX` on
  `core-events:dedupe:<eventId>`. Handlers in
  `src/app/order/core-events.handlers.ts` invalidate the corresponding
  Redis-cached copy of the changed entity.
- Analytics Service does **not** subscribe to `core.events` at all.

### `order.events` — published by Order Service

- **Exchange**: `order.events` (topic, durable), declared by Order Service.
- **Producer pattern**: the same transactional-outbox shape as Core — Order's
  own `events_outbox` table + a cron-driven drain worker
  (`registerOutboxDrainJobs()`, one job per region, run from the same
  `src/worker.ts` process that also runs the delivery-assignment tick).
- **Event types**: `order.placed`, `order.accepted`, `order.rejected`,
  `order.delivered`, `order.cancelled`, `payment.completed`,
  `payment.failed`. Emitted from three places in Order Service's code:
  `order.service.ts` (placement/status transitions, COD path),
  `kashier-webhook.service.ts` (online-payment capture), and
  `settlement.service.ts` (delivery settlement → `order.delivered`).
- **Consumer**: Analytics Service. Queue `analytics-service.order-events`,
  bindings `order.#`, `payment.#`, DLQ
  `analytics-service.order-events.dlq`, prefetch 32. Dedupe via a MongoDB
  `event_ids` collection with a unique index on `event_id` (a deliberate
  choice over Redis, for durability of money-bearing aggregation — see
  Analytics Service's own `docs/system-design.md`). **Only `order.placed`
  has a registered handler today**; the other five bound event types are
  received, deduped, and acked without further action — this is documented
  as an intentional partial implementation in Analytics Service's own repo,
  not a bug.
- Core Service does **not** subscribe to `order.events`.

### ⚠️ Known documentation discrepancy (source repo, not this one)

Order Service's own `CLAUDE.md`, `docs/system-design.md`, and
`docs/database-design.md` all state that it does **not** emit outbound async
events and that an analytics integration is "future / out of scope." This is
inconsistent with its actual code, which fully implements the
`events_outbox` table, the outbox-drain worker, and the `order.events`
exchange publish path described above — and Analytics Service's own docs
correctly describe consuming exactly this. This document (and the rest of
this root repo) describes the real, current code. Fixing Order Service's own
stale docs is listed as a recommended next step for that repo (not something
this repository can or should do — see the root `README.md` rule against
modifying the service repos directly).

## Event envelope shape

Both exchanges carry the same envelope shape (Analytics Service's Go struct,
matching what Order Service's outbox-drain publishes):

```json
{
  "eventId": "uuid",
  "eventType": "order.placed",
  "occurredAt": "2026-08-25T10:00:00Z",
  "aggregateType": "order",
  "aggregateId": "uuid",
  "region": "eg",
  "payload": { "...": "event-specific fields" }
}
```

`eventId` is what every consumer's dedupe mechanism keys on.
