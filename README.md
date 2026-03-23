# Hi, I'm Ken 👋

SEO Lead | Aspiring Applied AI Engineer | Full Stack Developer in Training

I'm an SEO and growth leader with 11+ years of experience driving organic traffic and building data-driven products across healthcare, real estate, e-commerce, and media. I use Python and SQL to solve real business problems — from scraping and transforming public datasets at scale to building AI-powered content tools. Currently expanding into full stack development and applied AI engineering through a Post-Bacc in Computer Science at Oregon State University, with a focus on JavaScript, modern web technologies, and AI-driven applications.

Currently leading SEO, SEM, and AI-driven growth at Phreesia (MediFind.com) and building GAMRAPP on the side.

## 🔧 What I Work With

**Languages:** Python, SQL, JavaScript, TypeScript

**Full Stack:** Next.js, React, NextAuth, Drizzle ORM, Vercel, Node.js

**SEO & Analytics:** Google Analytics (GA4), Google Search Console, BigQuery, Screaming Frog, Botify, SEMrush, Ahrefs, Sistrix, Looker

**Data & Automation:** Pandas, web scraping, data pipelines, A/B testing

**APIs & Integrations:** Steam API, IGDB API, Google One Tap, Steam OpenID

**AI/ML:** Open-source LLMs (GPT-2), prompt engineering, AI-assisted content workflows, Claude Code for AI-assisted development

**Currently Learning:** Full stack development, applied AI engineering

**Collaboration:** Jira, Agile/Scrum, cross-functional product pods

## 📌 Featured Projects

### GAMRAPP — Full Stack Contributions (Private Repo)

Active contributor to GAMRAPP, a game discovery and collection platform. Building production features using Next.js, TypeScript, NextAuth, and Drizzle ORM, deployed on Vercel. Features are built using AI-assisted development with Claude Code — I scope the features, architect the solutions, review the output, QA, and ship to production. Key PRs include:

**Steam Authentication & Library Import (Merged — 20 files changed, 11 commits)**
Built full Steam sign-in and library import flow. Added Steam as a NextAuth CredentialsProvider using OpenID, created API routes for authentication and callback verification, and built a library import feature that matches Steam games to IGDB via external_games API. Users can sign up with Steam, link accounts from their profile, and import their full game library with automatic play status detection. Included DB schema changes and a SteamImportModal component.

**Google One Tap Sign-In (Open — 12 files changed)**
Implemented Google One Tap authentication so unauthenticated users see a one-click sign-in prompt on any page without being redirected to /login. Built a new GoogleOneTap client component, added a NextAuth CredentialsProvider with server-side JWT verification using google-auth-library, and mounted it globally inside SessionProvider. Zero new env vars required — reuses the existing Google Client ID.

**Steam Screenshot Carousel (Open — 13 files changed)**
Built a responsive screenshot carousel for game detail pages. Fetches Steam app IDs from IGDB, pulls screenshots from the Steam Store API with 30-day DB caching, and renders a GameScreenshotCarousel component with thumbnail strip (desktop), touch swipe + dots (mobile), keyboard navigation, and fade transitions. Added new columns to the cached_games schema with Drizzle migration.

**SEO-Optimized Pagination for Category Pages (Merged — 3 files changed)**
Added pagination to genre and platform hub pages at 24 games per page. Implemented unique page titles, self-referencing canonical URLs, and rel="prev"/rel="next" link tags for proper crawler sequencing. Increased IGDB fetch limit from 50 to 200 games per category and built a Pagination component with prev/next arrows and ellipsis.

### GPT OSS Article Rewriter

A Python tool that uses an open-source GPT model to rewrite poorly formatted articles into clean, usable content. Built to automate content cleanup at scale for SEO workflows.

### Florida Doctor Profile Data

Data scraping initiative targeting public government health databases to gather fresh, accurate doctor profile information — enabling large-scale profile refreshes that improve search rankings and organic traffic.

### 100 Days of Code (Python)

My journey through the 100 Days of Code Python course. Includes custom solutions alongside course material — focused on building real programming fundamentals.

### Snake Game

Classic snake game built in Python as part of the 100 Days of Code challenge. A fun way to practice OOP and game logic.

### Mail Merge

Python automation script for generating personalized letters from templates — a practical tool for outreach and communications at scale.

## 📈 What I've Done

- Grew organic traffic from under 1M to 1.8M monthly visits at MediFind.com (66% increase in 90 days)
- Drove 70%+ growth in AI-driven traffic (GPT, Perplexity, Gemini referrals)
- Increased site-wide indexation by 66%, cutting crawled-but-not-indexed URLs from 6M to 3M
- Led Google One Tap integration that boosted new user registrations by 421%
- Built Python scripts to transform raw public data dumps into structured datasets for SEO at scale
- Previously led SEO at Zocdoc, OpenStore, What to Expect / BabyCenter, and Zillow (StreetEasy)

## 🎓 Background

**Post-Bacc in Computer Science** — Oregon State University (in progress)

**B.A. in English** — University of Central Florida, 2014

## 📫 Let's Connect

**LinkedIn:** linkedin.com/in/kennethom

**Email:** k3noms@gmail.com

**GAMRAPP:** gamrapp.com