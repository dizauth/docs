# Stack choices

| Concern | Choice | Why |
| --- | --- | --- |
| Runtime, HTTP | `tokio, axum, tower` | Shared middleware stack across REST and gRPC (auth, quota, deadline, tracing). |
| gRPC | `tonic, prost` | Generated server and client stubs; streaming for Lookup, Import and Watch. |
| Database | `sqlx` | Async, compile-time checked queries, explicit control over transactions and snapshots. |
| Cache | `moka` | In-process, size and time bounded, supports per-entry expiry. |
| TLS | `rustls` | Memory-safe TLS 1.3 for listeners and for the Postgres connection. |
| Schema DSL | `chumsky or pest` | Parser with good error recovery, since schema errors are the most common user-facing error. |
| Telemetry | `tracing, opentelemetry` | One instrumentation layer for traces, metrics and logs. |
| Console | `React + TypeScript` | Typed client generated from the OpenAPI document. |
