# BiosSystem

I design and run production software and infrastructure tools: cloud platform engineering, high-throughput network telemetry, security-hardened web applications, and real-time operational monitoring. Mostly Python and TypeScript, with Go, Java and PowerShell where they fit.

[bios-system.net](https://bios-system.net) · [What changed recently](https://bios-system.net/changelog) · [Live status](https://bios-system.net/status)

## Hosted Platform (`bios-system.net`)

| Service | Domain | Overview | Access |
|---|---|---|---|
| **[Sniplink](https://bios-system.net)** | Web Services | URL shortener with real-time referrer, click, and geographic telemetry. Batch creation supported. | [bios-system.net](https://bios-system.net) (Free tier) |
| **[BetForge](https://betforge.bios-system.net)** | Sports & Gaming | White-label sports betting portal with live odds feeds, bet slips, and private leagues. | [Live Demo](https://betforge.bios-system.net) (No sign-in) |
| **[Steady](https://steady.bios-system.net)** | Network Diagnostics | Browser-based throughput, ping latency, and jitter measurement over WebSockets. | [steady.bios-system.net](https://steady.bios-system.net) (Instant test) |
| **[StreamHub](https://streamhub.bios-system.net/)** | Media & Video | Multi-stream spectator console for up to eight Twitch, YouTube, and Kick feeds simultaneously. | [streamhub.bios-system.net](https://streamhub.bios-system.net/) |
| **[StatZilla](https://statzilla.bios-system.net)** | Telemetry | Mobile competitive rating history for Brawl Stars, Clash Royale, and Clash of Clans. | [statzilla.bios-system.net](https://statzilla.bios-system.net) |
| **[Telegram Store Bot](https://bios-system.net)** | E-Commerce | Self-hosted Telegram storefront with dynamic catalog, cart management, and inline checkout. | [Waitlist](https://bios-system.net) |

Accounts on `bios-system.net` are approved by hand. Sniplink, BetForge, and Steady work without one.

## Open Source & Standalone Releases

| Project | Latest | Overview | Stack | Downloads |
|---|---|---|---|---|
| **[ApexShock](https://github.com/BiosSystem/ApexShock)** | ![release](https://img.shields.io/github/v/release/BiosSystem/ApexShock?style=flat-square&label=) | Top-down 3v3 sci-fi mobile hero arena brawler for Android with 6 Vanguard heroes and Vulkan Mobile rendering. | Godot 4.3, GDScript | [Releases](https://biossystem.github.io/ApexShock/releases/) |
| **[writehawk](https://github.com/BiosSystem/writehawk)** | ![release](https://img.shields.io/github/v/release/BiosSystem/writehawk?style=flat-square&label=) | Detects silent SSD rewrite loops and write amplification on Windows, Linux, and NAS (UGOS, DSM, TrueNAS, Unraid) with rollback ledgers. | Python 3.11+ (stdlib) | [Guide](https://biossystem.github.io/writehawk/) · [Releases](https://biossystem.github.io/writehawk/releases/) |
| **[AuraTorrent](https://github.com/BiosSystem/AuraTorrent)** | ![release](https://img.shields.io/github/v/release/BiosSystem/AuraTorrent?style=flat-square&label=) | Web UI for qBittorrent with a bandwidth scheduler, Telegram alerts, and PWA support. Fork of [VueTorrent](https://github.com/VueTorrent/VueTorrent). | Vue 3, TypeScript, Vite | [Releases](https://biossystem.github.io/AuraTorrent/releases/) |
| **[Winnow](https://github.com/BiosSystem/Winnow)** | ![release](https://img.shields.io/github/v/release/BiosSystem/Winnow?style=flat-square&label=) | Removes bloat and telemetry from Windows 11 with pre-apply registry backups, rollback, and full undo. Fork of [Win11Debloat](https://github.com/Raphire/Win11Debloat). | PowerShell 5.1 | [Releases](https://biossystem.github.io/Winnow/releases/) |
| **[Neon Arcade](https://github.com/BiosSystem/retro-game-replicas)** | ![release](https://img.shields.io/github/v/release/BiosSystem/retro-game-replicas?style=flat-square&label=) | 28 original procedural arcade games with zero external assets. Offline PWA plus macOS, Windows, and Linux desktop builds. | TypeScript, Phaser 4, Tauri | [Releases](https://biossystem.github.io/retro-game-replicas/releases/) |
| **[OriginalMS](https://github.com/BiosSystem/OriginalMS)** | ![release](https://img.shields.io/github/v/release/BiosSystem/OriginalMS?style=flat-square&label=) | MapleStory v62 (GMS 2008) server stack with party quests, bosses, and Docker Compose deployment. Based on OdinMS. | Java 8, Apache MINA, MySQL | [Releases](https://biossystem.github.io/OriginalMS/releases/) |

## How changes get made

- Every fix or feature starts as an issue and lands as a pull request that states what was run and what was not. For example, [AuraTorrent #127](https://github.com/BiosSystem/AuraTorrent/pull/127) patches a dependency CVE and re-runs all 372 tests before it merges.
- Dependencies are checked with CodeQL, GitHub dependency review, and Trivy. Fixes go out as their own pull requests.
- Releases are tagged with notes, for example [Winnow v4.4.4](https://github.com/BiosSystem/Winnow/releases/tag/v4.4.4).
- Upstream projects are credited in each repository's `CREDITS.md`.

## Tools

- **Languages:** Python, TypeScript, Go, Java, PowerShell
- **Web & Desktop:** FastAPI, React, Next.js, Vue 3, Vite, Tauri, Godot 4
- **Infra & QA:** Docker, GitHub Actions, Terraform, Cloudflare, PostgreSQL, SQLite, Vitest, Playwright

Security reports: see [SECURITY.md](SECURITY.md).
