# 变更日志

完整变更日志见仓库 [CHANGELOG.md](https://github.com/edsyun/iims/blob/develop/CHANGELOG.md)；版本发布包与 tag 见 [Releases](https://github.com/edsyun/iims/releases)。版本号唯一来源是 `iims_server/__init__.py` 的 `__version__`。

## 2.0.3（2026-12-23）

公开仓重新发布版本，基于无历史干净根重建。

- 发布包按公开排除清单构建，移除内部 CI 配置、交接文档与过程归档
- 镜像源默认改为 Debian / PyPI 官方源，便于外部构建
- 随附生产发布包 `iims-server-2.0.3.tar.gz`

## 2.0.2（2026-12-22）

含迁移 0049（`user` 表加邮箱列、新增 `user_email_token` 与 `system_smtp` 两表）与一处部署要求变更（`IIMS_BASE_URL` 影响面扩大），升级前请备份。

- **忘记密码自助重置（邮件闭环）**：已绑定并核验邮箱的启用账号可自助重置密码；重置后原会话与 API Token 全部吊销，MFA 保留
- **邮箱绑定与核验**（`/me`）：申请后发核验邮件（15 分钟一次性）；换绑需 5 分钟内再鉴别；`/me` 邮箱打码显示
- **系统级邮件通道**（`/settings/system-smtp`，仅系统管理员）：供密码重置 / 邮箱核验使用，密码加密存储、永不回显
- **告警详情补全慢 SQL 语句详情**：接入 `events_statements_history_long` 回查原文
- **GitLab CI 镜像构建**：master 推送构建 linux/amd64 镜像并推送至配置仓库

## 2.0.0 及之前

2.0.0 起只保留服务端唯一形态，移除桌面 GUI 与独立 CLI。更早版本要点见 [CHANGELOG.md](https://github.com/edsyun/iims/blob/develop/CHANGELOG.md)。
