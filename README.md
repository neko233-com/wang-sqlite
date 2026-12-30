# wang-sqlite

适用于 Wang 可信源码服务的进程级 SQLite 门面。使用 `import Sqlite;`（消费方依赖别名），明确执行 `CWANG=0 wang run --service ...`。普通运行拒绝服务能力；不把不可信源码、SQL 或路径交给此权限。当前使用编译器内置 SQLite，不依赖用户安装 C 工具链，不宣称 WBC/AOT/WASM parity。

- `Open`：打开或创建调用方明确授权的数据库路径，或 `:memory:`；连接在进程内共享，需调用方管理独立服务生命周期。
- `Batch` / `MigrateFirst`：仅执行调用方可信固定 SQL，首次迁移使用 SQLite `user_version=0` 与宿主事务。不要传不可信语句，不宣称任意 SQL 的事务或所有权隔离。
- `Query` / `QueryJson`：使用 `?` 和独立 JSON 参数数组。允许 null、bool（绑定为整数）、signed int64、float、string；拒绝数组/对象、超出 signed int64 的整数及非规范列选择。SQL ≤65536 UTF-8 字节，参数 ≤1024，每个字符串 ≤65536、累计 ≤262144 字节；JSON 列 ≤128、名称 ≤256 字节、不可重复。结果由宿主一次物化，尚无受保护的结果行数/字节或查询时间上限；请提交可信有界查询和唯一列别名。宿主不支持无损 BLOB 结果映射。
- `Backup`：当前明确不可用（返回 false，不执行任何 IO）。现有底层 API 尚不能证明只读现有源及不覆盖目标的安全性，不允许通过路径存在性预检查假装原子备份。后续需要独立宿主修复，禁止使用实际数据库作测试。

English: trusted source-VM SQLite only, process-global connection, compiler-owned SQLite, no external toolchain. Fixed SQL and separately bound scalar arguments; unsupported backup fails closed without filesystem effects. Materialized result/transaction and caller-owned path boundaries remain explicit; not a general untrusted-query service or a production backup provider.

Verification: exact current protected compiler `c2046ad7fb3379e1064d6d570e99e9eaf703db36ca618f43687f6863025a7278`, `CWANG=0`, strict root and smoke source ownership clean (1/10/0, 2/11/0). Trusted source VM in-memory smoke verifies migration idempotence, bound quote and numeric/null/boolean rows, JSON column validation, invalid input before mutation and rejected backup. Ordinary run refused `E_MODULE_DENIED`. Owned temporary sentinel unchanged, missing source/destination remained absent; no user DB, no native/WBC or production backup claim.
