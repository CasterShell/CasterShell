# Hi, I'm Kenneth Oms 👋

**Senior AI Product & Engineering Builder**

11+ years scaling consumer marketplaces, discovery platforms, and production data systems (**Phreesia / MediFind**, **Zocdoc**, **OpenStore**, **BabyCenter**, **Zillow / StreetEasy**), paired with formal Computer Science training (Oregon State University) and hands-on AI systems engineering. I ship 0-to-1 production AI products — from a Voice AI booking agent across 15,000+ doctor offices to blind VLM evaluation harnesses, OAuth 2.1 MCP servers, and deterministic agent guardrails.

---

### ⚡ Recently Shipped — GAMR *(Private Production Repos)*

Co-built [**GAMR**](https://www.gamrapp.com) — a game discovery and review platform live across Web, iOS, and Android (**200+ registered users**). Because GAMR's production repos are private, here is a 6-day shipping snapshot (**Dec 8–14, 2026 · 23 PRs · +22.9k LOC · 181 files**):

**[→ Explore the Interactive Shipping Dossier](https://castershell.github.io/gamr-trailer/shipped/)** · **[▶ Watch 24s Trailer](https://castershell.github.io/gamr-trailer/)** · **[💬 See Discord `/gamr` App](https://castershell.github.io/gamr-trailer/discord/)** · **[🔎 13-Task SEO Indexation Handoff](https://castershell.github.io/gamr-indexation-handoff/)**

<p align="left">
  <a href="https://castershell.github.io/gamr-trailer/shipped/">
    <img src="https://castershell.github.io/gamr-trailer/discord/shots/gamr-game-marathon.png" width="660" alt="Live /gamr game Discord card showing live Steam player counts, 7-day trend sparkline, GAMR rating, and one-tap shelf buttons" />
  </a>
</p>

| Workstream | Stack | What Shipped |
|---|---|---|
| **Discord `/gamr` App & Visual Card Engine** | Next.js · Satori · Discord V2 | **9 merged PRs (+13.9k LOC):** ADR 0002, normalized `user_platform_accounts` schema, serverless `/gamr` commands, on-demand 1200×630 Swiss-editorial PNGs with live Steam sparklines, and `/connect/discord` OAuth intent resume. |
| **Xbox Auth & Play History Import** | TypeScript · Drizzle · Xbox Live | **6 merged PRs (+5.0k LOC):** Executable API spikes, ADR 0003, paginated play-history ingestion with cross-edition playtime merging, OAuth token exchange, and additive migration. |
| **Cross-Platform Drag-to-Reorder Lists** | Next.js · SwiftUI · Compose | **4 PRs (+1.0k LOC):** Shared `PUT /api/lists/[slug]/items/order` API (`409` stale guard) powering accessible web DnD, SwiftUI `DropDelegate`, and Jetpack Compose `LazyColumn` long-press reorder. |
| **iOS Social Discovery & Interactive Mocks** | SwiftUI · XCTest · HTML | **3 PRs (+3.9k LOC):** Newest-first list sorting, curated Community Users tab with inline Follow, and 1-card Home Check-In + "Gamers Like You" snapshot validated first in 2,045 LOC of offline HTML prototypes. |
| **Remotion 4 Trailer & Audio Swarm** | Remotion 4 · React 19 · FFmpeg | **3 rendered 24s MP4s** (16:9, 9:16, App Store) with a 120 BPM beat-locked soundtrack and synthesized custom outro SFX, published to GitHub Pages. |

<details>
<summary><strong>View full 23-PR shipping log (Dec 8–14, 2026)</strong></summary>

<br />

| Date | Repo & PR | State | Diff | Summary |
|---|---|---|---|---|
| 2026-12-14 | `GAMR-iOS #84` | Open | `+1,675 / -62` | Streamlined 1-card Home check-in + "Gamers Like You" snapshot routing to Community Users + 953-line HTML mock |
| 2026-12-14 | `GAMR-iOS #83` | Open | `+2,147 / -24` | Curated Community Users tab discovery, optimistic inline Follow, XCTest suite + 1,092-line HTML mock |
| 2026-12-14 | `GAMR-iOS #82` | Open | `+109 / -8` | Sort Community and Profile lists newest-first by `createdAt` + unit tests |
| 2026-12-13 | `GAMR-Android #41` | Open | `+245 / -28` | Native Jetpack Compose press-and-hold drag reorder with edge auto-scroll & rollback |
| 2026-12-13 | `GAMR-iOS #81` | Open | `+153 / -1` | Native SwiftUI `onDrag`/`onDrop` `DropDelegate` list reorder with flush-on-disappear & rollback |
| 2026-12-13 | `Gamr-Next #245` | Open | `+428 / -76` | Accessible Web drag-to-reorder (touch long-press, 8px mouse threshold, full keyboard DnD) |
| 2026-12-13 | `Gamr-Next #244` | Open | `+193 / -2` | Owner-only `PUT /api/lists/[slug]/items/order` API contract with `409` conflict checks |
| 2026-12-12 | `Gamr-Next #241` | Merged | `+1,034 / -220` | Dedicated `/connect/discord` onboarding flow with post-OAuth intent resume & bfcache reset |
| 2026-12-12 | `Gamr-Next #240` | Merged | `+709 / -422` | Swiss × Editorial cover-tint card redesign, zero-fetch bundled Inter + Latin-Ext fonts & 1-row shelf/rate bar |
| 2026-12-12 | `Gamr-Next #239` | Merged | `+2,848 / -114` | On-demand Visual Hero `/gamr game` PNG renderer with live Steam charts, 7-day sparkline & Components V2 |
| 2026-12-12 | `Gamr-Next #238` | Merged | `+52 / -12` | Fix Vercel ignore-build step skipping code PRs whose trailing commit is docs-only |
| 2026-12-12 | `Gamr-Next #237` | Merged | `+1,323 / -44` | Xbox shared server foundation: feature flags, sign-in token exchange, migration `0038`, placeholder rules |
| 2026-12-12 | `Gamr-Next #236` | Merged | `+22 / -17` | Align Xbox handoff and ADRs with verified email ruling |
| 2026-12-12 | `Gamr-Next #235` | Merged | `+97 / -12` | Continuation-token pagination (loop-safe) for fallback Xbox play history |
| 2026-12-10 | `Gamr-Next #232` | Merged | `+824 / -0` | Xbox play history fetcher, title cleaning & cross-edition playtime summation |
| 2026-12-10 | `Gamr-Next #230` | Merged | `+1,187 / -2` | ADR 0003 + executable auth/history spikes + cross-platform Web/iOS/Android task plan |
| 2026-12-10 | `Gamr-Next #228` | Merged | `+3 / -1` | Sync ADR 0002 verified Discord username override rule with merged code |
| 2026-12-09 | `Gamr-Next #225` | Merged | `+8 / -8` | Sync ADR 0002 feature flags and rollback steps with `main` |
| 2026-12-09 | `Gamr-Next #224` | Merged | `+68 / -0` | Codify DB-migration-first merge & deploy protocol as a reusable agent skill |
| 2026-12-09 | `Gamr-Next #223` | Merged | `+3,508 / -258` | Cohesive multi-platform `<ProviderButtons />`, profile visibility controls & dynamic 1200×630 Discord OG embeds |
| 2026-12-09 | `Gamr-Next #222` | Merged | `+3,903 / -21` | Normalized `user_platform_accounts` schema, Discord OAuth + connections & serverless `/gamr` app |
| 2026-12-09 | `Gamr-Next #221` | Merged | `+793 / -0` | ADR 0002 for Discord sign-in, `/gamr` app & platform accounts + verification spike |
| 2026-12-08 | `Gamr-Next #220` | Merged | `+1,558 / -0` | Research synthesis & spike evaluating Microsoft Xbox CLI and Xbox Live game history APIs |

</details>

---

### 🤖 Open-Source AI Engineering & Systems Projects

| Project | Focus | Highlights |
|---|---|---|
| [**blind-vlm-eval**](https://github.com/CasterShell/blind-vlm-eval) | Multimodal VLM Evals | Blind shuffled append-only human labeling UI, canary-verified isolated VLM batch scorer, LODO fold-scaled baselines, and hard anti-leakage guards (Python, 112 tests). |
| [**agent-evals**](https://github.com/CasterShell/agent-evals) | Agent Evals & Guardrails | Sandboxed behavioral evaluation harness for coding agents, 24-case pre-tool security guardrail suite, LLM-as-a-judge rubric calibrated against human labels, and local trace dashboard (Python, 37 tests). |
| [**remote-mcp-server**](https://github.com/CasterShell/remote-mcp-server) | MCP Protocol & OAuth 2.1 | Remote Streamable HTTP MCP server (`2026-07-28` + `2025-11-25`) with a built-in OAuth 2.1 Authorization Server (PKCE S256, CIMD, DCR, RFC 9728 metadata), Zod output schemas, SSRF protection, gzip uploads, and Whisper STT (Node.js). |
| [**approval-gate-agent**](https://github.com/CasterShell/approval-gate-agent) | Human-in-the-Loop Safety | Zero-dependency webhook approval gate enforcing deterministic policy-as-code, HMAC-SHA256 verification, prompt-injection defense against spoofed pre-approvals, `ntfy` push notifications, and append-only audit logs (Node.js, 28 tests). |
| [**autonomous-issue-runner**](https://github.com/CasterShell/autonomous-issue-runner) | Unattended Agent Runner | Autonomous issue-to-deploy supervisor loop with 3-tier autonomy boundaries (`AUT-0/1/2`), multi-encoding secret-exfiltration tripwires, TOCTOU-safe (`dev`/`ino`) file reads, and same-origin live deploy verification (Node.js). |
| [**pr-recap-gate**](https://github.com/CasterShell/pr-recap-gate) | AI PR Governance CI | Zero-dependency GitHub Actions gate for AI-assisted PRs: enforces reversibility (`One-way`/`Two-way` door), required sections, and longest-prefix subsystem impact coverage with config drift detection (Python, 24 tests). |
| [**rig-morning-digest**](https://github.com/CasterShell/rig-morning-digest) | Agent Observability | Resident lane heartbeat, server-rendered status board, and overnight run-log digest service documented with Architecture Decision Records (Hono + TypeScript + JSX). |

### 🚀 Production & Private Systems

| Project | Access | Highlights |
|---|---|---|
| [**GoalRival**](https://goalrival.com) | Live Product *(Private Repo)* | Sole author (500+ commits, Next.js 16 + Supabase + Python): 5,000+ trails, ~1,252 prerendered pages, ~50-script OSM/Wikipedia ETL pipeline, resilient GPS ride recorder, 60 test suites, 3 CI gates, 2 Postgres outage postmortems, and open-redirect/privilege-escalation fixes. |
| [**GAMRAPP**](https://www.gamrapp.com) | Live Product *(Private Repo)* | [Interactive Dossier](https://castershell.github.io/gamr-trailer/shipped/) · [▶ Trailer](https://castershell.github.io/gamr-trailer/) · [Discord App](https://castershell.github.io/gamr-trailer/discord/) · [SEO Handoff](https://castershell.github.io/gamr-indexation-handoff/). Multi-platform game discovery platform (Next.js / Drizzle / iOS / Android, 200+ users): cost-capped LLM content pipeline (IGDB/Steam, 100/day cap), Steam import optimized from N+1 to 2 total queries, first-party engagement analytics, Resend/Firebase lifecycle messaging, Discord `/gamr` visual cards, and Xbox play-history import. |
| **Kenning** | Private Research *(762 Tests)* | Empirical multimodal vision-model benchmark on fixed coastal cameras with blind human labeling, append-only scoring harnesses, and anti-leakage evaluation (core framework open-sourced in [**blind-vlm-eval**](https://github.com/CasterShell/blind-vlm-eval)). |

---

### 🏥 Production AI & Platform Leadership — Phreesia (MediFind.com)

* **Prosper AI Voice Agent (0-to-1):** Owned spec, vendor management, patient-data security, data flows, and call-script QA for a voice agent calling doctor offices to book patient appointments — enabled across **15,000+ offices**, scaling from **0 → 1,000 req/mo at launch → 2,000/mo at peak**.
* **End-to-End Referral Workflow:** Shipped PDF/JPEG upload, voice-agent verification, and automated faxing in 3 months, lifting appointment booking success on referral-required requests from **20% to 35%**.
* **Chloe Conversational Intake & Vertex AI OCR:** Lead PM for homepage conversational appointment intake (launched June 2026) and Gemini/Vertex AI insurance & referral OCR.
* **AI Data-Quality & Content Pipelines:** Built a BigQuery/Elasticsearch/insurer API pipeline using Claude to diff provider profiles into structured JSON (lifting appointment success to **37%** on refreshed profiles) and partnered with Data Science to refresh **1,200+ medical content pages** via an internal AI model.
* **Scale, Growth & Tooling:** Grew monthly organic visits from **<1M to 1.8M**, scaled AI search referrals (ChatGPT, Perplexity, Gemini) **70%+**, cut crawled-but-not-indexed URLs from **6M to 3M (+66% indexation)**, lifted registrations **421%** via Google One Tap, and built an HTTP/1+2 Googlebot TTFB diagnostic CLI used by engineers pre-release.

---

### 🔧 Core Stack

* **AI Systems & Evals:** Model Context Protocol (MCP), OAuth 2.1, LLM-as-a-Judge, Blind VLM Evaluation, Deterministic Guardrails, Human-in-the-Loop Workflows, Voice AI, Vertex AI / Gemini, Anthropic SDK
* **Engineering & Data:** Python, TypeScript, JavaScript, SQL, Next.js, React, Node.js, Hono, Supabase (Postgres / RLS), Drizzle ORM, BigQuery, Elasticsearch, Apache Airflow, Playwright, GitHub Actions, Datadog, SpeedCurve
* **Background:** Post-Baccalaureate in Computer Science — Oregon State University *(In Progress)* · B.A., University of Central Florida · Previously **Zocdoc**, **OpenStore**, **What to Expect / BabyCenter**, and **Zillow (StreetEasy)**

---

### 📫 Connect

* **LinkedIn:** [linkedin.com/in/kennethom](https://www.linkedin.com/in/kennethom/)
* **Live Products:** [goalrival.com](https://goalrival.com) · [gamrapp.com](https://gamrapp.com)
* **GAMR Showcase:** [Shipping Dossier](https://castershell.github.io/gamr-trailer/shipped/) · [24s Trailer](https://castershell.github.io/gamr-trailer/) · [Discord App](https://castershell.github.io/gamr-trailer/discord/) · [SEO Handoff](https://castershell.github.io/gamr-indexation-handoff/)
