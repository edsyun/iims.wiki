# IIMS —— 智能巡检系统

**Intelligent Inspection Management System**：连上 VPN 后一键巡检 HTTPS 应用、MySQL / Redis / Doris 数据库与 Linux 主机（外加 Flink CDC / RocketMQ / K8s 三类中间件），产出自包含 HTML 日报与 Excel 周报，可分享到飞书群或微信；另有指标时序、主动告警、邮件通知与大模型 AI 解读。

> **2.0.0 起只保留服务端一个形态**：桌面 GUI 与独立命令行工具均已彻底移除，唯一入口是 `iims-server`。1.x 的桌面端 / CLI 用户请停留在 1.1.x。
> 当前版本：**v2.0.3**（见 [Releases](https://github.com/edsyun/iims/releases)）。
> English readers: see [English](English) or [README.en.md](https://github.com/edsyun/iims/blob/develop/README.en.md).

## 快速导航

| 我想… | 看这里 |
| --- | --- |
| 安装并跑起第一次巡检 | [快速开始](Quick-Start) |
| 了解全部能力 | [功能总览](Features) |
| 按功能查操作步骤 | [用户指南](User-Guide) |
| 搞清分层与模块 | [架构](Architecture) |
| 改代码 / 提 PR | [开发约定](Development) |
| 部署到服务器 | [部署与运维](Deployment) |
| 了解安全边界 | [安全策略](Security) |
| 看后续方向 | [路线图](Roadmap) |
| 看版本变更 | [变更日志](Changelog) |
| 查许可证与第三方依赖 | [许可证](License) |

## 核心特性

- **一键巡检**：HTTP + 数据库 + 主机一次跑齐，产出合并报告，运行中可看实时明细进度
- **多类目标**：HTTPS 应用、MySQL / Redis / Doris、Linux 主机（SSH / agent 采集）、Flink CDC / RocketMQ / K8s 中间件
- **监控看板**：日志 / 入口 / 接口调用 / 慢 SQL / 趋势分析（只读，服务端渲染 inline SVG）
- **运营闭环**：主动告警、运维待办、飞书 + SMTP 双通道通知、周报定时邮件
- **身份与权限**：组合鉴别（MFA）、职责分离（M2）、项目级隔离、OpenAPI 只读 Token
- **AI 解读**（默认关闭）：报告摘要、告警 / 待办解读、慢 SQL 建议与深度诊断，只做解读层不参与判定

## 仓库入口

源码与完整文档在 [edsyun/iims](https://github.com/edsyun/iims) 的 `develop` 分支：

- [README.md](https://github.com/edsyun/iims/blob/develop/README.md) —— 功能与快速开始总览
- [docs/README.md](https://github.com/edsyun/iims/blob/develop/docs/README.md) —— 文档导航
- [docs/user-guide/user-manual.md](https://github.com/edsyun/iims/blob/develop/docs/user-guide/user-manual.md) —— 用户操作手册（权威）
- [AGENTS.md](https://github.com/edsyun/iims/blob/develop/AGENTS.md) —— 当前真实成立的约定（面向人与 AI 代理）
