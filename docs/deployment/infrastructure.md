# Deployment & Infrastructure

## Currently implemented

Nothing beyond running each service as a directly-executed process against
locally or manually provisioned infrastructure. Specifically, confirmed by a
full search of all three service repos and this one:

- **No Dockerfile** in any of the four repositories.
- **No docker-compose file** (or any container-orchestration manifest) in
  any of the four repositories.
- **No CI/CD configuration** found in any of the three service repos.
- **No automated test suite** in any of the three services, so there is
  nothing for a CI pipeline to run today even if one existed.

Each service's own README documents starting its required infrastructure
(Postgres/Redis/RabbitMQ/MongoDB) natively or via ad-hoc `docker run`
commands for local development only — that pattern is not a deployment
strategy and doesn't extend to running the Quick Bite services themselves in
containers.

## Infrastructure the system depends on (as implemented)

| Component | Used by | Notes |
|---|---|---|
| PostgreSQL | Core Service (1 DB) | Migrations via Knex CLI |
| PostgreSQL | Order Service (N DBs) | Region-sharded — one full cluster per region (`eg`, `ksa` today); migrations run per region via `migrate:all` |
| MongoDB | Analytics Service (1 DB) | Schemaless, indexes ensured at boot |
| Redis | Core Service | HTTP response cache, idempotency keys, RBAC-permission cache |
| Redis | Order Service | Cross-service data cache, response cache, idempotency, agent presence/geo (ephemeral, no Postgres fallback), Socket.IO cross-worker pub/sub adapter |
| RabbitMQ | All three | One shared broker; Core and Order each declare/own a topic exchange, Order and Analytics each own a consumer queue |
| Kashier | Order Service | External payment provider (online payments only); requires HTTPS redirect/webhook URLs even in sandbox |
| Mailjet | Core Service | External transactional email (password reset, invites) |

Order Service additionally has **archive database** configuration
(`ARCHIVE_DB_<region>_*` env vars) for a planned cold-storage tier, but no
worker or migration code populates it yet — this is configured, not built.

## Process topology (as implemented)

| Service | Processes |
|---|---|
| Core Service | HTTP API server + a separate outbox-drain worker process |
| Order Service | HTTP API server + a separate background-jobs worker process (delivery-assignment tick + outbox drain) |
| Analytics Service | A single process serving HTTP and consuming RabbitMQ |

Each service's two processes (where applicable) must both be running for
that service to function correctly end to end — e.g. Core's API will accept
writes even if its worker is down, but the corresponding `core.events` will
never be published until the worker runs.

## Future recommendation (not built — do not treat as existing)

The following are reasonable next steps to make Quick Bite deployable, but
**none of this exists in the repositories today**:

1. **Containerize each service** — a `Dockerfile` per service (two build
   targets for Core/Order to produce the API-server and worker images from
   the same codebase; one for Analytics) would let all four repos define a
   consistent build artifact.
2. **A docker-compose file in this root repo** wiring up Postgres (with a
   second instance/DB per Order region), MongoDB, Redis, and RabbitMQ,
   plus all five Quick Bite processes (Core API, Core worker, Order API,
   Order worker, Analytics) — this would directly replace the manual,
   multi-terminal setup in
   [`../development/local-setup.md`](../development/local-setup.md).
3. **CI pipelines** per service repo (lint/typecheck/build at minimum, given
   none currently has automated tests to run).
4. **Secrets management** for the shared `ACCESS_SECRET` /
   `INTERNAL_API_KEY` values that currently must be copy-pasted identically
   across three separate `.env` files.
5. **Health-check-based orchestration** — all three services already expose
   `GET /health` (Order's checks every region shard), which is a natural fit
   for container-orchestrator readiness/liveness probes once containerized.
6. Populating the **archive database tier** Order Service has already
   configured but not yet wired up, if long-term cold storage of orders
   becomes a real requirement (the PRD in [`../../PRD`](../../PRD) mentions
   only current-year orders being served from the hot path).

These are suggestions for future work, not a description of what exists.
