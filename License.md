# 许可证

IIMS —— 智能巡检系统（Intelligent Inspection Management System）
Copyright 2026 xingchang.zhang

本产品依据 **Apache License 2.0** 发布，含显式专利授权条款。仓库根目录 [LICENSE](https://github.com/edsyun/iims/blob/develop/LICENSE) 为唯一权威文本，[NOTICE](https://github.com/edsyun/iims/blob/develop/NOTICE) 记录版权与第三方依赖归属，`pyproject.toml` 的许可证元数据与之同步。

提交 PR 即表示同意将贡献按 Apache License 2.0 授权给本项目与所有用户。

## Apache-2.0 要点

- 允许商业使用、修改、分发、私有闭源衍生与再许可，要求保留版权 / 许可 / 归属声明、标注修改文件、附带 LICENSE 与 NOTICE
- 明确授予永久、全球、非独占、免版税的专利许可，并含专利报复条款（就本项目提起专利诉讼则专利许可终止）
- 不授予商标使用权；贡献提交即默认按本协议授权，无需单独 CLA

## 第三方依赖（详见 NOTICE）

| 组件 | 许可证 | 用途 |
| --- | --- | --- |
| requests | Apache-2.0 | HTTP 客户端 |
| certifi | MPL-2.0 | CA 证书包 |
| PyMySQL / redis | MIT | 数据库驱动 |
| cryptography | Apache-2.0 或 BSD-3-Clause | 配置包加密、SSH 通道 |
| fastapi | MIT | Web 框架 |
| uvicorn / jinja2 / itsdangerous | BSD-3-Clause | ASGI / 模板 / 会话签名 |
| APScheduler | MIT | 进程内调度器 |
| paramiko | LGPL-2.1 | SSH 采集通道（动态导入、未修改源码、可独立替换） |
| openpyxl / pyotp | MIT | Excel 周报 / TOTP |
| segno | BSD-3-Clause | 绑定二维码生成 |
| bcrypt / pynacl / python-multipart | Apache-2.0 | paramiko 依赖 / 表单解析 |

开发与测试依赖（pytest / httpx / playwright / pytest-playwright）仅开发期安装，不随运行时分发。完整清单与许可证说明见 [NOTICE](https://github.com/edsyun/iims/blob/develop/NOTICE)。
