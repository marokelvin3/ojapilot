# Ojapilot — Consolidated Fix Log

This log records every issue identified and fixed during the **PRD vs. `AGENTS.md` Conflict Audit** and the **5-Person Skills Audit**.

---

## Part 1: PRD (`v0.2` → `v0.3`) & `AGENTS.md` Harmonization Fixes

| # | Severity | Issue | File(s) Updated | Fix Applied | Status |
| :---: | :---: | :--- | :--- | :--- | :---: |
| 1 | **Critical** | **Conflicting Tech Stack & Soft Qualifiers** — PRD marked stack as `[Assumption]` while `AGENTS.md` labeled tools `*(recommended)*`. | `ojapilot_prd_v0.3.md` (Layer 4.2), `AGENTS.md` (Layer 2) | Replaced generic tech bullets in PRD Layer 4.2 with a direct pointer to `AGENTS.md` (keeping *Web Application ONLY*). Removed all `*(recommended)*` tags in `AGENTS.md` so the stack is locked. | **Fixed** |
| 2 | **High** | **Mixed Package Manager Commands** — `AGENTS.md` mixed `pnpm`, `npm run dev`, and `npx prisma studio`. | `AGENTS.md` (Layer 2) | Standardized all CLI commands to `pnpm` (`pnpm dev`, `pnpm exec prisma studio`, `pnpm exec tsc --noEmit`). | **Fixed** |
| 3 | **High** | **Mismatched Context File Pointers** — PRD omitted `AGENTS.md`; `AGENTS.md` still pointed to `v0.2`. | `ojapilot_prd_v0.3.md` (Layer 4.3), `AGENTS.md` (Layer 1) | Added `./AGENTS.md` to PRD Layer 4.3 and updated all `AGENTS.md` pointers to `./ojapilot_prd_v0.3.md`. | **Fixed** |
| 4 | **Medium** | **Duplicated Scope Exclusions & Security Rules** — `AGENTS.md` copied excluded channels/video rules and encryption requirements from the PRD. | `AGENTS.md` (Layers 3 & 4) | Deleted copied exclusion lists and encryption text from `AGENTS.md`; replaced with pointers to PRD Sections 3.1 and 4.1. | **Fixed** |
| 5 | **Low** | **Incomplete Definition of Done Check** — DoD loop did not explicitly verify AI rules or edge cases. | `AGENTS.md` (Layer 5) | Updated Step 1 of the DoD loop to explicitly verify PRD Sections 3.1 (Scope), 3.4 (AI Behaviour Rules), and 5.4 (Edge Cases). | **Fixed** |

---

## Part 2: Agent Skills (`SKILL.md`) & `Skill Triggers` Fixes

| # | Severity | Issue | File(s) Updated | Fix Applied | Status |
| :---: | :---: | :--- | :--- | :--- | :---: |
| 1 | **Critical** | **Prompt Injection Exposure** — Untrusted customer comments, DMs, and emails were not isolated from system/Brand Kit instructions. | `.agent/skills/ai-brand-grounding-queue/SKILL.md` | Required strict separation of system instructions vs. delimited untrusted customer text, treating external input strictly as data. | **Fixed** |
| 2 | **Critical** | **Missing OAuth CSRF & Ownership Check** — OAuth callbacks lacked signed `state` verification tied to the active workspace. | `.agent/skills/channel-auth-integrations/SKILL.md` | Added mandatory signed, single-use `state` token validation bound to the authenticated workspace on every OAuth callback. | **Fixed** |
| 3 | **Critical** | **Grace-Period Expiry Race Condition** — Scheduled 72-hour expiry job could pause an account even if the user paid on Day 2. | `.agent/skills/paystack-trial-billing/SKILL.md` | Required the Inngest grace-expiry job to re-read live Prisma status before pausing and exit cleanly if status is already `ACTIVE`. | **Fixed** |
| 4 | **High** | **Missing Constant-Time Webhook Check & Checkout Flow** — Lacked timing-safe HMAC verification, workspace lookup, and NGN/USD checkout init. | `.agent/skills/paystack-trial-billing/SKILL.md` | Required `crypto.timingSafeEqual` on raw-body HMAC checks, Prisma workspace validation, and NGN/USD Paystack checkout initialization. | **Fixed** |
| 5 | **High** | **Missing Inbound Message Ingestion & Forced Single Interface** — Adapters omitted inbound comments/DMs/emails and forced mismatched channels into one interface. | `.agent/skills/channel-auth-integrations/SKILL.md` | Split into modular capability interfaces (`SocialPublisher`, `InboundMessageListener`, `MessageResponder`, `ConnectionHealth`) implemented only where supported. | **Fixed** |
| 6 | **High** | **Unrealistic SMTP Bounce Tracking** — Assumed instant bounce webhooks for plain SMTP. | `.agent/skills/outbound-email-deliverability/SKILL.md` | Specified tracking immediate SMTP `5xx` rejections plus asynchronous inbox bounce-back messages to calculate campaign bounce rate. | **Fixed** |
| 7 | **Medium** | **Overlapping `src/app/` Trigger Path** — `lean-responsive-ui` triggered on `src/app/`, firing falsely on backend `src/app/api/` routes. | `.agent/skills/lean-responsive-ui/SKILL.md`, `AGENTS.md` (`Skill Triggers`) | Restricted UI triggers to `src/components/` and non-API `src/app/` routes (explicitly excluding `src/app/api/`). | **Fixed** |
| 8 | **Medium** | **Duplicated PRD & `AGENTS.md` Rules** — Skills repeated secret-logging rules and video/drip exclusions. | `channel-auth-integrations`, `ai-brand-grounding-queue`, `outbound-email-deliverability` | Removed duplicated text and pointed directly to `./ojapilot_prd_v0.3.md` Section 3.1 and `AGENTS.md` Layer 3. | **Fixed** |
| 9 | **Low** | **Developer Jargon Leaking to Users** — Internal codes (`DISCONNECTED`, `GRACE_PERIOD`, `PAST_DUE`) were not mapped to plain English. | `.agent/skills/lean-responsive-ui/SKILL.md`, `.agent/skills/outbound-email-deliverability/SKILL.md` | Required mapping all internal statuses and pause alerts to plain-English explanations with one direct action button. | **Fixed** |

---

## Summary
* **Total Issues Resolved:** 14 (4 Critical, 5 High, 3 Medium, 2 Low)
* **Final Constraints Verified:** `AGENTS.md` under 150 lines (133 lines with `Skill Triggers`); all five `SKILL.md` files strictly under 100 lines (42–45 lines each); zero conflicts or duplications across the PRD, `AGENTS.md`, and skills.