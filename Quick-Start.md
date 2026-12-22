# 快速开始

需要 **Python 3.11+**。全程不需要 VPN、真实数据库或任何特定客户环境。

## 安装

```bash
python3.11 -m venv .venv311
.venv311/bin/pip install -e '.[server]'
```

参与开发（含测试依赖）：`.venv311/bin/pip install -e '.[server,test]'`

> 新增 Python 子包必须同步 `pyproject.toml` 的 `[tool.setuptools] packages`，否则非 editable 安装（Docker / 真实 wheel）会静默缺包。

## 5 分钟跑通

```bash
# 1) 初始化：数据目录 + SQLite + 首个超管
#    加密密钥默认写 /etc/iims/secret.key（需 root）；本机开发可指到本地路径
export IIMS_SECRET_KEY_PATH="$HOME/.iims-dev/secret.key"
IIMS_ADMIN_PASSWORD='YourPass' .venv311/bin/iims-server init

# 2) 环境自检
.venv311/bin/iims-server doctor

# 3) 启动：默认监听 127.0.0.1:8642（生产部署请前置 nginx，勿直接对外）
.venv311/bin/iims-server serve
```

打开 <http://127.0.0.1:8642> → 登录 → 新建项目 → 添加一个 HTTP 检查项（可填 `https://example.com`，自签名证书可切「链路通」模式）→ 点「一键巡检」→ 查看报告。

## 常用环境变量

| 变量 | 用途 |
| --- | --- |
| `IIMS_DATA_DIR` | 数据目录，默认 `~/.local/share/iims` |
| `IIMS_LISTEN_HOST` / `IIMS_LISTEN_PORT` | 监听地址与端口，缺省 `127.0.0.1` / `8642` |
| `IIMS_CONTEXT_PATH` | 子路径部署 |
| `IIMS_BASE_URL` | 通知里的报告链接前缀 |
| `IIMS_SECRET_KEY_PATH` | 加密密钥文件路径 |
| `IIMS_ADMIN_PASSWORD` | 初始化超管密码（不进 argv） |
| `IIMS_LLM_BASE_URL` / `_API_KEY` / `_MODEL` | 大模型 env 兜底，页面配置优先 |

> 定时任务不通过独立命令实现——服务端自带调度器与通知通道（飞书 / SMTP），在 Web 上配置项目巡检计划即可。

## 数据文件位置

```
$IIMS_DATA_DIR/                     # 默认 ~/.local/share/iims
├── iims.db                         # SQLite 主库（项目 / 用户 / 轮次 / 主机 / 指标 …）
├── auth/                           # 会话密钥 + 服务端登录密码哈希
├── reports/<slug>/                 # 每个项目一份报告目录
└── scheduler.lock                  # 调度器单副本锁
```

完整运维子命令与目录布局见 [docs/dev/server-ops.md](https://github.com/edsyun/iims/blob/develop/docs/dev/server-ops.md)；详细操作步骤见 [用户指南](User-Guide)。
