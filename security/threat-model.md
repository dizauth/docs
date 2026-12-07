# Threats worth a named test

- **Stale allow after revoke.** Covered by revision tokens, bounded cache TTLs and Watch invalidation. Test: revoke, then Check with the returned token must deny on every path.
- **Cache poisoning across schema versions.** Include the schema version in the cache key and flush on activation.
- **Cross-tenant leak through a shared cache or pool.** Tenant id in every key; `SET LOCAL` for row-level security so pooled connections cannot carry it over.
- **Stolen API key.** Narrow scopes, per-key rate limits, optional IP allowlists, rotation, and alerts on use from a new network.
- **A bad schema push.** Validation, tests as a deploy gate, staged activation, and one-step rollback to the previous version.
