---
name: wang-sqlite
description: Use the trusted-source VM process SQLite wrapper with exact bound parameters, explicit service permission and fail-closed backup.
---

- Package `wang-sqlite`, entry `src/Lib.wang`, canonical consumption alias `Sqlite`, immutable reviewed Git pin. No external dependency or user C toolchain. Read README and exact public signatures; only trusted `CWANG=0 wang run --service` source VM.
- `Open`, `Batch`, `MigrateFirst` act on process-global connection and trusted caller paths/SQL, not per-session isolation. `Query`, `QueryJson` bind separate scalar args, signed integer precision and bounded input; no object/array coercion or arbitrary untrusted SQL. Results are materialized, no query resource quota/unique duplicate-column enforcement or BLOB parity. Caller uses bounded fixed queries with unique aliases.
- `Backup` is unavailable (false/no IO), not a successful no-replace backup. Do not call the raw host primitive as workaround. Future core work must verify existing read-only source, held destination identity, atomic no-replace and cleanup.
- Actual current c2046ad primary CWANG=0: strict ownership root 1/10/0 and smoke 2/11/0, trusted in-memory VM smoke PASS, ordinary E_MODULE_DENIED, absent files and occupied synthetic sentinel preserved. No real user DB, service traffic or production backup claim. No native/WBC parity claim.
