# 数据库脚本说明

| 文件 | 用途 |
|---|---|
| `init.sql` | **Docker 部署用**。`docker-compose.yml` 挂载此文件到 MySQL 容器，首次启动自动建库建表并写入基础数据（11 张表） |
| `cookieshop_full.sql` | 完整库结构与示例数据，本地 Navicat / 命令行手动导入时使用 |
| `cookieshop_update.sql` | 增量升级脚本，老版本库升级到当前结构 |
| `db_update.sql` | 增量更新脚本，补齐后加的字段 |
| `test_order_data.sql` | 订单流程测试数据，联调订单状态流转时导入 |

数据库：MySQL 8.0 / utf8mb4
