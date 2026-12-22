# 用户指南

面向使用者的操作手册权威版是 [docs/user-guide/user-manual.md](https://github.com/edsyun/iims/blob/develop/docs/user-guide/user-manual.md)（现行手册 v4.0，Markdown 为唯一权威，含 23 张界面截图）。HTML 渲染版见 [user-manual.html](https://github.com/edsyun/iims/blob/develop/docs/user-guide/user-manual.html)。

下面是最常用的操作路径速查。

## 第一次使用

1. 按 [快速开始](Quick-Start) 安装并启动 `iims-server serve`
2. 用初始化超管账号登录，首登强制改密
3. 新建项目，添加 HTTP 检查项（可先填 `https://example.com`）
4. 点「一键巡检」，查看自包含 HTML 日报
5. 在 Web 上配置项目巡检计划（服务端内置调度器，无需独立定时任务）

## 管理项目

- **项目增改删 / 启停 / webhook**：项目的 SMTP 配置卡片与 AI 模型选择卡片均在项目页
- **检查项与数据库实例**：支持单条增改删与 CSV 批量导入
- **配置包导入**：加密配置包上传 → 预览 → 按项目选择冲突模式落库
- **主机凭据**：项目级默认凭据 + 主机级覆盖；主机巡检支持 SSH 主动采集或 agent 上报

## 巡检与报告

- 运行中的轮次可看七段阶段与逐项完成数的实时明细进度
- 历史轮次可按日筛选回看；报告支持沙箱预览、原始文件下载、飞书 / 微信分享
- **Excel 周报**：按 `?week=YYYY-MM-DD` 选周；支持定时邮件发送上一个完整自然周

## 告警与待办

- 主动告警在每轮巡检后按阈值生成，同一问题抑制窗口内只通知一次
- 告警详情页含触发轮次的慢 SQL 快照与 AI 深度诊断
- 运维待办异常自动生成、恢复自动关闭，新行走飞书 + 邮件双通道通知

## 账号与权限

- 无自助注册：账号由管理员在「用户管理」代建，首登强制改密
- 个人页 `/me` 可绑定并核验邮箱、配置 TOTP 第二因子与恢复码
- 三类全局职责（系统 / 安全 / 审计管理员）的授予与撤销须提交申请，由另一职责的人审批
- 项目角色（项目管理员 / 巡检执行者 / 只读访客）按项目生效

## 报告指标口径（避免误读）

- MySQL 慢 SQL：`performance_schema` 分析窗口快照，按平均耗时降序
- Doris 慢 SQL：`audit_log` 按自然日窗口，按最慢一次降序
- 数据库资源指标为数据库自带口径（Doris = BE 数据盘余量 + BE 进程内存，非整机；Redis CPU = 累计秒数，非占用率）
- 主机 CPU = `top -bn1` 开机以来均值（非瞬时）；磁盘 / inode 只覆盖根分区；表空间统计为存储引擎估算口径

更细的口径与界面说明见 [README.md](https://github.com/edsyun/iims/blob/develop/README.md) 与用户手册。
