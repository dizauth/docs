# Decisions to make

Status: recommendations, not yet accepted.

| Decision | Recommendation | Revisit when |
| --- | --- | --- |
| Wedge | Postgres-only operations, decision explanations, and schema tests as a deploy gate. All three are cheap to build together and hard for incumbents to bolt on. | Customer interviews say otherwise. |
| Model | Relationship-based, with conditional tuples (caveats) for attributes. Not a general policy language in version 1. | Several design partners need rules that tuples cannot express. |
| Consistency | Revision tokens and all three modes in the API from day one. | Never; this is the hardest thing to retrofit. |
| Evaluation | Graph walk in Rust with batched index reads, not recursive SQL. | Benchmarks show a clear loss. |
| Failure default | Fail closed, per-tenant stale-OK with a maximum age. | A customer needs fail-open for a specific low-risk surface. |
| Regions | Single region active, second region passive. | A customer needs low-latency writes on two continents. |
| SDKs | Rust and TypeScript first, generated from the contract, with a hand-tuned decision cache. | Design partners name their languages. |
| Licensing | Undecided. Open core versus fully hosted changes your roadmap and your trust story. | Before the first public release. |
