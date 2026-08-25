# Data Flows

Real, code-verified walkthroughs of the system's key flows. See
[`communication.md`](communication.md) for the underlying contracts these
flows rely on.

## 1. Order placement — cash on delivery

```mermaid
sequenceDiagram
    participant Client
    participant Order as Order Service
    participant Core as Core Service
    participant PG as Order's Postgres (region shard)
    participant MQ as RabbitMQ (order.events)
    participant Analytics as Analytics Service

    Client->>Order: POST /orders (JWT cookie, idempotency key)
    Order->>Core: GET /internal/branches/:id, /internal/branches/:id/products (api-key)
    Core-->>Order: branch + product/price data
    Order->>Core: POST /internal/branches/:id/reserve-stock (api-key)
    Core-->>Order: reservation confirmed
    Order->>PG: INSERT orders, order_items, events_outbox (1 transaction)
    Order-->>Client: 201 Created (order)
    Order->>Order: worker drains events_outbox on cron tick
    Order->>MQ: publish order.placed
    MQ->>Analytics: deliver order.placed
    Analytics->>Analytics: dedupe (event_ids), upsert agg_restaurant_day
    Order-->>Client: WebSocket status updates as restaurant/agent progress the order
```

No payment step is required before the order is created; the delivery agent
collects cash on delivery.

## 2. Order placement — online payment (Kashier)

```mermaid
sequenceDiagram
    participant Client
    participant Order as Order Service
    participant Kashier
    participant PG as Order's Postgres
    participant MQ as RabbitMQ (order.events)
    participant Analytics as Analytics Service

    Client->>Order: POST /orders (payment method = online)
    Order->>PG: INSERT payment_sessions (pending)
    Order-->>Client: checkout session / redirect info
    Client->>Kashier: complete payment (Kashier-hosted flow)
    Kashier->>Order: POST /payments/webhook/kashier (HMAC-verified, no JWT)
    Order->>PG: confirm order + transactions + events_outbox (1 transaction)
    Order->>Order: worker drains events_outbox
    Order->>MQ: publish payment.completed, order.placed
    MQ->>Analytics: deliver events
    Analytics->>Analytics: dedupe, upsert agg_restaurant_day (order.placed only, today)
```

The webhook endpoint is intentionally unauthenticated by JWT/RBAC — trust
comes from verifying Kashier's HMAC signature on the payload instead. If
payment fails or times out, `payment.failed` is emitted and no order is
confirmed.

## 3. Core catalog change → Order Service cache invalidation

```mermaid
sequenceDiagram
    participant Admin as Admin/Restaurant client
    participant Core as Core Service
    participant PG as Core's Postgres
    participant MQ as RabbitMQ (core.events)
    participant Order as Order Service
    participant Redis as Order's Redis

    Admin->>Core: e.g. PATCH /branches/:id/status, PATCH /restaurants/:id/status
    Core->>PG: UPDATE entity + INSERT events_outbox (1 transaction)
    Core-->>Admin: 200 OK
    Core->>Core: worker drains events_outbox on cron tick
    Core->>MQ: publish branch.updated / restaurant.suspended / rbac.permissions_changed / ...
    MQ->>Order: deliver event
    Order->>Order: dedupe (Redis SETNX)
    Order->>Redis: invalidate cached copy of the changed entity
```

This keeps Order Service's read-through cache of Core-owned data (branches,
products, RBAC permissions) from serving stale data after an admin change,
without Order having to call Core on every request.

## 4. Analytics read

```mermaid
sequenceDiagram
    participant Client as Restaurant dashboard
    participant Analytics as Analytics Service
    participant Core as Core Service
    participant Mongo as MongoDB

    Client->>Analytics: GET /api/v1/analytics/restaurants/:id/days?from=...&to=... (JWT)
    Analytics->>Analytics: verify JWT locally (shared ACCESS_SECRET)
    Analytics->>Core: GET /internal/rbac/permissions?role=... (api-key, cached)
    Core-->>Analytics: permission set
    Analytics->>Analytics: authorize (analytics:read)
    Analytics->>Mongo: query agg_restaurant_day for restaurant/date range
    Mongo-->>Analytics: day-level rows
    Analytics-->>Client: [{date, ordersCount, revenueMinor, currency, avgOrderMinor}, ...]
```

This read path is fully independent of Order Service's own order-listing
endpoints and is **eventually consistent**: a restaurant dashboard checking
analytics immediately after an order is placed may not see it yet, since the
data arrives via the async `order.placed` event above, not synchronously.
This is a deliberate, documented tradeoff (see Analytics Service's own
`docs/system-design.md`), acceptable because analytics is never used for a
transactional decision.
