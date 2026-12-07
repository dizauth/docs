# Storage sketch

Revisions come from Postgres transaction snapshots, as SpiceDB's Postgres backend does. A tuple is visible at a revision if it was created before that snapshot and not yet deleted. This is a starting point, not a finished schema.

```sql
CREATE TABLE relationship (
  tenant_id     uuid  NOT NULL,
  resource_type text  NOT NULL,
  resource_id   text  NOT NULL,
  relation      text  NOT NULL,
  subject_type  text  NOT NULL,
  subject_id    text  NOT NULL,
  subject_rel   text  NOT NULL DEFAULT '',
  caveat        jsonb,
  created_xid   xid8  NOT NULL DEFAULT pg_current_xact_id(),
  deleted_xid   xid8  NOT NULL DEFAULT '9223372036854775807',
  PRIMARY KEY (tenant_id, resource_type, resource_id, relation,
               subject_type, subject_id, subject_rel, created_xid)
);
-- reverse index for Lookup*:
--   (tenant_id, subject_type, subject_id, subject_rel, resource_type, relation)

CREATE TABLE changelog (            -- written in the same transaction as the tuple
  revision  xid8   NOT NULL,
  seq       bigserial,
  tenant_id uuid   NOT NULL,
  op        text   NOT NULL,        -- TOUCH | DELETE
  tuple     jsonb  NOT NULL,
  PRIMARY KEY (revision, seq)
);
-- also: schema_versions, tenants, api_keys, audit_log.
-- Row-level security on every table, keyed on current_setting('app.tenant_id').
```
