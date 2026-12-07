# Suggested build order

- **Phase 1, a correct core.** Schema DSL and compiler, tuple store, Check and Write over gRPC, tenant isolation, revision tokens, and a benchmark harness. Prove the three hard schema patterns first.
- **Phase 2, usable by others.** REST and OpenAPI, Read and Import, Watch, API keys and quotas, schema tests and activation, the console's schema workspace and "why?" view, first SDKs.
- **Phase 3, production grade.** Lookup and Expand with cost limits, local decision points in the SDK, HA runbooks and failover drills, audit export, SOC 2 groundwork.
- **Phase 4, scale and reach.** Dedicated cells, cross-region standby, a mode that reads customer tables, and anything the market asked for that tuples cannot express.
