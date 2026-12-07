# Repositories

Seven required repositories under the `dizauth` organization, plus one org-level repo for shared CI. The contract, engine, schema compiler, transports and migrations stay together in `dizauth/dizauth` so one reviewed commit can change a protobuf message and everything that depends on it. Everything else consumes a versioned artifact from that repo.

```mermaid
flowchart LR
  ex["dizauth/examples<br/>schemas + fixtures"] -->|expected decisions| core["dizauth/dizauth<br/>contract · engine · CLI"]
  core -->|protos| ts[dizauth/ts-sdk]
  core -->|protos| rs[dizauth/rs-sdk]
  core -->|OpenAPI| console[dizauth/console]
  core -->|image| infra[dizauth/infra]
  core -->|OpenAPI| docs[dizauth/docs]
```

Dependencies run in one direction. The engine repo publishes a protobuf release, an OpenAPI document and a container image; nothing downstream is imported back into it. The examples repo's fixtures also run in the SDK repos' CI as conformance tests.

| Repository | Contents | Publishes |
| --- | --- | --- |
| `dizauth/dizauth` | Protobuf contract, engine, schema compiler, tonic and axum transports, `serve`, `watcher` and `migrate` roles, SQL migrations, CLI, load-test harness, local `docker compose` | Signed container image, CLI binaries, tagged protos, OpenAPI document |
| `dizauth/console` | React and TypeScript console, client generated from the OpenAPI document | Static bundle or image |
| `dizauth/ts-sdk` | TypeScript client with the local decision cache | npm package (name to be checked) |
| `dizauth/rs-sdk` | Rust client with the local decision cache | crates.io package (name to be checked) |
| `dizauth/infra` | Helm or Terraform, Postgres HA and failover runbooks, dashboards, alerts | Deployment configuration |
| `dizauth/docs` | Public documentation site | Static site |
| `dizauth/examples` | Example schemas with fixture tuples and expected decisions | Conformance vectors |
| `dizauth/.github` | Shared CI workflows, security policy, issue and PR templates (recommended) | Reusable workflows |

## Naming and later additions

- **Naming.** SDK repos follow the common `<language>-sdk` pattern (`ts-sdk`, `rs-sdk`, later `go-sdk` and `java-sdk`). Package names on npm and crates.io are separate decisions.
- **Add only if needed.** `dizauth/api` if the protos drift between the engine and the SDKs; `dizauth/website` if marketing should be separate from the docs; a Terraform provider or GitHub Action for schema push once customers ask for schema-as-code.
