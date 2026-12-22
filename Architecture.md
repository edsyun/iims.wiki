# 架构

2.0.0 起仓库只有一个 Python 包 `iims_server`，唯一可运行入口是 `iims-server`。完整分层与模块清单见 [docs/dev/architecture.md](https://github.com/edsyun/iims/blob/develop/docs/dev/architecture.md)，硬性边界见 [AGENTS.md](https://github.com/edsyun/iims/blob/develop/AGENTS.md) §2。

```
iims_server/
  __init__.py   版本号唯一来源（__version__）
  core/         纯 Python 巡检层（不依赖 Web 框架与图形库）
  其余模块      服务端：FastAPI + SQLite + 服务端渲染
```

## 分层

### `iims_server/core` —— 纯 Python 巡检层

必须能在无图形环境的最小 Linux / cron / CI 里运行。关键模块：

| 模块 | 职责 |
| --- | --- |
| `checkers` / `engine` / `inspection_runner` | HTTP、DNS、证书检查与并发编排（分批、停止、进度、顺序汇总） |
| `db_checkers` / `db_engine` / `db_models` | 按 `kind` 分派的数据库巡检；`check_db_instance(instance, _connect=…)` 可注入假连接 |
| `report` | 自包含 HTML 报告（唯一报告格式），中间件分区可选注入 |
| `config` / `projects` / `storage` | 路径与阈值常量、项目作用域、项目注册表、数据目录设置 |
| `secrets` / `auth` | 字段级加密（scrypt + AES-256-GCM）、登录密码 PBKDF2 哈希 |
| `slow_sql_view` / `log_view` / `slow_audit_view` / `host_overview` | 展示装配层（纯函数、无 IO），日报与 Web 页共用同一份数据口径 |
| `host_thresholds` / `slow_sql_thresholds` | 主机容量阈值、慢 SQL 展示分档的全站唯一来源 |
| `trend_chart` | 日报趋势图 inline SVG 渲染（纯 Python，不引第三方 JS） |

### `iims_server/` 其余 —— 服务端

| 模块 | 职责 |
| --- | --- |
| `web/app.py` / `asgi.py` / `deps.py` | FastAPI 装配、生产 ASGI 入口、依赖注入（连接 / 用户 / Scope / 能力 / CSRF） |
| `web/overview.py` | 首页总览只读装配，服务端渲染 inline SVG |
| `web/routes_*.py` | 认证、治理、项目、检查项、实例、巡检轮次、告警、报告等页面 / 写操作 / API 路由 |
| `dao/` | 数据访问层 |
| `collector/` / `reporter/` / `db_tools/` / `llm.py` | 采集器、报告装配、数据库工具、大模型网关 |

## 承重约束（违反即视为 bug）

1. `core/` 绝不 import Web 框架或图形库；数据库驱动（PyMySQL / redis）只在函数内延迟导入
2. 测试绝不连真实数据库、不发真实网络请求——用假连接注入或 monkeypatch 驱动
3. 会落盘的测试必须先重定向数据目录
4. 路径在调用时按现值计算，绝不模块级固化
5. 每类阈值只有一个来源，禁止散落硬编码
6. 拿不到的指标不输出，展示用「-」或「明细不可得」，绝不用 0 冒充
7. 版本号只有一个来源：`iims_server/__init__.py` 的 `__version__`
8. 新增 Python 子包必须同步 `pyproject.toml` 的 `[tool.setuptools] packages`
9. 服务端单 worker + 进程内调度，部署禁止多副本（SQLite 单写者 + 进程内定时任务）
10. 「表为唯一权威」：服务端不读写磁盘上的 `targets.json` / `hosts.json`，SQLite 表才是权威

完整约定与提交规范见 [开发约定](Development)。
