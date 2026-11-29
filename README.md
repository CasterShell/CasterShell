# Hi, I'm Kenneth Oms 👋

**AI Engineer | Applied AI Systems, Agent Evaluation & Full-Stack Architecture**

I build production AI systems with an emphasis on **evals, deterministic guardrails, protocol engineering (MCP / OAuth 2.1), and reliable full-stack infrastructure**. Combining 11+ years of experience scaling high-traffic web architectures and production data pipelines with formal Computer Science foundations (Oregon State University), I design agentic and data-intensive products that hold up under real-world failure modes.

Currently leading AI-driven growth, data infrastructure, and discovery platforms at **Phreesia (MediFind.com)** while engineering **GoalRival**, **GAMRAPP**, and open-source AI agent tooling.

---

### 🤖 Open-Source AI Engineering & Systems Projects

| Project | Focus | Highlights |
|---|---|---|
| [**blind-vlm-eval**](https://github.com/CasterShell/blind-vlm-eval) | Multimodal VLM Evals | Blind shuffled append-only human labeling UI, canary-verified isolated VLM batch scorer, LODO fold-scaled baselines, and hard anti-leakage guards (Python, 112 tests). |
| [**agent-evals**](https://github.com/CasterShell/agent-evals) | Agent Evals & Guardrails | Sandboxed behavioral evaluation harness for coding agents, 24-case pre-tool security guardrail suite, LLM-as-a-judge rubric scorer, real-session reliability auditing, and local trace dashboard (Python). |
| [**remote-mcp-server**](https://github.com/CasterShell/remote-mcp-server) | MCP Protocol & OAuth 2.1 | Remote Streamable HTTP MCP server (`2026-07-28` + `2025-11-25`) with a built-in OAuth 2.1 Authorization Server (PKCE S256, CIMD, DCR, RFC 9728 metadata), Zod output schemas, SSRF protection, gzip uploads, and on-host Whisper STT (Node.js). |
| [**approval-gate-agent**](https://github.com/CasterShell/approval-gate-agent) | Human-in-the-Loop Safety | Zero-dependency webhook approval gate enforcing deterministic policy-as-code, HMAC-SHA256 verification, prompt-injection defense against spoofed pre-approvals, `ntfy` push notifications, and append-only audit logs (Node.js, 28 tests). |
| [**autonomous-issue-runner**](https://github.com/CasterShell/autonomous-issue-runner) | Unattended Agent Runner | Autonomous issue-to-deploy supervisor loop with 3-tier autonomy boundaries (`AUT-0/1/2`), multi-encoding secret-exfiltration tripwires, TOCTOU-safe (`dev`/`ino`) file reads, and same-origin live deploy verification (Node.js). |
| [**pr-recap-gate**](https://github.com/CasterShell/pr-recap-gate) | AI PR Governance CI | Zero-dependency GitHub Actions gate for AI-assisted PRs: enforces reversibility (`One-way`/`Two-way` door), required sections, and longest-prefix subsystem impact coverage with config drift detection (Python, 24 tests). |
| [**rig-morning-digest**](https://github.com/CasterShell/rig-morning-digest) | Agent Observability | Resident lane heartbeat, server-rendered status board, and overnight run-log digest service documented with Architecture Decision Records (Hono + TypeScript + JSX). |

### 🚀 Production & Private Systems

| Project | Access | Highlights |
|---|---|---|
| [**GoalRival**](https://goalrival.com) | Live Product *(Private Repo)* | Production Next.js 16 + Supabase cycling platform; 60 test suites, 3 CI gates (`pr-recap-gate`, unit/E2E, 2-hour `ntfy` DB outage alerting), OSM/Wikipedia geospatial pipelines, and documented Postgres incident postmortems. |
| [**GAMRAPP**](https://www.gamrapp.com) | Live Product *(Private Repo)* | Multi-platform game discovery app (Next.js / Drizzle / iOS / Android); engineered Steam OpenID + throttled catalogue sync, first-party event ingestion & weekly engagement analytics, 30-day Drizzle cache layer, and crawl-optimized pagination. |
| **Kenning** | Private Research *(762 Tests)* | Empirical multimodal vision-model benchmark on fixed coastal cameras with blind human labeling, append-only scoring harnesses, and anti-leakage evaluation (core framework open-sourced in [**blind-vlm-eval**](https://github.com/CasterShell/blind-vlm-eval)). |

---

### 🔧 Core Stack & Architecture Focus

* **AI Systems & Evals:** Model Context Protocol (MCP), OAuth 2.1, Agent Evaluation Harnesses, LLM-as-a-Judge, Pre-Tool Security Guardrails, Human-in-the-Loop Workflows, Whisper / Open-Source LLMs
* **Languages:** Python, TypeScript, JavaScript, SQL, Swift, Kotlin
* **Full-Stack & Data:** Next.js, React, Node.js, Hono, Drizzle ORM, Supabase (Postgres / Auth / RLS), Apache Airflow, BigQuery, Elasticsearch, Vercel
* **Reliability & Platform Engineering:** CI/CD (GitHub Actions), Incident Postmortems, SSRF & Credential Isolation, Datadog, SpeedCurve, Core Web Vitals, Crawl Architecture

---

### 🚀 Featured Production Engineering Work

#### 🚴 GoalRival — Founder & Full-Stack Engineer *(Private Production App — [goalrival.com](https://goalrival.com))*
Production cycling trail discovery and gamified weekly-goal platform built on **Next.js 16, Supabase (Postgres/Auth/RLS), and Python geospatial pipelines**:
* **Reliability & CI Discipline:** 60 automated test suites (TypeScript, Python, and Playwright E2E), 3 GitHub Actions pipelines (unit checks, PR system-recap enforcement, and automated 2-hour Supabase health alerting via `ntfy`), plus documented production Postgres/Supabase incident postmortems and hot-path indexing migrations.
* **Geospatial Data Pipelines:** Automated OpenStreetMap and Wikipedia enrichment pipelines generating elevation profiles, cue sheets, and trail safety scores across thousands of statically cached pages.

#### 🎮 GAMRAPP — Full-Stack Contributor *(Next.js / TypeScript / Drizzle / iOS / Android — [gamrapp.com](https://gamrapp.com))*
Active contributor to a multi-platform game discovery and collection product:
* **Steam OpenID & Asset Sync:** Built full Steam authentication and library import workflows using `google-auth-library` and server-side JWT verification. Programmed API routes to map third-party Steam App IDs against the IGDB API with an automated play-state sync.
* **30-Day DB Cache Layer:** Engineered a multi-device screenshot carousel utilizing custom relational database schemas and automated migrations via Drizzle ORM to cache external API payloads for 30 days.
* **Crawl-Optimized Navigation:** Re-architected category discovery views to run on high-performance pagination, deploying self-referencing canonical URLs and crawler sequencing tags to maximize index efficiency.

#### 🏥 Phreesia (MediFind.com) — Senior Product Growth Manager
Orchestrate a cross-functional pod of software developers, data scientists, and UX designers to build highly scalable discovery and transaction frameworks:
* **System Diagnostic Airflow Pipelines:** Engineered custom Apache Airflow data pipelines to aggregate comprehensive connection metrics, integrating dial-tracking fields to isolate and resolve failure paths in an internal Voice AI scheduler.
* **Automated Data-Quality Pipelines:** Programmed automated Python scripts utilizing Insurance Payer APIs to transform raw data dumps into structured JSON payloads, driving live ingestion into BigQuery and Elasticsearch to refresh millions of provider records.
* **Widget & Framework Optimization:** Refactored and optimized legacy client-side JavaScript finder widgets deployed across third-party B2B healthcare client ecosystems, mitigating runtime script bottlenecks. Led the core transition from infinite scroll to pagination, boosting site-wide crawl indexation by 66%.

#### 🌊 Kenning — Applied Vision Evaluation Research *(Private)*
Two-part empirical benchmark testing multimodal vision models against classical formulas on fixed coastal inlet cameras, featuring blind shuffled human labeling, append-only scoring harnesses, deterministic day-draw sampling, and **762 unit tests** running in CI.

---

### 📈 Proven Career Impact

* Expanded organic search discovery from under 1M to 1.8M monthly visits at MediFind (66% growth in 90 days).
* Scaled AI-driven engine referral traffic (GPT, Perplexity, Gemini) by over 70%.
* Cut crawled-but-not-indexed URL bloat by 50% (saving 3 million server resource requests).
* Managed the Google One Tap client integration, driving a 421% explosion in new user registration conversions.
* Previously engineered and directed technical search platforms for **Zocdoc**, **OpenStore**, **What to Expect / BabyCenter**, and **Zillow (StreetEasy)**.

---

### 🎓 Background & Credentials

* **Post-Baccalaureate, Computer Science** — Oregon State University *(In Progress)*
* **B.A. in English** — University of Central Florida, 2014

---

### 📫 Connect With Me

* **LinkedIn:** [linkedin.com/in/kennethom](https://www.linkedin.com/in/kennethom/)
* **Live Products:** [goalrival.com](https://goalrival.com) · [gamrapp.com](https://gamrapp.com)
