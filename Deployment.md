# 部署与运维

## Docker 部署

仓库提供两份 Dockerfile：

- `Dockerfile`：默认 amd64 构建，用于构建并推送容器镜像（配合 `scripts/build_and_push.sh <TAG>`）
- `Dockerfile-linuxarm64`：arm64 本地构建（`docker build -t iims-server:dev -f Dockerfile-linuxarm64 .`）

两份文件仅基础镜像 `FROM` 行不同。依赖由 builder 阶段在线安装（默认公开 PyPI，可用 `PYPI_INDEX_URL` 覆盖），构建机需能联网。

```bash
# 编排启动
docker compose up -d --build
docker compose ps                 # 应 healthy
docker compose logs -f iims
```

镜像版本通过 `.env` 的 `IIMS_IMAGE_REPOSITORY` + `IIMS_VERSION` 指定；`IIMS_VERSION` 默认与当前 `__version__` 一致。

完整操作手册见 [docs/dev/docker-deploy.md](https://github.com/edsyun/iims/blob/develop/docs/dev/docker-deploy.md) 与 [docs/dev/image-build-guide.md](https://github.com/edsyun/iims/blob/develop/docs/dev/image-build-guide.md)。

## 生产部署要点

- **前置反向代理**：uvicorn 不建议直接对公网暴露，生产部署请前置 nginx；HTTPS 环境设置 `IIMS_COOKIE_SECURE=1`
- **单副本**：服务端单 worker + 进程内调度 + SQLite 单写者，禁止多副本部署
- **密钥与数据目录**：加密密钥默认 `/etc/iims/secret.key`（与数据分开放）；数据目录默认 `~/.local/share/iims`，请把整个目录当敏感数据对待（限制权限、纳入备份）
- **备份成对**：数据（库）与密钥必须成对备份，否则加密字段无法还原
- **升级前备份**：涉及数据库迁移时先备份，再按版本升级手册操作

生产部署手册：[docs/dev/prod-deploy.md](https://github.com/edsyun/iims/blob/develop/docs/dev/prod-deploy.md)；版本更新与回滚：[docs/dev/prod-release-update.md](https://github.com/edsyun/iims/blob/develop/docs/dev/prod-release-update.md)。

## 运维子命令

`iims-server` 提供 `init` / `serve` / `init-admin` / `migrate` / `doctor` / `smtp-set` / `smtp-test` / `self-check` 等子命令，完整清单见 `iims-server --help` 与 [docs/dev/server-ops.md](https://github.com/edsyun/iims/blob/develop/docs/dev/server-ops.md)。

## 数据目录布局

```
$IIMS_DATA_DIR/                     # 默认 ~/.local/share/iims
├── iims.db                         # SQLite 主库
├── auth/                           # 会话密钥 + 登录密码哈希
├── reports/<slug>/                 # 每个项目的报告
└── scheduler.lock                  # 调度器单副本锁
```

另见 [安全策略](Security) 中的安全边界说明。
