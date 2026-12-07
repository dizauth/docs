# Interfaces: gRPC and REST

gRPC is the primary interface for service-to-service callers. REST mirrors it for browsers, scripts and teams that do not want a generated client. Browsers cannot speak native gRPC, and adding a grpc-web gateway adds a moving part, so the React console uses REST only. The caller's tenant comes from its credential, never from a path or body field.

| Service | gRPC method | REST route | Notes |
| --- | --- | --- | --- |
| Permission | `Check` | `POST /v1/permissions/check` | Idempotent. A denial is a normal answer: HTTP 200 with `decision: DENIED`, never 403. |
| Permission | `BulkCheck` | `POST /v1/permissions/check-bulk` | Capped batch size; per-item results, one revision. |
| Permission | `LookupResources` | `POST /v1/permissions/lookup-resources` | Server stream; REST uses NDJSON. Cost-limited, cursor-paged. |
| Permission | `LookupSubjects` | `POST /v1/permissions/lookup-subjects` | Same as above. |
| Permission | `Explain` | `POST /v1/permissions/explain` | Returns the evaluation tree that produced a decision. Powers the console's "why?" view. |
| Relationship | `Write` | `POST /v1/relationships/write` | Atomic batch with preconditions. Returns the revision token. Requires an idempotency key (`Idempotency-Key` header on REST). |
| Relationship | `Read` | `POST /v1/relationships/read` | Filtered, streamed. |
| Relationship | `Delete` | `POST /v1/relationships/delete` | By filter, with a limit and a dry-run flag. |
| Relationship | `Import (client stream)` | `POST /v1/relationships/import` | NDJSON upload. Chunked transactions, resumable. |
| Relationship | `Watch` | `GET /v1/watch` | Server stream; REST uses Server-Sent Events. Resumes from a revision. |
| Schema | `WriteSchema / ReadSchema` | `PUT, GET /v1/schemas/{version}` | Writes create an inactive version. Activation is a separate, audited step. |
| Schema | `ValidateSchema` | `POST /v1/schemas:validate` | Parse, cycle check, diff against the active version. |
| Schema | `TestSchema` | `POST /v1/schemas:test` | Runs fixture tuples and expected decisions. Required before activation. |
| Admin | `Tenant, ApiKey, AuditQuery` | `/v1/admin/…` | Control plane only; separate listener and scoped keys. |
| Health | `grpc.health.v1.Health` | `GET /healthz, /readyz` | Readiness includes "caught up with the changelog". gRPC reflection is off in production. |

## Error mapping

| Condition | gRPC status | HTTP |
| --- | --- | --- |
| Malformed request, invalid schema reference | `INVALID_ARGUMENT` | `400` |
| Missing or bad credential | `UNAUTHENTICATED` | `401` |
| Credential lacks scope for this operation | `PERMISSION_DENIED` | `403` |
| Unknown tenant resource, schema version | `NOT_FOUND` | `404` |
| Precondition failed, duplicate idempotency key with different body | `FAILED_PRECONDITION / ALREADY_EXISTS` | `409 / 412` |
| Quota or cost limit exceeded | `RESOURCE_EXHAUSTED` | `429 with Retry-After` |
| Overloaded, draining, no healthy dependency | `UNAVAILABLE` | `503 with Retry-After` |
| Deadline reached | `DEADLINE_EXCEEDED` | `504` |

## Contract, deadlines, retries

- **Contract.** Package `authz.v1`, route prefix `/v1`. Additive changes only within a version; field numbers are never reused. Run a breaking-change check on the protobuf files in CI.
- **Deadlines.** gRPC uses the standard deadline; REST accepts a timeout header and applies the same server-side cap. Both propagate into the Postgres statement timeout.
- **Retries.** SDKs retry only idempotent calls and `UNAVAILABLE`, with jittered backoff and a retry budget so a brownout does not become a stampede.
