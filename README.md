# Hi, I'm Kenneth Oms 👋

**Senior AI Product & Engineering Builder**

11+ years scaling consumer marketplaces, discovery platforms, and production data systems (**Phreesia / MediFind**, **Zocdoc**, **OpenStore**, **BabyCenter**, **Zillow / StreetEasy**), paired with formal Computer Science training (Oregon State University) and hands-on AI systems engineering. I ship 0-to-1 production AI products — from a Voice AI booking agent across 15,000+ doctor offices to blind VLM evaluation harnesses, OAuth 2.1 MCP servers, and deterministic agent guardrails.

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
| [**GAMRAPP**](https://www.gamrapp.com) | Live Product *(Private Repo)* | [▶ Watch the 24-second trailer](https://castershell.github.io/gamr-trailer/) · [See the Discord app](https://castershell.github.io/gamr-trailer/discord/). Multi-platform game discovery app (Next.js / Drizzle / iOS / Android): v2 LLM content pipeline (IGDB/Steam, 100/day cap), Steam import optimized from N+1 to 2 total queries, first-party engagement analytics, Resend/Firebase lifecycle messaging, and 13 parallel worktree PRs merged in 3 days. |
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
* **GAMR trailer:** [castershell.github.io/gamr-trailer](https://castershell.github.io/gamr-trailer/)
