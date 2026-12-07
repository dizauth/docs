# Architecture overview

Two planes that share only PostgreSQL. The data plane answers checks and takes writes and must stay up. The control plane manages tenants, keys and schemas and may be briefly unavailable. Neither calls the other; a schema published by the control plane reaches engines because they read `schema_versions` and hear about changes through the changelog.

```mermaid
flowchart TB
  svc["Your services (Rust, Go, Java…)<br/>SDK · client-side cache"] -->|gRPC| edge
  web["React console · browsers<br/>OIDC session"] -->|REST| edge
  ci["CI/CD · Terraform<br/>schema push · dry-run in PRs"] -->|REST / gRPC| edge
  edge["Edge · L7 load balancer · TLS 1.3 · mTLS for services<br/>coarse rate limit · HTTP/2 connection draining"]
  subgraph DP["Data plane (hot path)"]
    tr["gRPC · tonic  |  REST · axum"] --> mw["tower layers: authn → tenant → quota → deadline → trace"]
    mw --> check["Check<br/>graph walk, parallel dispatch"]
    mw --> lookup["Lookup · Expand<br/>reverse walk, streamed"]
    mw --> watch["Watch<br/>changelog tail"]
    mw --> writer["Writer<br/>tuples + changelog, one txn"]
    check <--> cache["Revision-keyed cache<br/>decisions + compiled schema"]
  end
  subgraph CP["Control plane"]
    admin["Admin API · axum<br/>same layers, admin-scoped keys"] --> tk["Tenants · keys<br/>quotas, rotation"]
    admin --> au["Audit · usage<br/>decision log, rollups"]
    admin --> comp["Schema compiler<br/>DSL → IR, dry-run, diff"]
  end
  edge --> tr
  edge --> admin
  pool["Connection pools · sqlx per tier · PgBouncer (transaction mode)"]
  cache -->|"miss: read at revision"| pool
  watch -->|tail changelog| pool
  writer -->|write txn| pool
  comp -->|schema_versions| pool
  pool -->|"writes · strong reads"| primary
  pool -->|reads at revision| replicas
  subgraph PG["PostgreSQL · HA"]
    primary["Primary<br/>relationships · changelog (outbox) · schema_versions<br/>tenants · api_keys · audit_log (append-only)"] -->|WAL| standby["Sync standby<br/>RPO 0 in region, failover target"]
    standby -->|WAL| replicas["Read replicas × N<br/>serve once replay ≥ revision, else primary"]
  end
```

The data plane never waits on the control plane. Both reach Postgres through pooled connections; checks that hit the in-process cache never touch the database at all.

Every tier emits OpenTelemetry traces, Prometheus metrics and structured logs with decision ids (no raw subject data).

## Design rules that fall out of the diagram

- **One service core, two transports.** tonic and axum handlers are thin adapters over the same Rust service traits. The protobuf contract is the source of truth; the OpenAPI document is generated from it so REST and gRPC cannot drift.
- **One binary, several roles.** `authz serve` (API), `authz watcher`, `authz migrate`. Same image, different flags, so you scale and isolate roles without more build artifacts.
- **Everything is stateless except Postgres and an in-process cache.** A pod can be killed at any time. The cache is an optimization keyed by revision, so a cold cache costs latency, never correctness.
- **Every response carries a revision.** That is what lets replicas, caches and SDKs stay honest about freshness.
