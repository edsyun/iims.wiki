# IIMS — English overview

**Intelligent Inspection Management System** — a self-hosted inspection and monitoring system for
IT infrastructure. One click checks HTTPS services, MySQL / Redis / Doris databases, Linux hosts and
middleware (Flink CDC, RocketMQ, Kubernetes), producing self-contained HTML daily reports and Excel
weekly reports, with Feishu / WeCom / email delivery, metric time series, proactive alerting and
optional LLM report interpretation.

> **v2.0.0+ is server-only**: the desktop GUI and standalone CLI were removed; `iims-server` is the
> only entry point. Current release: [v2.0.3](https://github.com/edsyun/iims/releases).

## Quick start

```bash
python3.11 -m venv .venv311
.venv311/bin/pip install -e '.[server]'
export IIMS_SECRET_KEY_PATH="$HOME/.iims-dev/secret.key"
IIMS_ADMIN_PASSWORD='YourPass' .venv311/bin/iims-server init
.venv311/bin/iims-server doctor
.venv311/bin/iims-server serve
```

Open <http://127.0.0.1:8642>, log in, create a project, add an HTTP target (e.g.
`https://example.com`), and run an inspection. No VPN or real database is required to get started.

Docker Compose:

```bash
docker compose up -d --build
```

## Key links

| Resource | Link |
| --- | --- |
| README (English) | <https://github.com/edsyun/iims/blob/develop/README.en.md> |
| README (中文, 主文档) | <https://github.com/edsyun/iims/blob/develop/README.md> |
| Quick start (中文) | [Quick-Start](Quick-Start) |
| Features (中文) | [Features](Features) |
| User manual (中文, 权威) | <https://github.com/edsyun/iims/blob/develop/docs/user-guide/user-manual.md> |
| Developer docs (中文) | <https://github.com/edsyun/iims/blob/develop/docs/dev/> |
| Security policy | [Security](Security) / <https://github.com/edsyun/iims/blob/develop/SECURITY.md> |
| Contributing | <https://github.com/edsyun/iims/blob/develop/CONTRIBUTING.md> |
| License | [License](License) (Apache-2.0) |

Most in-depth documentation is currently in Chinese; English translations are welcome via PR.
