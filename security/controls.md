# Security controls

An authorization service is the most privileged dependency your customers have. A bug here is a breach in every product that trusts it, so the design assumes mistakes and limits their reach.

| Layer | Control |
| --- | --- |
| Transport | TLS 1.3 on every listener through rustls. Mutual TLS for service-to-service callers, with an optional SPIFFE identity mapped to a tenant. No plaintext listener outside local development. TLS with certificate verification to Postgres. |
| Caller identity | API keys are random, have a visible prefix for lookup, are stored only as hashes, and carry one scope each (`check`, `write`, `schema`, `admin`) and one tenant and environment. A key that can Check cannot Write. For enterprises, OAuth2 client-credentials JWTs validated against a JWKS, short-lived. |
| Console users | OIDC authorization code with PKCE. The browser holds an HttpOnly, Secure, SameSite session cookie issued by the API; no tokens in `localStorage`. CSRF protection on every state-changing cookie-authenticated route. Strict CSP, no inline scripts, pinned dependencies. |
| Authorizing the service itself | Admin actions are decided by this engine, on a reserved system tenant. If the product cannot express its own admin rules, that is a signal about the product. |
| Tenant isolation | The tenant id leads every primary key and index. All queries go through one repository layer that takes a `TenantId` type and has no unscoped escape hatch. Postgres row-level security is a second wall, set per transaction. Cache keys include the tenant. A test suite tries cross-tenant reads on every endpoint and must fail closed. |
| Abuse and DoS | Per-request limits on graph depth, fan-out, batch size, body size and deadline. Per-tenant token buckets plus cost-based admission for Lookup calls. Backpressure on streams. Schema compile rejects cycles that cannot terminate. |
| Data protection | Relationships hold opaque ids, not personal data; document that as a customer rule. Encryption at rest through the storage layer or KMS. Secrets and signing keys in a KMS, rotated with overlap windows. |
| Audit | Append-only record of every admin action and every decision (decision id, tenant, subject, resource, permission, result, revision, schema version, latency). Denials always logged; allows can be sampled per tenant. Export to the customer's SIEM. |
| Supply chain | `#![forbid(unsafe_code)]` in application crates, `cargo-deny` and `cargo-audit` in CI, an SBOM per release, signed container images, and fuzzing of the schema parser and request decoders. |
