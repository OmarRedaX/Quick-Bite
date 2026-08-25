# Local Development Setup

How to run the full Quick Bite system locally, based strictly on each
service's own `package.json` / `go.mod` and README — no invented commands.
There is no Docker Compose file anywhere in the system today, so this is a
manual, multi-terminal setup.

## Prerequisites

- Node.js (Core Service and Order Service — both TypeScript/Express)
- Go 1.21+ (Analytics Service; the repo's `go.mod` currently pins `go 1.26.1`)
- PostgreSQL — one database for Core, and **one database per region** for
  Order (the audited repo is configured for `eg` and `ksa`)
- MongoDB — one database for Analytics
- Redis — used independently by Core and Order (each needs its own instance
  or logical DB; Analytics does not use Redis)
- RabbitMQ — one broker shared by all three services
- A Kashier sandbox account (Order Service — required for online payments;
  Order Service will not boot without Kashier env vars set, and Kashier
  rejects non-HTTPS redirect/webhook URLs even in sandbox)
- A Mailjet account (Core Service — required for password reset/invite
  emails)

None of the three repos ships a Dockerfile or compose file. Their own READMEs
describe running Postgres/Redis/RabbitMQ/MongoDB either as natively installed
services or via ad-hoc `docker run` commands for local dev only — the Quick
Bite services themselves are not containerized.

## Clone all four repositories side by side

```
Quick bite/                          (this repo)
Core service ( Quick bite )/
Order service ( Quick bite )/
Analytics service ( Quick bite )/
```

Each service repo has its own `.env` file (not checked in) — copy from that
repo's `.env.example` where one exists (Analytics Service has one; Core and
Order do not ship an example file, so consult each repo's README/`CLAUDE.md`
for the full variable list before creating `.env` by hand).

## Environment variables (names only — set real values per your local infra)

**Core Service** (`.env`):
`PORT`, `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME`,
`DB_POOL_MAX`, `DB_MIGRATION_DIRECTORY`, `DB_MIGRATION_EXTENSION`,
`ACCESS_SECRET`, `REFRESH_SECRET`, `ACCESS_EXPIRES_IN`, `REFRESH_EXPIRES_IN`,
`NODE_ENV`, `CORS_ORIGINS`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`,
`MAILJET_API_KEY`, `MAILJET_SECRET_KEY`, `MAILJET_FROM_EMAIL`,
`MAILJET_FROM_NAME`, `INTERNAL_API_KEY`, `RABBITMQ_URL`,
`RABBITMQ_CORE_EVENTS_EXCHANGE`, `OUTBOX_DRAIN_CRON`, `OUTBOX_BATCH_SIZE`

**Order Service** (`.env`):
`PORT`, `NODE_ENV`, `ACCESS_SECRET`, `REFRESH_SECRET`, `ACCESS_EXPIRES_IN`,
`REFRESH_EXPIRES_IN`, `CORS_ORIGINS`, `REGIONS`, `DB_POOL_MAX`,
`DB_MIGRATION_DIRECTORY`, `DB_MIGRATION_EXTENSION`, and **per region**
`DB_<region>_HOST`/`_PORT`/`_USERNAME`/`_PASSWORD`/`_NAME` (e.g. `DB_eg_HOST`,
`DB_ksa_HOST`, ...), plus matching `ARCHIVE_DB_<region>_*` vars (configured,
not yet used by any worker), `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`,
`RABBITMQ_URL`, `RABBITMQ_CORE_EVENTS_EXCHANGE`,
`RABBITMQ_CORE_EVENTS_QUEUE`, `RABBITMQ_CORE_EVENTS_BINDINGS`,
`RABBITMQ_CORE_EVENTS_DLX`, `RABBITMQ_CORE_EVENTS_DLQ`, `RABBITMQ_PREFETCH`,
`RABBITMQ_ORDER_EVENTS_EXCHANGE`, `OUTBOUND_EVENTS_DRAIN_TICK_SEC`,
`OUTBOUND_EVENTS_BATCH_SIZE`, `CORE_SERVICE_BASE_URL`,
`CORE_INTERNAL_API_KEY`, `WS_HEARTBEAT_SEC`, `KASHIER_BASE_URL`,
`KASHIER_FEP_BASE_URL`, `KASHIER_MERCHANT_ID`, `KASHIER_API_KEY`,
`KASHIER_SECRET_KEY`, `KASHIER_PAYMENT_TYPE`, `KASHIER_RETURN_URL`,
`KASHIER_FAIL_URL`, `KASHIER_WEBHOOK_URL`, `PAYMENT_SESSION_TIMEOUT_MIN`,
`ONLINE_PAYMENT_REGIONS`, `PRESENCE_STALE_SEC`, `ASSIGNMENT_TICK_SEC`,
`ASSIGNMENT_RADIUS_METERS`, `ASSIGNMENT_CANDIDATES`,
`ASSIGNMENT_OFFER_TTL_SEC`, `ASSIGNMENT_CLAIM_TTL_SEC`,
`ASSIGNMENT_MAX_ATTEMPTS`, `ASSIGNMENT_BATCH`, `AGENT_EARNING_SHARE_BPS`

**Analytics Service** (`.env`, copy from `.env.example` in that repo):
`PORT`, `NODE_ENV`, `ACCESS_SECRET`, `MONGO_URI`, `MONGO_DATABASE`,
`MONGO_CONNECT_TIMEOUT_SEC`, `RABBITMQ_URL`,
`RABBITMQ_ORDER_EVENTS_EXCHANGE`, `RABBITMQ_ANALYTICS_QUEUE`,
`RABBITMQ_ANALYTICS_BINDINGS`, `RABBITMQ_ANALYTICS_DLX`,
`RABBITMQ_ANALYTICS_DLQ`, `RABBITMQ_PREFETCH`, `CORE_SERVICE_BASE_URL`,
`CORE_INTERNAL_API_KEY`, `CORE_HTTP_TIMEOUT_MS`, `RBAC_CACHE_TTL_SEC`,
`EVENT_DEDUPE_TTL_DAYS`

**`ACCESS_SECRET` must be the identical value across all three `.env` files.**
Core signs JWTs with it; Order and Analytics both verify tokens locally with
the same value and will reject valid users' tokens if it doesn't match.
Likewise, `INTERNAL_API_KEY` (Core) must match `CORE_INTERNAL_API_KEY`
(Order, Analytics).

## Startup order

1. Start PostgreSQL, MongoDB, Redis, and RabbitMQ.
2. **Core Service**: run migrations, then start both its processes.
   ```bash
   npm install
   npm run migrate            # knex migrate:latest against src/lib/knex/knexfile.ts
   npm run dev                # HTTP API — tsx watch src/server
   npm run worker:dev          # outbox-drain worker — tsx watch src/worker  (separate terminal)
   ```
3. **Order Service**: run migrations for every configured region, then start
   both its processes.
   ```bash
   npm install
   npm run migrate:all        # tsx scripts/migrate-all.ts — migrates every region in REGIONS
   npm run dev                 # HTTP API — tsx watch src/server.ts
   npm run worker               # background jobs (assignment tick + outbox drain) — tsx watch src/worker.ts  (separate terminal)
   ```
   Order Service depends on Core Service being reachable (`CORE_SERVICE_BASE_URL`)
   for branch/stock/RBAC lookups on the order-placement path, so start Core first.
4. **Analytics Service**:
   ```bash
   go mod download
   go run ./cmd/api           # HTTP API + RabbitMQ consumer, single process
   ```
   Analytics Service depends on Core Service being reachable for RBAC
   permission lookups, and on Order Service actively publishing to
   `order.events` for its data to have anything to aggregate.

## Build / production-style commands (from each service's own scripts)

**Core Service**: `npm run build` (tsc) → `npm start` (`node dist/server.js`)
and `npm run worker` (`node dist/worker.js`) as two separate processes.

**Order Service**: `npm run build` (tsc) → `npm start`
(`node dist/server.js`) and `npm run start:worker`
(`node dist/worker.js`) as two separate processes. `npm run typecheck`
(`tsc --noEmit`) is also available.

**Analytics Service**: `go build ./... && go vet ./...`, then run the built
binary from `./cmd/api`.

## Verifying it's wired up

- `GET /health` exists on all three services (Core, Order — pings all
  region shards and returns 503 if any is unreachable — and Analytics).
- Analytics Service ships small manual verification tools under its own
  `play/` directory (`mint-jwt`, `mock-core`, `publish-test`, `check-mongo`)
  for exercising the pipeline without the other two services running.
  Order Service has an equivalent `play/` directory
  (`test-core-client.ts`, `test-rabbit.ts`, `mock-core-service.ts`, etc.).
  Neither `play/` directory is an automated test suite — none of the three
  services has one today; verification here is manual/live.
