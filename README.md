# wang-sqlite

适用于 [Wang](https://github.com/neko233-com/wang-mig) 的可信服务库，使用源码解释器的 Service 原语。启动方式为 `wang run --service tests/Smoke.wang`。只对可信源码启用该权限。1.0.7 原始发行包没有此开关，使用包含该功能的 main 源码构建。

Open 打开当前进程共享的 SQLite 数据库，Batch 执行固定 SQL，Query 返回行数组，QueryJson 可指定需解码的 JSON 列。动态参数使用 ? 与独立数组绑定。MigrateFirst 仅在 user_version 为 0 时初始化，使用单个事务。Backup 复制已存在的库，使用新目标文件。

原语失败返回 JSON null，布尔接口失败返回 false。只在 VM 服务模式启用，不使用 Wang FFI。
