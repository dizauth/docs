# Design challenges

Open questions to answer before writing code. Operational failure modes are in [availability](../architecture/availability.md); security threats are in the [threat model](../security/threat-model.md).

## 1. Why would anyone pick yours?

A fourth relationship-check API is a feature, not a product. The Zanzibar model is well understood and the incumbents are free.

**Decide:** Choose one wedge and let it shape the design: Postgres-only operations with no extra datastore, explanations of every decision as a first-class API, tested schemas that gate deploys, SQL list filtering, or a small auditable Rust binary for regulated buyers.

## 2. You sit in the hot path of every request

Authorization runs before most things your customers serve. A network call per check adds a round trip to their p99 and ties their uptime to yours (see the figure below).

**Decide:** Ship an SDK with a local decision cache and a Watch-fed invalidation path from the start, or accept that you are selling a latency tax.

## 3. Consistency decides whether you are correct

If a permission is revoked and the next check still says yes, you have the "new enemy" problem that Zanzibar's consistency tokens exist to solve. Adding tokens later breaks the API contract.

**Decide:** Every write returns a revision token and every check accepts one, even if version 1 implements only two of the three consistency modes.

## 4. Is one Postgres enough?

It is a good start: transactions, MVCC snapshots that double as revisions, and operators who already know it. It strains on very deep graphs, resources with millions of subjects, and bulk imports.

**Decide:** Walk the graph in Rust with batched index lookups, not recursive CTEs, and write down the scale at which you add a second store. Benchmark before choosing that number.

## 5. Fail open or fail closed?

When your service is unreachable, callers either block everyone or admit everyone. No single default suits every tenant.

**Decide:** Fail closed by default, with a per-tenant stale-OK mode that serves cached decisions up to a maximum age. Never fail open for schema or key changes.

## 6. Who keeps the data in sync?

Customers must mirror their own relationships (membership, ownership, hierarchy) into your store. Dual writes fail and backfills hurt. You will debug their drift in support tickets.

**Decide:** Offer bulk import, a reconciliation job and a change-data-capture recipe on day one, or consider a mode that reads their tables like Oso Cloud does.

## 7. The schema language is the real product

People live in the modeling language and its tooling: validation, versioning, what happens to existing tuples when a relation changes, how they test it.

**Decide:** Ship schema tests (fixture tuples plus expected decisions) and require them to pass before a schema version can be activated.

## 8. One tenant can starve the rest

A deep `LookupResources` from one customer can eat the shared cluster. Multi-tenancy is a blast-radius question before it is a data-model question.

**Decide:** Per-tenant quotas, cost limits on depth, fan-out and deadline, and a path to a dedicated cell for large customers.

## 9. Build or fork?

Forking an existing open-source engine reaches parity sooner. A Rust engine is a deliberate choice for footprint and memory safety in a security-critical component.

**Decide:** With a spike: implement Check for nested groups, parent-child inheritance and exclusion, and see how long it takes. Check the licenses of anything you would fork.

## Where the decision runs changes the product

```mermaid
flowchart LR
  subgraph A["A · Every check calls the cluster"]
    a1[Your app] -->|"+1 round trip per check"| c1[AuthZ cluster]
  end
  subgraph B["B · Decide locally, cluster feeds the cache"]
    a2[Your app] -->|µs| l[Local decision point]
    c2[Cluster] -.->|watch + fill| l
  end
```

- **A:** always fresh and simple to run. Their p99 now includes yours, and so does their uptime.
- **B:** fast, and it rides out cluster blips. You now own invalidation and a bounded-staleness contract.

Option A is what most teams build first. Option B is what customers with strict latency budgets end up demanding. The design below supports B from the beginning through the Watch API and revision tokens.
