# workspace-test

## 1. What is this project?

**Ojapilot** is an autonomous AI marketing web application (desktop-first, mobile-responsive) aimed at Nigerian SMEs/D2C brands and global solo founders.

Based on `ojapilot-prd-v03.md` and `ojapilot-agent.md`, its MVP includes:

* **Brand Kit & FAQ Grounding:** Users upload logos, brand voice, product photos, and pricing/FAQ so the AI never hallucinates prices or policies.

* **4 Day-1 Channels:**

  * **Instagram:** Single-image posts + comment & DM replies.

  * **LinkedIn:** Text or single-image posts + comment replies.

  * **Inbound Customer Email:** In-thread FAQ-grounded replies.

  * **Outbound Email Pitches:** Plain-text, single-touch personalized pitches (max 20/day/inbox, opt-out list, auto-pause if bounce rate > 5%).

* **Content Sourcing & Approval Queue:** Generates static visuals (no video), repurposes links/uploads, and routes all posts/pitches through human approval with 3-tier AI confidence escalation for customer replies.

* **Paystack Billing:** 7-day trial with usage caps, recurring NGN (₦35,000/mo) and USD (\$25/mo) plans, and a 72-hour grace period for failed renewals.

* **Planned Stack:** Next.js (App Router), TypeScript (`strict: true`), Tailwind CSS, Prisma ORM, Auth.js / NextAuth, Vercel AI SDK, Inngest, ESLint, and Vitest on Node v26.13.0 + `pnpm`.

> **Current state:** This folder contains only planning docs and agent skills (`ojapilot-agent.md`, `docs/ojapilot-prd-v03.md`, `docs/audit/`, and `agents/skills/`). No application code, `package.json`, or database schema exists yet.

## 2. Can I build this completely right now? If not, what is missing?

**Short answer:** I can build the complete application codebase locally (all 11 screens, Prisma schema, auth, AI grounding, Approval Queue, channel adapters, Inngest jobs, Paystack integration, and mocked Vitest tests) in incremental vertical slices—but it cannot run live end-to-end in production right now without the missing items below.

### What is missing

#### Third-Party Credentials & API Approvals (for live features)

* **AI provider key & model choice:** API key(s) for Vercel AI SDK text generation + static image generation (e.g., OpenAI, Gemini, Anthropic).

* **Meta (Instagram) App:** App ID, App Secret, webhook verify token, and Meta App Review (required for live IG publishing, comments, and DMs—can take weeks).

* **LinkedIn App:** Client ID, Client Secret, and API product approval.

* **Email & Storage:** Google/Microsoft OAuth credentials (and/or test SMTP credentials), a transactional email service for Ojapilot's own system alerts (verification, reconnect, dunning), and a media storage target (local disk for dev vs. Vercel Blob / S3 / R2 for logos, uploads, and AI images).

* **Paystack:** Test/Live secret keys, webhook secret, and pre-created NGN/USD plan codes.

* **Database choice:** `ojapilot-agent.md` specifies a local Prisma DB, but not yet whether to use SQLite or PostgreSQL locally.

#### Open Product Decisions (listed in `ojapilot-prd-v03.md`)

* **Trial flow:** Cardless 7-day trial vs. Paystack card authorization upfront?

* **LinkedIn scope:** Personal Profiles + Company Pages, or Company Pages only?

* **Outbound sending:** User's connected email/SMTP only, or also a managed Ojapilot sending domain?

* **Usage caps:** Confirm whether the assumed trial/paid caps in Section 4.1 are final.

* *(Optional)* `brand_guidelines.md` and `pricing_economics.md` are referenced in Section 4.3 as "to be created" (I can use a clean default design system if you don't have brand guidelines yet).

#### Minor Repo & Environment Setup Gaps

* **No project scaffold or Git repo yet:** `git init`, `package.json`, `prisma/schema.prisma`, `.env.example`, and `src/` still need to be created.

* **PowerShell `pnpm` policy:** Node v26.13.0 is installed, but Windows PowerShell blocks `pnpm.ps1` due to `ExecutionPolicy` (easily bypassed via `pnpm.cmd` or updating the policy).

* **File path mismatches in docs:** `ojapilot-agent.md` points to `./AGENTS.md`, `./ojapilot_prd_v0.3.md`, `./idea.md`, and `.agent/skills/<name>/SKILL.md`, whereas the actual files are at `ojapilot-agent.md`, `docs/ojapilot-prd-v03.md`, `docs/audit/idea.md`, and `agents/skills/<name>/skills.md`.

* **Explicit permissions required by your own rules:** Layer 4 of `ojapilot-agent.md` requires asking you before installing dependencies (`pnpm add`), running Prisma migrations, or modifying auth/OAuth/Paystack billing.

## Next Steps

If you want to start building now:

1. Confirm your answers to the **4 open product decisions** (or tell me to proceed with the PRD defaults).

2. Pick **PostgreSQL vs. SQLite** for local dev.

3. Give the go-ahead to **scaffold the Next.js + Prisma project** and install dependencies.

We can build it slice-by-slice with mocked external providers until your API keys are ready.


1. Yes the agent understood everything about the project.

2. I would add PostgreSQL for local dev.