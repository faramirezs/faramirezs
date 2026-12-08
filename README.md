# Alejandro Ramírez
**Software engineer** · Berlin

I build backend services and the automation and infrastructure around them. I work directly with internal and external customers: I find the pain point behind the request, prototype it, and validate it with them before committing to a build. I own the work end to end, and I design the failure paths, not just the happy path.

Ex-founder of a legal-tech platform used by more than 50,000 people. Trained at 42 Berlin.

[Portfolio](https://soyalejo.com) · [LinkedIn](https://www.linkedin.com/in/alejandro-ramirez-automation/)

---

## Projects

### Automation & Integrations

- **[hamberger-dl](https://github.com/faramirezs/hamberger-dl)** - supplier-invoice CLI: OpenID Connect login, secure token caching, date and type filters, ZIP export, and re-runs that skip files already downloaded
- **[python-escpos-cli-skill](https://github.com/faramirezs/python-escpos-cli-skill)** - lets AI coding agents drive ESC/POS receipt printers from the command line; tested against an Epson TM-m30II
- **[brainstorm-research-skill](https://github.com/faramirezs/brainstorm-research-skill)** - agent skill for grounded brainstorming: one question at a time, a research pass over what already exists, then a design document

### Backend & Services

- **[voice-chef](https://github.com/faramirezs/voice-chef)** ★3 - voice-first kitchen assistant: FastAPI, PostgreSQL and React across six Docker services, with a Pydantic AI agent, local Whisper speech-to-text and GitHub Actions deploy gates
- **[ProofQuest](https://github.com/faramirezs/ProofQuest)** - Telegram Mini App for brand photo challenges: FastAPI, TimescaleDB, TON wallet connect and AI verification. 2nd place, TON x 42 Berlin hackathon
- **[gifter](https://github.com/faramirezs/gifter)** - local gift marketplace where agents pay in USDC over Circle x402

### AI & Agent Tooling

- **[socratic-coding-tutor](https://github.com/faramirezs/socratic-coding-tutor)** ★2 - GitHub Copilot tutor that asks guided questions instead of handing over answers, with a persistent memory bank
- **[socrates](https://github.com/faramirezs/socrates)** - VS Code extension that exports Copilot chat history into organised Markdown notes

### Cloud & Infrastructure

- **[oci-free-dev-env-skill](https://github.com/faramirezs/oci-free-dev-env-skill)** ★8 - provisions a free Oracle Cloud host through the OCI CLI and hardens it with 10 Ansible roles: Tailscale-only SSH, ufw, fail2ban, mosh, Caddy and a 7-test on-host verification suite

### Systems & 42 curriculum

- **[webserv](https://github.com/johdac/42berlin_webserv)** - team HTTP/1.1 server in C++98: request processing, POST and multipart parsing, dynamic error pages, integration tests and a CI/CD workflow. 16 merged PRs in the team repo
- **[minishell](https://github.com/faramirezs/minishell)** ★1 - Unix shell in C: pipes, redirections, signals and process control
- **[printf](https://github.com/faramirezs/printf)** ★1 - printf reimplementation in C: variadic functions, format specifiers, hexadecimal output
- **[FdF](https://github.com/faramirezs/FdF)** - 3D wireframe terrain renderer with MiniLibX, isometric projection and Bresenham lines
- **[42-push_swap](https://github.com/faramirezs/42-push_swap)** - sorting with two stacks and a limited instruction set, using cost-based move selection
- **[cpp](https://github.com/faramirezs/cpp)** - modules 00 to 09: classes, inheritance, templates, exceptions and STL

## Open source contributions

| Project | What I contributed |
|---|---|
| [iii-hq/workers #690](https://github.com/iii-hq/workers/pull/690) | New Rust provider worker behind `llm-router`: SSE streaming, live model discovery, auth and error taxonomy, reasoning-effort mapping, tool calling and structured output. Merged upstream. |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops/pulls?q=is%3Apr+author%3Afaramirezs+is%3Amerged) | Five merged PRs: two job-board providers, LaTeX page-format handling, a linear-time ATS style scanner, and a T1 encoding fix for CV text layers. |

## Tech

```text
Languages     Python · C · C++ · TypeScript · Rust · Bash · SQL
Backend       FastAPI · REST · PostgreSQL · Alembic · Pydantic
Cloud & Ops   Docker · Docker Compose · NGINX · GitHub Actions · Ansible · Linux · Hetzner · Vercel · Render
Automation    n8n · Make · webhooks · API integrations · ETL
AI            agent skills · Pydantic AI · Whisper · evaluation and observability
```
