<div align="center">

# ⚡ GitCard Studio

**Dynamic GitHub profile cards that don't break on rate limits, support private repositories, and come with an interactive web studio.**

[![Live Studio](https://img.shields.io/badge/Live_Studio-gitcard--studio.creativecode.com.co-38bdf8?style=flat-square&logo=vercel&logoColor=white)](https://gitcard-studio.creativecode.com.co/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/creativecodeco/gitcard-studio?style=flat-square)](https://github.com/creativecodeco/gitcard-studio/stargazers)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?style=flat-square&logo=github)](https://github.com/sponsors/joaltoroc)
[![Profile Views](https://gitcard-studio.creativecode.com.co/api/badge?username=joaltoroc&type=views&color=38bdf8)](https://gitcard-studio.creativecode.com.co/)

**English** · [🇪🇸 Español](README.es.md) · [🚀 Open Live Studio](https://gitcard-studio.creativecode.com.co/) · [📖 API Reference](#-api-endpoints) · [🐳 Self-Host](#-self-hosting--local-development)

<br />

[![GitCard Studio Interactive Web App](docs/studio-preview.png)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=tokyonight&locale=en)

*👆 Click to open the live studio — customize your cards, preview your full README, and copy Markdown in one click (no install required).*

</div>

---

## Why GitCard Studio?

Most GitHub stats card services fail when you need them most: public instances constantly hit GitHub's rate limits, external avatar URLs break behind GitHub's Camo proxy, private repository work goes uncounted, and customizing query parameters by hand is tedious.

**GitCard Studio** solves this as both a **hosted live studio** and a **self-hostable open-source microservice** built with **NestJS, Fastify, TypeScript, and Astro**:

- **14 Live Cards & Badges** — General stats, top languages, 7x24 commit habit heatmap, contribution streak, developer rank, trophies, tech stack, top repos, featured repo, repo views, sponsors, today status, timeline matrix, and Shields.io-style badges.
- **18 Curated Themes + Custom Palette** — `dark`, `light`, `tokyonight`, `glassmorphism`, `neon`, `radical`, `dracula`, `nord`, `catppuccin` (4 flavors), `cyberpunk`, `gruvbox`, `synthwave`, `midnight`, `retrowave`, `solarized`, plus custom hex colors.
- **Zero Rate-Limit Breakage & Camo Proxy Bypass** — Dual LRU + Redis caching (2h TTL) protects against GitHub's 5,000 req/h limit, while server-side Base64 avatar embedding ensures images always render on `camo.githubusercontent.com`.
- **Private Repos & Organizations (1-Click OAuth)** — Connect via read-only GitHub App OAuth (or PAT) with AES-256-GCM encryption at rest and full GDPR export/purge controls.
- **SVG + PNG Export & 7 Languages** — Render crisp vector SVGs or raster PNGs (`&format=png`) localized in `en`, `es`, `fr`, `de`, `pt`, `ja`, and `zh`.
- **Enterprise-Grade Security** — OWASP Top 10 audited, strict regex & XML/XSS sanitization, Fastify Helmet headers, tiered IP rate limiting, and non-root Docker execution.

---

## ⚡ Quick Start (Paste Into Your GitHub README)

Replace `your-username` with your GitHub handle, or build your full README visually at **[gitcard-studio.creativecode.com.co](https://gitcard-studio.creativecode.com.co/)**:

```markdown
<!-- General Stats Card -->
[![GitHub Stats](https://gitcard-studio.creativecode.com.co/api/stats?username=your-username&theme=tokyonight&locale=en)](https://gitcard-studio.creativecode.com.co/)

<!-- Most Used Languages Card -->
[![Top Languages](https://gitcard-studio.creativecode.com.co/api/languages?username=your-username&theme=tokyonight&locale=en)](https://gitcard-studio.creativecode.com.co/)

<!-- 7x24 Commit Habit Heatmap Matrix -->
[![Commit Activity](https://gitcard-studio.creativecode.com.co/api/commit-activity?username=your-username&theme=neon&locale=en)](https://gitcard-studio.creativecode.com.co/)

<!-- Profile Views Badge -->
[![Profile Views](https://gitcard-studio.creativecode.com.co/api/badge?username=your-username&type=views&color=38bdf8)](https://gitcard-studio.creativecode.com.co/)
```

---

## ✨ Live SVG Card Showcase

*Every card below is rendered live by the GitCard Studio API — click any card to customize it in the Studio:*

<div align="center">

| 📊 General Stats (`dark`) | 💻 Most Used Languages (`tokyonight`) |
| :---: | :---: |
| [![General Stats Card](https://gitcard-studio.creativecode.com.co/api/stats?username=joaltoroc&theme=dark&locale=en)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=dark&locale=en) | [![Languages Card](https://gitcard-studio.creativecode.com.co/api/languages?username=joaltoroc&theme=tokyonight&locale=en)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=tokyonight&locale=en) |

| 📅 7x24 Commit Habit Heatmap (`neon`) | 🔥 Contribution Streak (`radical`) |
| :---: | :---: |
| [![Commit Activity Matrix](https://gitcard-studio.creativecode.com.co/api/commit-activity?username=joaltoroc&theme=neon&locale=en)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=neon&locale=en) | [![Contribution Streak Card](https://gitcard-studio.creativecode.com.co/api/streak?username=joaltoroc&theme=radical&locale=en)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=radical&locale=en) |

| 🎖️ Developer Rank (`glassmorphism`) | ⭐ Top Repositories (`solarized`) |
| :---: | :---: |
| [![Developer Rank Card](https://gitcard-studio.creativecode.com.co/api/rank?username=joaltoroc&theme=glassmorphism&locale=en)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=glassmorphism&locale=en) | [![Top Repositories Card](https://gitcard-studio.creativecode.com.co/api/top-repos?username=joaltoroc&theme=solarized&locale=en)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=solarized&locale=en) |

| 🏆 Milestone Trophies (`dark`) |
| :---: |
| [![GitHub Trophies Card](https://gitcard-studio.creativecode.com.co/api/trophies?username=joaltoroc&theme=dark&locale=en)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=dark&locale=en) |

</div>

---

## 🥊 Comparison vs. Traditional Alternatives

| Capability | GitCard Studio | Traditional Alternatives (`github-readme-stats`, etc.) |
| :--- | :--- | :--- |
| **Uptime & Rate-Limit Protection** | Dual **LRU + Redis Cache (2h TTL)** prevents GitHub API exhaustion. | ⚠️ Public instances frequently rate-limited, causing broken images. |
| **Private Repos & Organizations** | **1-click GitHub App OAuth** with AES-256-GCM encrypted token storage. | ❌ Manual PAT workarounds or no private metrics support. |
| **GitHub Camo Proxy Reliability** | **Server-side Base64 avatar embedding** works reliably behind Camo. | ⚠️ External avatar URLs often fail to load on GitHub profiles. |
| **Commit Habit Heatmap (7x24)** | Full **168-cell weekly/hourly coding routine matrix**. | ❌ Unavailable or limited to basic daily totals. |
| **Themes & Output Formats** | **18 curated themes + Custom palette**, **SVG & PNG** export, **7 languages**. | ⚠️ Limited themes, SVG-only, manual query tuning. |
| **Interactive Studio & README Builder** | **Astro web studio** with live preview, layout picker, and 1-click Markdown copy. | ❌ Requires hand-editing raw URL query strings. |
| **Security Posture** | **OWASP Top 10 audited**, strict regex validation, Helmet, non-root Docker. | ⚠️ Historically prone to SVG injection, ReDoS, or SSRF issues. |

---

## 📡 API Endpoints

Base URL: `https://gitcard-studio.creativecode.com.co`

| Endpoint | Description | Required Params |
| :--- | :--- | :--- |
| `GET /api/stats` | General profile stats (commits, stars, PRs, issues, followers, forks) | `username` |
| `GET /api/languages` | Byte-weighted top programming languages card | `username` |
| `GET /api/commit-activity` | 7x24 weekly hourly commit habit heatmap matrix | `username` |
| `GET /api/streak` | Current streak, longest streak, and total active days | `username` |
| `GET /api/rank` | Automated developer grade card (`S+`, `A+`, `B`, etc.) | `username` |
| `GET /api/trophies` | Milestone achievements and GitHub trophies | `username` |
| `GET /api/top-repos` | Highlight card for top starred repositories | `username` |
| `GET /api/tech-stack` | Visual technology stack card inferred from repositories | `username` |
| `GET /api/repo` | Featured card for a single repository | `username`, `repo` |
| `GET /api/repo-views` | Styled view counter card for a specific repository | `username`, `repo` |
| `GET /api/sponsors` | GitHub Sponsors overview (monthly & one-time sponsors) | `username` |
| `GET /api/today-status` | Live badge showing today's commit status | `username` |
| `GET /api/timeline-matrix` | Hourly commit distribution matrix across time periods | `username` |
| `GET /api/views` | Real-time profile or project views counter badge | `username` *(optional `repo`)* |
| `GET /api/badge` | Customizable Shields.io-style SVG badge | `username`, `type` |

### Common Query Parameters

| Parameter | Values | Default |
| :--- | :--- | :--- |
| `username` | Valid GitHub username or organization (`/^[a-z\d](?:[a-z\d]\|-(?=[a-z\d])){0,38}$/i`) | *Required* |
| `theme` | `dark`, `light`, `neon`, `glassmorphism`, `solarized`, `radical`, `tokyonight`, `catppuccin_latte`, `catppuccin_frappe`, `catppuccin_macchiato`, `catppuccin_mocha`, `dracula`, `nord`, `cyberpunk`, `gruvbox`, `synthwave`, `midnight`, `retrowave` | `dark` |
| `locale` / `lang` | `en`, `es`, `fr`, `de`, `pt`, `ja`, `zh` | `es` |
| `format` | `svg`, `png` | `svg` |
| `card_width` | Custom pixel or percentage width (e.g., `495`, `100%`) | Card default |

---

## 🚀 Self-Hosting & Local Development

### Prerequisites

- **Node.js** v24+
- **pnpm** v12+ (workspace package manager)
- **PostgreSQL** (and optional **Redis** for distributed caching)
- *(Optional)* GitHub Personal Access Token (`GITHUB_TOKEN`) to raise the API rate limit to 5,000 req/h

### Local Setup

```bash
git clone https://github.com/creativecodeco/gitcard-studio.git
cd gitcard-studio
pnpm install
cp .env.example .env
```

Configure the key environment variables in `.env`:
- `GITHUB_TOKEN`: GitHub PAT for higher API quotas.
- `ENCRYPTION_KEY`: 64-character hex secret for AES-256-GCM token encryption.
- `METRICS_KEY`: Required secret key protecting `/api/metrics` and `/admin/metrics` (returns `403` when unset).
- `DATABASE_URL` (or `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_DATABASE`).
- `REDIS_URL` *(optional)*: Enables distributed Redis caching with automatic in-memory LRU fallback.

### Scripts

```bash
pnpm dev            # Run NestJS + Fastify backend in watch mode (http://localhost:3000)
pnpm dev:frontend   # Run Astro frontend dev server
pnpm build          # Compile Astro static frontend + NestJS backend
pnpm start          # Start production server
pnpm test           # Run Vitest unit & integration test suites (backend + frontend)
pnpm test:e2e       # Run Playwright end-to-end test suite
pnpm scan:all       # Run security, code integrity, architecture, best-practices & dependency scans
pnpm format:check && pnpm lint
```

<details>
<summary><strong>🏗️ Project Architecture (Clean Architecture Monorepo)</strong></summary>

```text
gitcard-studio/
├── backend/src/
│   ├── domain/              # Pure business entities & repository contracts
│   ├── use-cases/           # Application orchestrators (cards, history, metrics, tokens, users)
│   ├── adapters/            # SVG/PNG presenters, image converter, GitHub & TypeORM repositories
│   ├── infrastructure/      # Redis/LRU cache, PostgreSQL/TypeORM, AES-256-GCM security, i18n, logger
│   ├── modules/             # NestJS + Fastify controllers (cards, auth, tokens, metrics, webhooks, api-v1)
│   └── main.ts              # Fastify bootstrap with Helmet, CORS, rate-limit, Brotli/Gzip & ETag
├── frontend/src/            # Static Astro 7 web studio
│   ├── components/          # ControlPanel, CardPreview, CardFilterBar, SampleReadmeSection, modals
│   ├── pages/               # index, help center, privacy, terms, admin/metrics, sitemap
│   └── utils/               # Card URL builder, README generator, AEAD encrypted storage, 7-locale i18n
└── Dockerfile               # Multi-stage node:24-alpine image running as non-root `node` user
```

</details>

<details>
<summary><strong>📊 Admin Metrics Dashboard & 🔒 OWASP Security</strong></summary>

- **Admin Dashboard (`/admin/metrics`)**: Authenticated via `x-api-key` header against `METRICS_KEY`. Displays real-time KPIs (total renders, active users, verified README profiles), card-type breakdown charts, Camo vs. direct web traffic analytics, and automated single/batch GitHub profile README verification.
- **OWASP Top 10 Alignment**: Strict regex & XML/HTML escaping (`escapeXml`, `sanitizeColor`, `sanitizeBadgeLabel`), SSRF hostname/IP validation on outbound requests, AES-256-GCM encrypted OAuth/PAT tokens & `HttpOnly` session cookies, tiered Fastify rate limiting returning SVG error cards on quota exhaustion, and `403` secure-by-default metrics protection. See [SECURITY.md](SECURITY.md) for responsible disclosure.

</details>

<details>
<summary><strong>🐳 Docker & Coolify Deployment</strong></summary>

1. Create a new **Application** in Coolify connected to this GitHub repository.
2. Select **Dockerfile** as the build pack and expose port `3000`.
3. Provision a **PostgreSQL** service (and optionally **Redis**).
4. Set environment variables (`DATABASE_URL` or `DB_*`, `ENCRYPTION_KEY`, `GITHUB_TOKEN`, `METRICS_KEY`).
5. Click **Deploy** — the multi-stage `Dockerfile` builds both Astro and NestJS and runs as the non-privileged `node` user.

</details>

---

## 💖 Support & Contributing

- **Sponsor ongoing development:** [GitHub Sponsors (@joaltoroc)](https://github.com/sponsors/joaltoroc)
- **Contribute:** Read [CONTRIBUTING.md](CONTRIBUTING.md) for style guidelines, Clean Architecture boundaries, and PR checks.
- **License:** Released under the [MIT License](LICENSE). Maintained by **[CreativeCode.com.co](https://creativecode.com.co)**.
