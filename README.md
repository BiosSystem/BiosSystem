# BiosSystem

**MLOps & DevOps Engineer** — building and operating containerized production infrastructure, CI/CD pipelines, Infrastructure as Code, and ML/LLM telemetry platforms.

I write automation, backend services, and operational tooling in **Python**, **Go**, **Bash**, **PowerShell**, and **TypeScript**, running live workloads across cloud, Linux, Windows, and self-hosted NAS environments.

[bios-system.net](https://bios-system.net) · [Changelog](https://bios-system.net/changelog) · [Live status](https://bios-system.net/status)

## Focus Areas

- **Infrastructure & Delivery:** Terraform modules (AWS, GCP), Docker & Kubernetes/Helm deployments, Cloudflare Tunnels/Zero Trust, and self-hosted GitHub Actions runner fleets with concurrency slot scheduling.
- **MLOps & Telemetry:** Self-hosted LLM workflow platforms, protobuf-based token and cost ingestion pipelines, model evaluation dashboards, and real-time operational observability.
- **DevSecOps & Reliability:** Trivy container image gating (zero fixable High/Critical CVEs before deploy), CodeQL and Bandit static analysis, origin-shielded Nginx reverse proxies, and automated Cloudflare R2 backup/restore drills via Litestream.
- **Systems & Storage Diagnostics:** Low-level disk I/O and write-amplification profiling across Windows, Linux, and NAS OS targets, plus WebSocket network latency and throughput diagnostics.

## Technical Stack

| Domain | Technologies |
|---|---|
| **Cloud & IaC** | Terraform, AWS, GCP, Kubernetes, Helm, Docker, Docker Compose, Cloudflare (Tunnels, Zero Trust, R2) |
| **CI/CD & DevSecOps** | GitHub Actions (self-hosted runners), Trivy, CodeQL, Bandit, Dependabot, automated rollback & restore drills |
| **MLOps & Observability** | Python ML/LLM services, protobuf telemetry pipelines, cost/evaluation dashboards, structured logging, Litestream |
| **Languages & Scripting** | Python, Go, Bash, PowerShell, TypeScript, SQL |
| **Data & Web Services** | PostgreSQL, SQLite (WAL), Redis, Nginx, FastAPI, React, Next.js, Vue 3, Vite |
| **Testing & Verification** | Pytest, Vitest, Playwright E2E, Windows Sandbox, Linux/Docker test containers |

## Flagship Platforms

| Platform | Domain | Architecture & Capabilities | Stack | Access |
|---|---|---|---|---|
| **[Hallpazz](https://hallpazz.bios-system.net/)** | Privileged Access & DevSecOps | Just-in-time (JIT) privileged access control plane for cloud, Kubernetes, databases, SSH, and identity systems. Features outbound-only Ed25519-signed connectors, OpenBao Transit sealing, S3 Object Lock WORM audit trails, SAML 2.0/SCIM 2.0, Terraform provider, Helm charts, and audited MCP agent gateways. | TypeScript, Fastify 5, React 18, PostgreSQL 16, OpenBao, Docker/Helm | [hallpazz.bios-system.net](https://hallpazz.bios-system.net/) |
| **Workspace Manager** | Enterprise Operations | High-throughput workspace, dynamic floor planning, room reservation, and hardware asset tracking platform with SCIM 2.0 provisioning, Workday/Slack/MCP connectors, real-time SSE state sync, and dual-dialect SQLite/PostgreSQL persistence. | TypeScript, Node.js, Express 5, React 19, PostgreSQL / SQLite | Private Enterprise (`v1.49.10`) |

## Production Services (`bios-system.net`)

Live services deployed behind Cloudflare Zero Trust and reverse-proxied Docker stacks with automated health checks and R2 backups:

| Service | Domain | Overview | Access |
|---|---|---|---|
| **[Sniplink](https://bios-system.net)** | Web Services | URL shortener with real-time referrer, click, and geographic telemetry. Batch creation supported. | [bios-system.net](https://bios-system.net) (Free tier) |
| **[Steady](https://steady.bios-system.net)** | Network Diagnostics | Browser-based throughput, ping latency, and jitter measurement over WebSockets. | [steady.bios-system.net](https://steady.bios-system.net) (Instant test) |
| **[StreamHub](https://streamhub.bios-system.net/)** | Media & Video | Multi-stream spectator console for up to eight Twitch, YouTube, and Kick feeds simultaneously. | [streamhub.bios-system.net](https://streamhub.bios-system.net/) |
| **[StatZilla](https://statzilla.bios-system.net)** | Telemetry | Mobile competitive rating history for Brawl Stars, Clash Royale, and Clash of Clans. | [statzilla.bios-system.net](https://statzilla.bios-system.net) |
| **[BetForge](https://betforge.bios-system.net)** | Sports & Gaming | White-label sports betting portal with live odds feeds, bet slips, and private leagues. | [Live Demo](https://betforge.bios-system.net) (No sign-in) |
| **[Telegram Store Bot](https://bios-system.net)** | E-Commerce | Self-hosted Telegram storefront with dynamic catalog, cart management, and inline checkout. | [Waitlist](https://bios-system.net) |

Accounts on `bios-system.net` are approved by hand. Sniplink, Steady, and BetForge work without one.

## Open Source & Standalone Releases

| Project | Latest | Overview | Stack | Downloads |
|---|---|---|---|---|
| **[writehawk](https://github.com/BiosSystem/writehawk)** | ![release](https://img.shields.io/github/v/release/BiosSystem/writehawk?style=flat-square&label=) | Detects silent SSD rewrite loops and write amplification on Windows, Linux, and NAS (UGOS, DSM, TrueNAS, Unraid) with rollback ledgers. | Python 3.11+ (stdlib) | [Guide](https://biossystem.github.io/writehawk/) · [Releases](https://biossystem.github.io/writehawk/releases/) |
| **[Winnow](https://github.com/BiosSystem/Winnow)** | ![release](https://img.shields.io/github/v/release/BiosSystem/Winnow?style=flat-square&label=) | Removes bloat and telemetry from Windows 11 with pre-apply registry backups, rollback, and full undo. Fork of [Win11Debloat](https://github.com/Raphire/Win11Debloat). | PowerShell 5.1 | [Releases](https://biossystem.github.io/Winnow/releases/) |
| **[AuraTorrent](https://github.com/BiosSystem/AuraTorrent)** | ![release](https://img.shields.io/github/v/release/BiosSystem/AuraTorrent?style=flat-square&label=) | Web UI for qBittorrent with a bandwidth scheduler, Telegram alerts, and PWA support. Fork of [VueTorrent](https://github.com/VueTorrent/VueTorrent). | Vue 3, TypeScript, Vite | [Releases](https://biossystem.github.io/AuraTorrent/releases/) |
| **[OriginalMS](https://github.com/BiosSystem/OriginalMS)** | ![release](https://img.shields.io/github/v/release/BiosSystem/OriginalMS?style=flat-square&label=) | MapleStory v62 (GMS 2008) server stack with party quests, bosses, and Docker Compose deployment. Based on OdinMS. | Java 8, Apache MINA, MySQL, Docker | [Releases](https://biossystem.github.io/OriginalMS/releases/) |
| **[ApexShock](https://github.com/BiosSystem/ApexShock)** | ![release](https://img.shields.io/github/v/release/BiosSystem/ApexShock?style=flat-square&label=) | Top-down 3v3 sci-fi mobile hero arena brawler for Android with 6 Vanguard heroes and Vulkan Mobile rendering. | Godot 4.3, GDScript | [Releases](https://biossystem.github.io/ApexShock/releases/) |
| **[Neon Arcade](https://github.com/BiosSystem/retro-game-replicas)** | ![release](https://img.shields.io/github/v/release/BiosSystem/retro-game-replicas?style=flat-square&label=) | 28 original procedural arcade games with zero external assets. Offline PWA plus macOS, Windows, and Linux desktop builds. | TypeScript, Phaser 4, Tauri | [Releases](https://biossystem.github.io/retro-game-replicas/releases/) |

## DevOps Take-Home Assignments

Home assignments from 2022, each time-boxed and kept in its own repository. Every README covers how to run it locally, the assumptions made, and what was left out.

| Project | Year | Assignment | Stack | Access |
|---|---|---|---|---|
| **nginx-log-triage** | 2022 | Two-hour scripting exercise: a CLI that streams Nginx access logs, reports the status mix, top clients and failing endpoints, flags one-minute 5xx spikes, and exits non-zero on a breach so it can gate cron or CI. | Python 3.11 (stdlib), pytest | Private |
| **flask-api-k8s** | 2022 | Containerize a Flask API and deploy it to a local Kubernetes cluster: multi-stage non-root image, Helm chart with probes, resource limits, Ingress and an optional HPA, and a CI pipeline running tests, hadolint, Helm lint and the image build. | Python 3.11, Gunicorn, Docker, Helm 3, Kubernetes 1.25 (kind), GitHub Actions | Private |
| **ansible-jammy-nginx** | 2022 | Provision a fresh Ubuntu 22.04 host idempotently: ufw rules, Docker Engine with log rotation, an Nginx container serving a templated page, and Prometheus node_exporter as a hardened systemd service, with a Vagrant VM for local runs. | Ansible (ansible-core 2.14), Docker, Nginx, node_exporter, Vagrant | Private |
| **aws-ecs-terraform** | 2022 | Modular Terraform for an ECS Fargate API behind an ALB across two AZs with CPU autoscaling (2 to 6 tasks), a private S3 frontend behind CloudFront OAC, least-privilege IAM, and an S3 plus DynamoDB state backend ready to enable. | Terraform 1.3, AWS (ECS Fargate, ALB, S3, CloudFront, IAM) | Private |

## Delivery & Security Standards

- **PR-gated delivery:** Changes land via isolated branches and pull requests documenting what was validated and what was not (for example, [AuraTorrent #172](https://github.com/BiosSystem/AuraTorrent/pull/172) patches transitive npm CVEs and re-verifies all 378 unit tests and production builds before tagging `v2.5.0`).
- **Continuous vulnerability gating:** Repositories run CodeQL, Dependabot, and Trivy container scans; security patches ship as isolated pull requests.
- **Reproducible releases:** Tagged releases ship with changelogs and OS-specific artifacts (for example, [Winnow v4.4.4](https://github.com/BiosSystem/Winnow/releases/tag/v4.4.4) and [AuraTorrent v2.5.0](https://github.com/BiosSystem/AuraTorrent/releases/tag/v2.5.0)).
- **Attribution:** Upstream projects are credited in each repository's `CREDITS.md`.

Security reports: see [SECURITY.md](SECURITY.md).
