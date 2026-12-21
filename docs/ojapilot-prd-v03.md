# Product Requirements Document (PRD): Ojapilot

## Layer One: What Is This App?

### 1.1 Product Overview
* **Product Name:** Ojapilot
* **Short Description:** An autonomous AI marketer for SMEs, D2C brands, and solo founders that sources content, generates captions, schedules and publishes social posts, replies to comments and DMs, handles inbound customer emails, and sends outbound email pitches—grounded in each business's brand kit and FAQ, with an approval queue and human escalation.
* **Version:** 0.3 *(Harmonized with `AGENTS.md`)*
* **Date:** December 21, 2026
* **Owner:** Kelvin Umuowhero

### 1.2 The Problem It Solves
Hiring a dedicated Social Media Manager costs **₦150,000–₦400,000/month** in Nigeria (or **$1,000+/month** abroad). Without one:
* Business social pages go silent, killing organic visibility.
* High-intent customers commenting *"How much?"* or sending DMs wait hours for a reply and buy from competitors.
* Founders never find time to send consistent outbound brand pitches.
* Current workarounds—juggling Canva, ChatGPT, and Meta Business Suite late at night, or hiring unreliable low-cost freelancers who miss schedules and go off-brand—cause burnout and inconsistent branding.

### 1.3 Goals with Numbers & Success Metrics
Every goal below is paired with the measurable metric that proves it (target numbers are `[Assumption]`):

| Goal (With Numbers) | Success Metric That Proves It |
| :--- | :--- |
| **G1: Fast End-to-End Activation** — Get **60%** of new 7-day trial signups to complete Brand Kit/FAQ, connect $\ge 1$ channel, and approve their first live content batch within 48 hours. `[Assumption]` | Percentage of trial workspaces that complete Brand Kit/FAQ, connect $\ge 1$ channel during onboarding, and approve $\ge 1$ queued item for live publishing within 48 hours of signup. `[Assumption]` |
| **G2: Faster Customer Replies** — Generate AI reply drafts in **under 30 seconds** for all comments/DMs, and send replies in **under 2 minutes** when *High-Confidence Auto-Reply* is enabled. `[Assumption]` | Median time from inbound comment/DM receipt to (a) draft appearing in Approval Queue, and (b) sent reply for workspaces with High-Confidence Auto-Reply enabled. `[Assumption]` |
| **G3: High AI Approval Quality** — Achieve a **75%+** approval rate on AI-drafted posts, replies, and pitches with zero or minor edits. `[Assumption]` | Ratio of Approval Queue items approved as-is or with minor edits divided by total items generated. `[Assumption]` |
| **G4: Sustainable Monetization** — Convert **18%+** of 7-day free trials into paying Paystack subscribers (₦35,000/mo or $25/mo). `[Assumption]` | Percentage of expired 7-day trial workspaces that complete a successful Paystack subscription charge. `[Assumption]` |
| **G5: Local Payment Resilience** — Recover **65%+** of failed Nigerian renewals within the 72-hour grace period. `[Assumption]` | Percentage of workspaces entering the 72-hour grace period that complete a successful renewal before automation pauses. `[Assumption]` |

---

## Layer Two: Who Is It For?

### 2.1 Target Users
* **Primary (Nigeria):** Growth-stage Nigerian SMEs and D2C brands (fashion, skincare, food, gadgets, and real estate in Lagos, Abuja, and Port Harcourt).
* **Secondary (Global):** Solo founders, consultants, and small service agencies in the UK, US, and Canada needing automated social media and email outreach.

### 2.2 User Personas

#### Persona 1: Tomiwa — Skincare D2C Founder (Lagos, Nigeria)
* **Role:** Owner of a 4-person natural skincare brand selling primarily via Instagram.
* **Device:** Mid-range Android smartphone (primary on the go) and a Windows laptop at the shop/home `[Assumption]`.
* **Data Budget:** ₦15,000–₦25,000/month across mobile data (MTN/Airtel) and a portable MiFi; sensitive to heavy, slow-loading web pages `[Assumption]`.
* **Frustrations:** Loses daily sales because she cannot reply to *"How much?"* comments while packing orders; cannot afford a ₦250k/month Social Media Manager; tired of spending Sunday nights manually designing posts in Canva.

#### Persona 2: Chinedu — Gadget & Real Estate Marketer (Abuja / Port Harcourt, Nigeria)
* **Role:** Growth-stage business owner running a phone/gadget store and consulting on property listings.
* **Device:** iPhone and a MacBook Air `[Assumption]`.
* **Data Budget:** ₦30,000–₦45,000/month on 4G/5G home router and mobile data; experiences occasional network drops `[Assumption]`.
* **Frustrations:** Hired two low-cost freelancers who missed posting schedules and quoted wrong prices to customers; wants LinkedIn and Instagram active simultaneously without micromanaging anyone.

#### Persona 3: Claire — Solo B2B Consultant (London, UK)
* **Role:** Independent brand strategy consultant serving startups in the UK, US, and Canada.
* **Device:** MacBook Pro (desktop-first during work hours) and iPhone `[Assumption]`.
* **Data Budget:** Unlimited fiber broadband and high-cap mobile plan `[Assumption]`.
* **Frustrations:** When client delivery gets busy, her LinkedIn goes silent and she sends zero outbound pitch emails; paying $1,200/month for an agency or assistant is too expensive for a solo practice.

### 2.3 User Journey (Emotions & Frustrations)
**Label: USER JOURNEY — Tomiwa's First 48 Hours on Ojapilot**
1. **Discovery & Exhaustion:** Tomiwa finishes a 12-hour workday, sees 14 unanswered *"How much?"* comments on Instagram, and feels *exhausted and guilty* about lost sales. She signs up for Ojapilot's 7-day free trial hoping for real automation.
2. **Full Setup & Mild Caution:** During onboarding, she uploads her logo, product photos, and price list/FAQ, then connects her Instagram account via Meta OAuth so she can test the full workflow. She feels *slightly cautious* handing over access, reassured only by the clear promise that nothing publishes without her approval.
3. **First Live Queue & Relief:** Ojapilot sources and generates 5 brand-aligned Instagram posts and places them in the **Approval Queue** ready for live scheduling. Seeing that *she stays in control* while the heavy lifting is done turns her caution into *relief and excitement*.
4. **Live Proof & Empowerment:** The next afternoon, a customer comments *"How much for the glow serum?"* While Tomiwa is in Lagos traffic, Ojapilot drafts the exact ₦12,500 price and delivery fee in under 30 seconds. She taps **Approve** on her phone in 5 seconds, closes the sale, and enables *Auto-Reply for High-Confidence FAQ Matches* so she never misses a night-time buyer again.

### 2.4 User Flow (Steps Only)
**Label: USER FLOW — Weekly Content Approval & Publishing**
1. User logs into Ojapilot web app.
2. User navigates to **Approval Queue**.
3. System displays AI-generated single-image posts (sourced from user media library, AI visuals, or repurposed links) with platform-specific captions for Instagram and LinkedIn.
4. User selects a post to review.
5. User chooses one action: **Approve**, **Edit & Approve**, **Regenerate**, or **Reject**.
6. If **Approve** or **Edit & Approve** is selected, system moves the post to the **Scheduled Calendar**.
7. At the scheduled time, system publishes the post via the connected Instagram or LinkedIn OAuth token.
8. System updates post status to **Published** (or **Failed** with a retry option if the platform rejects it).

---

## Layer Three: What Are We Building?

### 3.1 Scope (MVP v0.3)
* **Included in MVP (Day 1):**
  * **Web application ONLY** (desktop-first, mobile-responsive).
  * Workspace authentication, Brand Kit & FAQ setup, and **Full-Automation Onboarding** (connecting accounts upfront so users can test end-to-end sourcing, creation, scheduling, posting, and comment/DM replies immediately).
  * Content sourcing engine (AI-generated static visuals/graphics, user-uploaded media library, link/asset repurposing).
  * All 4 Day-1 channels with strict **Day-1 Format Boundaries** `[Assumption]`:
    1. **Instagram:** Single-image + caption posts only, plus comment and DM replies.
    2. **LinkedIn:** Text-only and single-image + caption posts only, plus comment replies.
    3. **Inbound Customer Email:** In-thread FAQ-grounded replies.
    4. **Outbound Email Pitches:** Plain-text, single-touch personalized pitches only (paced daily batches with opt-out handling).
  * Approval Queue with 3-tier AI confidence routing and human escalation.
  * Encrypted OAuth token storage with automated refresh (Meta, LinkedIn, Email OAuth) and encrypted SMTP credential storage with daily health checks.
  * 7-day free trial with limited privileges.
  * Paystack recurring billing (₦35,000/month Nigeria; $25/month International) with a 72-hour grace period for failed renewals.
* **Explicitly Excluded (Confirmed Product Decisions):**
  * **Native iOS/Android mobile apps** (Ojapilot stays a web application only).
  * **Video generation** (no videos will be generated from the application).
  * **Additional channels** such as WhatsApp Business, TikTok, X/Twitter, Facebook Pages, or YouTube.
* **Excluded from MVP** `[Assumption]`:
  * Instagram Reels, Stories, and multi-slide Carousels.
  * Multi-step outbound email follow-up sequences (drip campaigns) and HTML email templates.
  * Paid ad campaign management and multi-brand agency white-labeling.

### 3.2 MVP Feature List

| Feature | Plain Description | Priority | Done When |
| :--- | :--- | :---: | :--- |
| **Workspace Auth & 7-Day Trial** | Users register, verify email, and enter a 7-day trial with limited privileges. | Must Have | A new user can sign up, log in, log out, reset password, and see their 7-day trial countdown and usage limits. |
| **Full-Automation Onboarding & Brand Kit/FAQ** | Users upload logo, colors, tone, and FAQ/pricing, then connect their channels during onboarding to immediately test live scheduling, posting, and replies. | Must Have | User saves Brand Kit/FAQ, connects $\ge 1$ channel during onboarding, and receives their first brand-aligned draft batch in the Approval Queue. |
| **OAuth & SMTP Channel Linking** | Connect Instagram (Meta), LinkedIn, and Email (OAuth or SMTP) with encrypted credential storage. | Must Have | OAuth tokens auto-refresh in the background; SMTP connections run daily health checks and alert the user immediately if credentials fail. |
| **Content Sourcing Engine** | Generates single-image posts using AI visuals/graphics (no video), user-uploaded product photos, or repurposed web links/assets. | Must Have | User can generate a draft post from each of the 3 sources (AI image, uploaded photo, pasted URL) and send it to the Approval Queue. |
| **Instagram Automation** | Schedules/publishes single-image posts and drafts/sends replies to comments and DMs grounded in the FAQ. | Must Have | Approved posts publish on time; incoming comments/DMs draft in $< 30$ seconds and follow the 3-tier confidence rule. |
| **LinkedIn Automation** | Schedules/publishes text or single-image LinkedIn posts and drafts replies to post comments. | Must Have | Approved LinkedIn posts publish on time and comment replies can be reviewed and sent from the Approval Queue. |
| **Inbound Customer Email** | Monitors connected inbox and drafts FAQ-grounded replies to customer inquiries. | Must Have | Incoming customer emails generate in-thread drafts that follow the 3-tier confidence rule. |
| **Outbound Email Pitches** | Creates plain-text, single-touch personalized pitch campaigns from a user-provided prospect list and sends them in paced batches. | Must Have | User uploads/enters prospects, approves pitches in the Approval Queue, and system sends up to 20 emails/day per inbox with opt-out handling and auto-pause on $> 5\%$ bounces. |
| **Approval Queue & Escalation** | Central queue to approve, edit, regenerate, or reject AI posts, pitches, and escalated customer replies. | Must Have | User can filter by channel, batch-approve on desktop or one-tap approve on mobile, edit inline, and resolve flagged inquiries. |
| **Paystack Billing & 72-Hr Grace Period** | Recurring billing (₦35,000/mo NG; $25/mo Global) with a 72-hour grace period for failed renewals. | Must Have | User upgrades via Paystack; failed renewals trigger a 72-hour grace period banner and retry flow before automations pause. |
| **Basic Performance Summary** | Simple dashboard showing posts published, comments/DMs replied, and emails sent this week. `[Assumption]` | Should Have | Dashboard accurately displays weekly counts per channel with zero manual refresh required. |
| **Multi-User Team Invites** | Allow a business owner to invite 1 additional team member to review the Approval Queue. `[Assumption]` | Later | Owner can invite a teammate by email to approve/edit queued content without billing access. |

### 3.3 Screen List & User Actions
1. **Sign Up / Login Screen:** Create account, confirm region/currency (Nigeria NGN or Global USD `[Assumption]`), log in, or reset password.
2. **Onboarding Checklist Screen:** Step 1: Add Brand Kit/FAQ -> Step 2: Connect Channels (Instagram, LinkedIn, Email/SMTP) -> Step 3: Review & Approve First Live Batch.
3. **Dashboard (Home) Screen:** View 7-day trial or billing status, pending Approval Queue count, escalated customer alerts, and weekly activity summary.
4. **Brand Kit & FAQ Screen:** Upload logo, set brand colors/tone, and add or edit FAQ entries, prices, and delivery/refund policies.
5. **Media & Assets Library Screen:** Upload/tag product photos, paste links for repurposing, and view AI-generated static visuals.
6. **Approval Queue Screen:** Filter pending items by channel; approve (one-tap on mobile, batch on desktop), edit, regenerate, or reject posts, outbound pitches, and escalated comments/DMs/emails.
7. **Content Calendar Screen:** View scheduled and published Instagram and LinkedIn posts by week/month and reschedule if needed.
8. **Inbox & Escalations Screen:** View active Instagram comments/DMs and inbound customer email threads, toggle *Auto-Reply for High-Confidence FAQ Matches*, and reply manually to escalated conversations.
9. **Outbound Campaigns Screen:** Create a single-touch pitch campaign, upload/enter prospect contacts, review drafted pitches, and track sent/replied/bounced/opted-out status.
10. **Channels & Integrations Screen:** Connect, monitor health status (OAuth auto-refresh vs. SMTP health check), reconnect, or disconnect Instagram, LinkedIn, and Email/SMTP.
11. **Billing & Subscription Screen:** View current plan (7-Day Trial vs. Paid), upgrade via Paystack, update payment card, view invoices, or resolve a 72-hour grace period alert.

### 3.4 AI Behaviour Rules
* **Strict FAQ Grounding:** The AI must never invent product prices, delivery timelines, discounts, or refund policies. If a customer asks something not covered in the Business FAQ, the AI must pause and escalate the thread to the human Approval Queue.
* **3-Tier Confidence & Autonomy Rule** `[Assumption]`:
  * **Social Posts & Outbound Pitches:** Always route to the **Approval Queue**—never published or sent without explicit human approval.
  * **High-Confidence Replies (Comments, DMs, Inbound Email):** Direct, unambiguous match to the Business FAQ (e.g., *"How much for the glow serum?"*). Routes to the Approval Queue by default; auto-sends in $< 2$ minutes **only** if the user explicitly toggles on *Auto-Reply for High-Confidence FAQ Matches*.
  * **Medium-Confidence Replies:** Partial FAQ match or multi-part question. Always routes to the **Approval Queue** with a pre-filled draft for human review.
  * **Low-Confidence / Sensitive Replies:** Missing FAQ info, angry tone, refund disputes, or legal/medical questions. Always escalates to **Needs Human Attention** and never auto-sends.
* **Brand Voice Consistency:** Every caption, reply, and pitch must match the user's configured tone of voice and avoid any user-defined prohibited words.
* **Anti-Spam & Platform Compliance:** Outbound pitches must include clear opt-out handling, respect daily pacing limits (max 20/day per inbox `[Assumption]`), and Instagram DM replies must respect Meta's messaging windows.

---

## Layer Four: How Should It Work?

### 4.1 Quality Rules
* **Speed:** Core dashboard and Approval Queue screens should load within **3 seconds** on standard 4G Nigerian mobile connections; AI reply drafts should generate within **30 seconds** and post drafts within **15 seconds** `[Assumption]`.
* **Security:** All workspace passwords must be securely hashed; all third-party OAuth tokens (Meta, LinkedIn, Email) and SMTP credentials must be encrypted at rest and never displayed in plain text after entry. Expiring OAuth tokens must refresh automatically in the background; SMTP connections must run a daily credential health check and alert the user immediately on failure.
* **Privacy:** Customer DMs, prospect lists, Brand Kits, and FAQs must be strictly isolated per workspace and never used to train shared public AI models `[Assumption]`. Must align with Nigeria Data Protection Act (NDPA) and UK/EU GDPR principles `[Assumption]`.
* **Cost & Deliverability Limits:**
  * Enforce monthly AI usage caps per workspace to protect unit economics at ₦35,000/mo ($25/mo): **Trial** capped at 5 posts, 5 AI visuals, 25 replies, 10 test pitches; **Paid** capped at 60 posts, 50 AI visuals, 1,000 replies, 300 outbound pitches `[Assumption]`.
  * Enforce outbound email safety caps: maximum **20 outbound emails per day per connected inbox**, spaced out over working hours, with an **automatic campaign pause** if the bounce rate exceeds **5%** `[Assumption]`.
* **Accessibility:** Meet WCAG 2.1 AA contrast standards, support keyboard navigation for desktop batch approvals, and provide readable font sizes and clear status labels (not color-only) `[Assumption]`.
* **Responsiveness:** Desktop-first layout for batch review and campaign setup, adapting cleanly to mobile viewports (down to 360px width) with one-tap approval buttons for urgent DM and billing actions `[Assumption]`.

### 4.2 Launch Platform & Engineering Ownership
* **One Launch Platform (Permanent):** **Web Application ONLY** (desktop-first, mobile-responsive).
* **Technology Stack & Build Standards:** Owned exclusively by `./AGENTS.md` (pinned runtime, framework, ORM, AI SDK, background jobs, CLI commands, and coding conventions).

### 4.3 Links to Internal Project Context Files
* `./AGENTS.md` — Pinned tech stack, CLI commands, folder structure, coding standards, and agent execution workflow.
* `./idea.md` — Original product concept, target audience, problem statement, sensitive features, and launch platform.
* `./brand_guidelines.md` — Ojapilot UI design system and tone guidelines `[Assumption — to be created]`.
* `./pricing_economics.md` — AI inference cost model vs. ₦35,000 / $25 subscription margins `[Assumption — to be created]`.

*(Note: No external website links are included in this document.)*

---

## Layer Five: When and What If?

### 5.1 Risks & Blockers
* **Meta & LinkedIn API Approval Delays (Blocker):** Getting production app review approval from Meta (for Instagram DMs/comments) and LinkedIn can take weeks and delay Day-1 launch. *Mitigation:* Submit app review early with clear demo recordings.
* **Email Deliverability & Spam Flags (Risk):** Outbound pitches from uncalibrated user domains may land in spam or trigger inbox suspension. *Mitigation:* Hard cap of 20 emails/day per inbox, paced sending, mandatory opt-out handling, and automatic pause at $> 5\%$ bounce rate `[Assumption]`.
* **Nigerian Payment Failure Rates (Risk):** Local bank downtime or card limits can cause involuntary churn. *Mitigation:* 72-hour grace period with automated Paystack retries and clear dunning alerts.
* **AI Hallucination on Prices/Policies (Risk):** Quoting a wrong price in a public comment damages brand trust. *Mitigation:* Strict FAQ grounding rule, Approve-First default, and mandatory human escalation for Medium/Low confidence inquiries.

### 5.2 Open Questions Not Yet Decided
1. **Cardless vs. Card-Upfront Trial:** Should the 7-day free trial require a Paystack card authorization upfront, or remain completely cardless?
2. **Exact Paid Usage Caps:** Do the assumed paid limits (60 posts, 50 AI visuals, 1,000 replies, 300 outbound emails) fit target profit margins at ₦35,000 / $25 per month?
3. **LinkedIn Account Type:** Should Day 1 support both Personal Profiles and Company Pages, or Company Pages only?
4. **Outbound Email Infrastructure:** Will outbound pitches send strictly through the user's connected email/SMTP, or also through a managed Ojapilot sending domain?

### 5.3 Consolidated Assumptions Register
Every detail not explicitly provided in `idea.md` or founder decisions is listed below:
1. **Goal Numbers & KPIs (Layer 1):** 60% activation, $< 30$ sec draft time, $< 2$ min auto-reply time, 75% approval rate, 18% trial-to-paid conversion, 65% grace-period recovery.
2. **Persona Details (Layer 2):** Specific devices, monthly data budgets (₦15k–₦45k in Nigeria; unlimited in UK), and specific persona names/scenarios.
3. **Remaining MVP Exclusions & Format Boundaries (Layer 3):** Single-image posts only for IG/LinkedIn; plain-text single-touch outbound pitches only; exclusion of Reels, Stories, Carousels, multi-step email drips, HTML templates, paid ad management, and agency white-labeling.
4. **Feature Priorities & Extras (Layer 3):** Basic Performance Summary (`Should Have`) and Multi-User Team Invites (`Later`).
5. **3-Tier Confidence & Autonomy Rules (Layer 3):** Posts/pitches always require approval; High-confidence FAQ replies default to Approval Queue with optional Auto-Reply toggle; Medium/Low always escalate.
6. **Quality Rules, Usage Caps & Email Safety Limits (Layer 4):** 3-second load time, 15-second post draft / 30-second reply draft, WCAG 2.1 AA, 360px mobile support, NDPA/GDPR alignment, no public AI training, trial/paid numerical caps, 20 emails/day cap, and $> 5\%$ bounce auto-pause.
7. **Future Internal Context Files (Layer 4):** Placeholder internal files (`brand_guidelines.md`, `pricing_economics.md`).
8. **Region/Currency Selection & Dunning Cadence (Layers 3–5):** User-confirmed currency at signup; automated Paystack retries and read-only paused state after 72-hour grace period.

### 5.4 Edge Cases
1. **OAuth Token Revoked or SMTP Password Changed Mid-Schedule:** A user changes their Instagram or email password 10 minutes before a scheduled post or pitch batch. *Expected Behaviour:* Background OAuth refresh or SMTP health check fails gracefully, queued sends pause (never silently dropped), the channel status turns red (*Action Needed*), and Ojapilot sends an immediate in-app and email alert with a 1-click **Reconnect** button.
2. **Failed Local Renewal During Active Campaign (72-Hour Grace Period):** A Lagos user's ₦35,000 Paystack renewal fails due to a temporary bank network outage while an outbound pitch campaign and scheduled posts are running. *Expected Behaviour:* Workspace enters the 72-hour grace period; scheduled posts and DM replies continue uninterrupted while a persistent banner and email prompt the user to retry payment. If still unpaid at Hour 72, automations pause safely without deleting any drafts or data.
3. **Ambiguous or Out-of-FAQ Customer Inquiry:** A customer DMs *"Can I pay half now and half when the dispatch rider gets to Lekki, and do you have this in XL?"* when partial payment is not in the FAQ. *Expected Behaviour:* Ojapilot detects missing policy info, does **not** guess or promise partial payment, assigns *Low Confidence*, and routes the DM to the **Approval Queue (Needs Human Attention)** with a draft answering only the verified sizing info.
4. **Trial Limit Reached Before Day 7:** A user on Day 3 of their 7-day trial hits the cap of 5 published posts or 25 AI replies `[Assumption]`. *Expected Behaviour:* User can still browse their dashboard, Brand Kit, and existing drafts, while any attempt to generate or publish beyond the cap displays a clear upgrade prompt to unlock the full paid plan via Paystack.
5. **High Outbound Email Bounce Rate:** A user uploads an outdated prospect list and 3 out of the first 20 outbound pitches bounce ($15\%$ bounce rate, exceeding the $5\%$ threshold `[Assumption]`). *Expected Behaviour:* Ojapilot immediately pauses the remaining campaign sends to protect the user's email domain reputation, flags the campaign as **Paused — High Bounce Rate**, and prompts the user to clean their prospect list before resuming.

### 5.5 Optional Milestones `[Assumption]`
* **Milestone 1 (Weeks 1–2):** Workspace Auth, Full-Automation Onboarding, Brand Kit/FAQ setup, and Paystack 7-day trial + 72-hour grace period billing flow.
* **Milestone 2 (Weeks 3–5):** Meta (Instagram), LinkedIn, and Email OAuth/SMTP integrations with encrypted storage, OAuth auto-refresh, and SMTP health checks.
* **Milestone 3 (Weeks 6–8):** Content Sourcing Engine (AI static visuals, media library, link repurposing), Approval Queue, 3-tier AI confidence engine, and paced outbound email sender.
* **Milestone 4 (Weeks 9–10):** Closed beta with 15–20 Nigerian SMEs and 5 global solo founders, Meta/LinkedIn app review completion, and v0.3 public launch.

---

## Reliability Check

| Requirement / Constraint | Status | Verification |
| :--- | :---: | :--- |
| **Five-Layer Framework in Exact Order** | **PASS** | Layers 1–5 appear in exact order and answer every required prompt item. |
| **No Code & No Database Design** | **PASS** | Zero code snippets, pseudocode, API payloads, schemas, or tables. |
| **Zero External Website Links** | **PASS** | Only local project file references (`./AGENTS.md`, `./idea.md`, etc.) are included. |
| **All Unstated Details Labeled `[Assumption]`** | **PASS** | Every unstated metric, cap, persona detail, and format boundary is labeled inline and listed in Section 5.3. |
| **Harmonized With `AGENTS.md`** | **PASS** | Generic tech stack removed from Layer 4.2 and delegated to `./AGENTS.md`; zero conflicting ownership. |