# Availability

Treat Check as the product and everything else as optional. Isolate it so a stuck import, a slow admin query or a webhook backlog cannot take it down.

## Objectives

| Objective | Starting target |
| --- | --- |
| Check availability | 99.99% monthly |
| Check latency, server side | p99 under 5 ms on cache hit, under 25 ms on miss |
| Write latency | p99 under 100 ms |
| Watch lag | p99 under 1 s |
| Recovery in region | RPO 0 (synchronous standby), RTO under 5 minutes by automated failover |
| Recovery across regions | RPO of seconds (asynchronous physical replica), RTO set by a rehearsed procedure |

These are proposals to argue about, not measured results. Pick the numbers you can afford to defend, then load-test against them.

## What fails and what happens

| Failure | Effect | Response |
| --- | --- | --- |
| API pod dies | In-flight requests fail on that pod. | At least 3 pods across zones, readiness gates, graceful drain with HTTP/2 GOAWAY, clients retry `UNAVAILABLE`. |
| Postgres primary fails | Writes pause. Checks continue from cache and replicas within the staleness bound. | Automated promotion of the synchronous standby. Physical replication preserves transaction ids, so existing revision tokens stay valid; do not use logical replication for this path. |
| Replica lag | A replica cannot satisfy a token. | Token-aware routing: wait briefly, then fall back to the primary. |
| Cache cold after deploy | Miss storm hits Postgres. | Request coalescing, jittered expiry, rolling deploys with a warm-up step. |
| Noisy tenant | Shared capacity drains. | Quotas and cost limits; move the tenant to a dedicated cell. |
| Bad schema activated | Wrong decisions. | Engines keep the last N versions. Rollback is a pointer change, not a data change. |
| Webhook or export consumer down | Backlog grows. | Outbox with retry and a dead-letter table. Check is unaffected. |
| Region loss | Total outage in that region. | Active-passive: promote the cross-region replica, shift traffic by DNS or a global load balancer. Active-active is deferred because revision tokens are scoped to one primary. |

## REST and gRPC specifics

- **Long-lived gRPC connections defeat connection-level balancing.** One HTTP/2 connection carries many calls, so a plain L4 balancer pins a client to one pod. Use an L7 balancer that understands gRPC, or client-side balancing over a headless service. Set a maximum connection age and send GOAWAY so load rebalances.
- **Bulkheads.** Separate listeners and concurrency limits for Check, Write and Import, and Admin. A flood of imports must not queue a single check.
- **Load shedding.** Reject early with `RESOURCE_EXHAUSTED` or 429 and `Retry-After` when a pod passes its concurrency budget; failing fast is kinder than timing out.
- **Probes.** Use the gRPC health service for orchestrator probes. `/readyz` reports not-ready while the pod is behind on the changelog or cannot reach any database.
- **SDK defaults.** Fail closed, a short local decision cache, an optional per-tenant stale-OK window, and no retries on writes without an idempotency key.
- **Database changes.** Expand, migrate, contract. Old and new binaries must both run against the in-between schema during a rolling deploy.
