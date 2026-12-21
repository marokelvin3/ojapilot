# Ojapilot — PRD Questions & Answers Log

This document records the product decisions and technical answers locked in for **Ojapilot** (`ojapilot_prd_v0.3.md` and `AGENTS.md`).

---

## 1. Confirmed Product & PRD Decisions

### Q1: What is the official product name?
**Answer:** **Ojapilot** (rebranded from *EKipilot*).

### Q2: What is the launch platform? Will there be a native mobile app?
**Answer:** **Web Application ONLY** (desktop-first, mobile-responsive). Native iOS and Android mobile apps are explicitly excluded.

### Q3: Which channels are included on Day 1, and which are excluded?
**Answer:**
* **Included (4 Day-1 Channels):** Instagram (posts, comments, DMs), LinkedIn (posts, comments), Inbound Customer Email, and Outbound Email Pitches.
* **Excluded:** WhatsApp Business, TikTok, X/Twitter, Facebook Pages, and YouTube.

### Q4: Will Ojapilot generate videos?
**Answer:** **No.** Video generation is explicitly excluded—the content sourcing engine handles static visuals/graphics, user-uploaded product photos, and repurposed web links only.

### Q5: How should onboarding work for new users?
**Answer:** **Full-Automation Onboarding** — users set up their Brand Kit and FAQ, then connect their channels upfront during onboarding so they can immediately test live content sourcing, scheduling, posting, and comment/DM replies.

### Q6: How should AI autonomy and safety be handled?
**Answer:** Strictly **human-in-the-loop** via an **Approval Queue** and human escalation. The AI must stay grounded in each business's Brand Kit and FAQ and never invent prices, delivery timelines, or policies.

### Q7: How should third-party channel credentials (OAuth & SMTP) be managed?
**Answer:** All OAuth tokens (Meta, LinkedIn, Email) and SMTP credentials must be **encrypted at rest** and never shown in plain text after entry. OAuth tokens must auto-refresh in the background, and SMTP connections must run a daily health check with immediate user alerts on failure.

### Q8: What is the pricing, trial, and billing model?
**Answer:**
* **Provider:** Paystack recurring billing.
* **Pricing:** ₦35,000/month (Nigeria) and $25/month (International).
* **Free Trial:** 7-day free trial with limited privileges.
* **Failed Renewals:** 72-hour grace period for failed local renewals before automations pause.

---

## 2. Technical Setup Questions & Answers (Locked in `AGENTS.md`)

### Q1: Runtime & Framework
* **Question:** Node.js version, web framework + version, TypeScript version, and styling?
* **Answer:** Node.js `v26.13.0` (paired with Next.js App Router, TypeScript, and Tailwind CSS).

### Q2: Database, ORM & Auth
* **Question:** Database provider, ORM + version, and auth library/approach?
* **Answer:** Prisma ORM with the database running locally on your computer.

### Q3: AI & Background Jobs
* **Question:** AI SDK/model provider(s) and scheduler/queue tool?
* **Answer:** Use the best recommended *(locked in as Vercel AI SDK for text/static images and Inngest for scheduled publishing, OAuth refresh, email pacing, and 72-hour grace jobs)*.

### Q4: Hosting
* **Question:** Target deployment platform?
* **Answer:** Will be deployed to Vercel, but remains local on your computer for now.

### Q5: Package Manager & CLI Commands
* **Question:** Which package manager and exact CLI commands?
* **Answer:** `pnpm` (with `npx prisma studio` / `pnpm exec prisma studio` and `npm run dev` / `pnpm dev`).

### Q6: Folder Structure & Context File Paths
* **Question:** Single web app or monorepo, and where do context files live?
* **Answer:** Single web app; context files live in the **root folder**.

### Q7: Testing & Code Quality Tools
* **Question:** Which linter/formatter and strictness limits?
* **Answer:** ESLint and TypeScript `strict: true` (paired with Vitest for testing).

---

## 3. Open PRD Questions Still Pending (PRD Section 5.2)

1. **Cardless vs. Card-Upfront Trial:** Should the 7-day free trial require Paystack card authorization upfront, or remain completely cardless?
2. **Exact Paid Usage Caps:** Do the assumed paid limits (60 posts, 50 AI visuals, 1,000 replies, 300 outbound emails) fit target profit margins at ₦35,000 / $25 per month?
3. **LinkedIn Account Type:** Should Day 1 support both Personal Profiles and Company Pages, or Company Pages only?
4. **Outbound Email Infrastructure:** Will outbound pitches send strictly through the user's connected email/SMTP, or also through a managed Ojapilot sending domain?