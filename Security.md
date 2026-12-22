# 安全策略

完整安全策略见 [SECURITY.md](https://github.com/edsyun/iims/blob/develop/SECURITY.md)。

## 支持的版本

| 版本线 | 支持状态 |
| --- | --- |
| 2.0.x（服务端唯一形态） | 接收安全修复 |
| 2.0.0 之前 | 已冻结（桌面端 / CLI 已移除），不再接收修复 |

## 如何报告安全问题

**请勿用公开 Issue 报告安全问题。** 可通过 GitHub 的私有漏洞报告（Security Advisory）联系维护者，或按 [SECURITY.md](https://github.com/edsyun/iims/blob/develop/SECURITY.md) 中的备用渠道联系。响应承诺：7 天内首次响应；确认修复前不公开细节。

## 已知安全边界（诚实披露）

1. **登录门槛不是加密边界**：登录密码哈希存本机 SQLite；拿到数据目录文件即拿到巡检数据。数据库连接凭据虽用本机密钥加密（AAD 绑定项目），但密钥也在同一数据目录——请把整个数据目录当敏感数据对待。
2. **面向内网设计**：uvicorn 不建议直接对公网暴露；生产部署请前置 nginx，HTTPS 环境记得置 `IIMS_COOKIE_SECURE=1`。
3. **OpenAPI Token 是只读的**：令牌只挂只读 GET 路由、只存 sha256、能力随属主派生；写操作仍走会话 + CSRF 校验。
4. **`/api/agent/*` 是独立令牌体系**：不认 cookie 会话、不回退；令牌同样只存 sha256。
5. **报告预览是沙箱**：预览 iframe 不带 `allow-scripts` 且 CSP `default-src 'none'`——请勿放宽。
6. **AI 能力只做解读层**：不参与巡检判定、不写回任何结论字段；数据出网前按 public / internal 两档脱敏；模型侧不直连数据库。
7. **「链路通」模式不校验 TLS**：`expected_status=0` 的 HTTP 检查项刻意跳过证书校验（内网自签名场景），按需选用。
8. **系统绝不代改库、代改主机**：一切处置建议写在报告文案里，由人执行；数据库结构对比与 AI 诊断证据均为只读白名单查询。

## 依赖安全

运行时依赖清单与许可证义务见 [NOTICE](https://github.com/edsyun/iims/blob/develop/NOTICE)。升级依赖时请关注 certifi（MPL-2.0）与 paramiko（LGPL-2.1）的许可证变化。
