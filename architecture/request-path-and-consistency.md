# Request path and consistency

A Check is a read at a revision. The caller says how fresh the answer must be; the service picks the cheapest place that can honor it.

## Check path

```mermaid
flowchart LR
  caller["Caller<br/>carries token"] --> edge["Edge<br/>TLS · route"] --> auth["Authn · tenant<br/>key → tenant, quota"] --> cache["Cache<br/>tenant+tuple+rev"] -->|miss| ev["Evaluator<br/>walk schema graph"] --> pg[("Postgres<br/>snapshot at revision")]
  cache -->|"hit: return the decision"| caller
  ev -.->|async, off the hot path| log[Decision log]
```

| Stage | Edge | Authn · tenant | Cache | Evaluator | Postgres |
| --- | --- | --- | --- | --- | --- |
| p99 budget | ≤ 1 ms | ≤ 0.5 ms | ≤ 0.2 ms | 1–5 ms | 2–10 ms |

Hit path ≈ 2 ms server-side. Miss path ≈ 8–20 ms. These are p99 targets, to be validated by load tests.

The budget row is a set of targets to design against, not measurements. The hit path never leaves the pod; the miss path pays for graph evaluation and one or more indexed reads.

## Write path

```mermaid
flowchart LR
  w["Write call<br/>idempotency key"] --> tx["Postgres txn<br/>tuple + changelog row"] --> commit["Commit<br/>revision = snapshot"] -.-> ws["Watch streamer<br/>tails changelog"]
  commit -->|returns revision token, sent with the next Check| w
  ws -.-> inv[Cache invalidation]
  ws -.-> hook["Webhooks (outbox)"]
  ws -.-> exp[Audit / CDC export]
```

The tuple and its changelog row commit together, so Watch can never miss a change. The returned token is what makes read-your-writes possible without forcing every check to the primary.

## Consistency modes

| Consistency mode | Behavior | Use it for |
| --- | --- | --- |
| `minimize_latency` | Any cached or replica state within the configured staleness bound. | Rendering UI, list views, low-risk reads. |
| `at_least_as_fresh(token)` | Serve only from a source whose revision is at or past the token; otherwise wait briefly or use the primary. | Read-your-writes after a grant or revoke. The default for write flows. |
| `fully_consistent` | Evaluate on the primary at the latest snapshot. | Rare, high-stakes checks. Expensive; quota it. |
