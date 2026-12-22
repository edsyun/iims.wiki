# 开发约定

面向贡献者的完整版本见 [CONTRIBUTING.md](https://github.com/edsyun/iims/blob/develop/CONTRIBUTING.md)；当前代码里真实成立的约定全文见 [AGENTS.md](https://github.com/edsyun/iims/blob/develop/AGENTS.md)。参与本项目即表示同意遵守 [CODE_OF_CONDUCT.md](https://github.com/edsyun/iims/blob/develop/CODE_OF_CONDUCT.md)。

## 环境搭建

需要 **Python 3.11+**。测试全部离线——不连真实数据库、不发真实网络请求：

```bash
python3.11 -m venv .venv311
.venv311/bin/pip install -e '.[server,test]'
.venv311/bin/python -m pytest -q          # 默认套件必须全绿
```

可选浏览器端到端车道（opt-in，缺 Chromium 时用例 skip 而不是红）：

```bash
.venv311/bin/pip install -e '.[browser]' && .venv311/bin/python -m playwright install chromium
.venv311/bin/python -m pytest -m browser -q
```

服务端冒烟：`.venv311/bin/python scripts/smoke_server.py`（真 uvicorn + 真 HTTP）。

## 仓库布局

| 位置 | 职责 |
| --- | --- |
| `iims_server/core/` | 纯 Python 巡检引擎层（不依赖 Web 框架，可在最小 Linux / cron / CI 运行） |
| `iims_server/` 其余 | 服务端：FastAPI + SQLite + 服务端渲染 |
| `tests/` | 全离线测试 |
| `docs/designs/` | 设计稿（实现后回写） |
| `docs/dev/` | 开发约定（架构 / 测试 / 运维 / 报告布局等） |
| `AGENTS.md` | 约定全文，改代码前必读 |

## 提交与 PR

- 提交信息用 Conventional Commits：`feat` / `fix` / `docs` / `refactor` / `test` / `chore` + 中文一句话描述
- 流程：Fork 仓库 → 从主干拉特性分支 → 提 PR 回主干
- PR 描述核心两项：**测试证据**（pytest 命令与输出）、**影响面自查**（是否触碰阈值口径 / 数据库迁移 / 权限边界 / 文档同步）

## 新增一类巡检能力的落点

1. 检查逻辑进 `iims_server/core/`（纯函数优先，网络部分把连接 / session 作参数注入）
2. 数据模型（dataclass）与落库 / 还原字段成对改（对老轮次缺键安全）
3. 报告分区进 `core/report.py`（`None` = 整段不出现；失败写「明细不可得：原因」）
4. Web 路由与模板按「页面 / 写操作 / API」三段模式
5. 离线测试覆盖判定边界与落库还原形状
6. 文档同步：设计稿回写 + `AGENTS.md` 对应小节

## 文档同步原则

实现与文档必须同步：新增指标 / 改口径 / 改边界时更新对应设计稿与 `AGENTS.md`。「文档写 A、代码做 B」是这个仓库里最高级别的 bug。

## 许可证

提交 PR 即表示同意将贡献按 [Apache License 2.0](https://github.com/edsyun/iims/blob/develop/LICENSE)（含显式专利授权条款）授权；版权归属见 [NOTICE](https://github.com/edsyun/iims/blob/develop/NOTICE)。
