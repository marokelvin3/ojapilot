# My Study Notes

## 1. Quote one line from your PRD that, if deleted, would force the agent to guess. What would it guess?

> "7-day trial signups to complete Brand Kit/FAQ"

If this is removed from the PRD, the agent will have to assume or create its own plan.

---

## 2. Quote your user journey and your user flow. Explain the difference using your own app.

**User Journey:**
> "Slightly anxious when asked to connect her Instagram account. While Tomiwa is in Lagos traffic, Ojapilot drafts the exact ₦12,500 price and delivery fee from her FAQ. She taps Approve on her phone in 5 seconds."

**User Flow (PRD Layer 2):**
> "Create account (7-day trial) → Add Brand Kit & FAQ → Connect Instagram, LinkedIn & Email → Review & tap Approve in the Approval Queue → System schedules, publishes, and handles replies." *(From Layer 2 of my PRD)*

**The Difference:**
* **User Journey (Emotions & Frustrations):** Captures how Tomiwa feels—her anxiety about linking her Instagram login, her stress in Lagos traffic, and her relief when a "How much?" DM is answered in 5 seconds.
* **User Flow:** Sign-up → Uploading of brand materials like logo → Create contents → Schedule and post; all automated flow after the onboarding.

---

## 3. Pick one must-have feature. Quote its "done when" condition. How would you check it is truly done?

**Feature:** Automated emails to customers.

**How to check:** The user would confirm by checking the business email sent folder to verify if emails were replied to by the automation.

---

## 4. Name two things you kept out of your PRD on purpose. Where does each one live instead, and why?

* **API keys** – These would be in the `.env` files.
* **Secret keys for payments** – Also to be in the `.env` file.

---

## 5. Quote your migration rule and your Git rule from `agent.md`. What could go wrong for your users without each one?

In Layer 4 of `agent.md`:
> "Ask First (Requires Explicit User Permission): Deleting files, modifying/resetting/migrating the database, installing new dependencies, or changing authentication/billing logic."

From the lessons learnt from class, database migration should be done with bare hands to avoid the agent deleting files by assumption and putting the application at risk. The DB is too sensitive to leave for agents to handle.

---

## 6. Name one conflict your conflict audit found. Which file owns that topic now, and why that file?

* **Conflict:** The Tech Stack—`ojapilot_prd_v0.2.md` (Layer 4.2) listed generic frontend, LLM, and backend tools as unsettled `[Assumption]` items, while `AGENTS.md` (Layer 2) locked in Next.js, TypeScript, Tailwind CSS, Prisma, Vercel AI SDK, and Inngest.
* **Owner Now:** `AGENTS.md` (the PRD now simply points to it).
* **Why:** Under the Golden Ownership Rule, the PRD owns *what* to build and *why*, while `AGENTS.md` owns *how* to build it.

---

## 7. Pick one skill. Explain its "load when" and "skip when" lines. What happens to your tokens if those lines are removed?

* **Load when:** "Creating or modifying Next.js UI pages, layouts, components, responsive forms, image previews, or status banners."
  * *What it does:* Tells the agent to pull in the full UI instructions only when it is actively working on screens or visual components the user sees.
* **Skip when:** "Editing any file under `src/app/api/`, backend adapters, AI services, Inngest jobs, or Paystack webhooks."
* **If the lines are removed:** Once irrelevant skill and PRD text enters the context window, it gets re-sent on every single step of the coding loop.

---

## 8. Describe the non-happy path your sensitive skill handles. Walk through what the user sees.

**Scenario:** Recurring monthly Paystack renewal fails.

**What the user sees:**
> "Your card renewal failed. Kindly update your card within 72 hours so your posts keep running."

---

## 9. Why is `agent.md` in the root folder and not in `docs`?

The `agent.md` file contains the set of rules that guides the agent in the entire project, hence the agent needs to read it first before any other file.

---

## 10. Use the tailor shop analogy. In your project, what is the customer's order, what are the shop rules, and what is one sewing recipe?

* **Customer's order:** Ojapilot
* **Shop rules:** `agents.md`
* **Sewing recipes:** `skills.md`

---

## 11. Name one decision where you chose differently from what the AI suggested. Why did you choose that?

I chose just Prisma, leaving out PostgreSQL. PostgreSQL was suggested when I asked the Antigravity agent to check if it knows about the project loaded. I chose Prisma as recommended in class, but forgot to add PostgreSQL.

---

## 12. Compare your idea note from Step 1 with your final PRD. Name two things that changed and why.

Replaced open-ended autonomy with an Approval Queue, 3-tier confidence rules, a 7-day limited trial, and strict Day-1 caps.

Giving users the chance to have a 7-day trial period is a good way to capture their attention to the features of the application. This could retain at least 80 percent of users who use the trial version.