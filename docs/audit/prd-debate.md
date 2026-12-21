# Ojapilot PRD (Version 0.1) — Structured Standup Audit & Debate

## Audit Panel
* **Tunde — AI & Brand-Safety Lead:** Owns prompt grounding, content sourcing quality, and the approval queue. Catches off-brand captions, awkward AI visuals, and robotic DM replies.
* **Chidinma — Integrations & Billing Engineer:** Owns Meta/Instagram and LinkedIn OAuth token refreshes, email/SMTP deliverability, and Paystack recurring billing (including the 72-hour grace period).
* **David — SME Growth & UX Advocate:** Speaks for the exhausted founder who used to juggle Canva, ChatGPT, and Meta Business Suite at midnight. Pushes for fast mobile-responsive approval flows on spotty data and clear 7-day trial value.
* **Seyi — Product Manager (Scope Enforcer):** Holds the line across four heavy Day-1 channels (Instagram, LinkedIn, inbound email, outbound pitches), settles autonomy vs. safety trade-offs, and cuts scope creep.

---

## Round 1: Individual Critiques

**Tunde (AI & Brand-Safety Lead):**
We have a contradiction right at the heart of the AI promises. Layer 1 says:
> *"Reduce median Instagram comment/DM response time to under 2 minutes for FAQ-covered questions."*

Yet Layer 2 describes Tomiwa's experience like this:
> *"While Tomiwa is in Lagos traffic, Ojapilot drafts the exact ₦12,500 price and delivery fee from her FAQ. She taps Approve on her phone in 5 seconds"*

And Layer 3 says:
> *"For comments, DMs, and inbound emails, the AI assigns an internal confidence level (High, Medium, Low). Low-confidence, angry, or sensitive messages... must always escalate to a human."*

It never actually says what happens to **High** and **Medium** confidence messages! If every single reply waits for a human to tap Approve, you will never hit under 2 minutes when a founder is asleep or in traffic. Worse, if High-confidence replies auto-send without the founder explicitly turning that on, one hallucinated price will destroy trust.

**Chidinma (Integrations & Billing Engineer):**
Two big engineering traps jumped out at me. First, in Layer 3:
> *"User can upload/enter prospects, approve a batch of personalized pitches in the Approval Queue, and system sends them with opt-out handling."*

There is no daily sending limit per inbox! If a founder uploads 300 prospects and hits approve on Day 1, Gmail or Outlook will flag their business email as spam and lock their account. Second, Layer 3 says:
> *"Securely connect Instagram (Meta), LinkedIn, and Email (OAuth/SMTP) with encrypted token storage and auto-refresh."*

Standard SMTP passwords do **not** auto-refresh like OAuth tokens. If a user changes their email password or doesn't set up an App Password, it breaks silently unless we handle SMTP health checks separately from OAuth.

**David (SME Growth & UX Advocate):**
Look at Layer 3's Onboarding Checklist:
> *"Complete the 3-step launch setup (Brand Kit/FAQ, Connect Channels, Review First Batch)."*

Asking a tired Lagos skincare founder on spotty mobile data to hand over her Instagram, LinkedIn, and Email logins *before* she has even seen one AI-generated post is a conversion killer. Layer 2 even admits she feels *"slightly anxious when asked to connect her Instagram account."* Why force OAuth before proving the AI actually writes well? Also, 11 separate screens is too heavy for someone approving posts one-handed on a mid-range Android phone.

**Seyi (Product Manager — Scope Enforcer):**
Look at Layer 3 and Layer 5 together:
> *"All 4 Day-1 channels: Instagram (posts, comments, DMs), LinkedIn (posts, comments), Inbound Customer Email, and Outbound Email Pitches."*
> *"Milestone 4 (Weeks 9–10): Closed beta... and v0.1 public launch."*

Shipping all four channels, three content sources, an approval queue, and Paystack billing in 10 weeks is a fantasy unless we lock down exact format limits. Right now, the PRD doesn't say whether Instagram includes Reels and Carousels, or whether Outbound Email includes multi-step follow-up sequences. If engineers guess, this slips by 4 months.

---

## Round 2: Cross-Examination & Concrete Fixes

**David challenges Tunde:**
"Tunde, you want strict human approval on everything so nothing goes off-brand, but if Tomiwa has to manually approve every *'How much?'* comment, she still loses sales while sleeping. That kills the whole value of paying ₦35,000/month."

**Tunde fires back:**
"And if we auto-reply blindly on Day 1 and the AI quotes the wrong delivery fee to Abuja, she cancels on Day 2. **Here is the fix:** We define a clear 3-tier Confidence Rule in Layer 3. **Posts and Outbound Pitches ALWAYS require human approval.** For **Comments, DMs, and Inbound Emails**, the user starts in *Approve-First Mode*, and can toggle on *Auto-Reply for High-Confidence FAQ Matches* once they trust it. Medium and Low confidence ALWAYS escalate. And we update Goal G2 in Layer 1 so it measures `< 30 seconds` to draft and `< 2 minutes` to send when Auto-Reply is turned on."

**Chidinma challenges David:**
"David, letting users skip connecting channels during onboarding sounds nice, but if they never connect Instagram or Email, they never activate and we miss Goal G1."

**David pushes back:**
"They'll connect *faster* if they see the magic first! **Here is the fix:** Reorder the Onboarding Checklist in Layer 2 and Layer 3 to **Value-First Onboarding**: Step 1 = Add Brand Kit & FAQ, Step 2 = Generate & Preview your first 3 sample posts (no OAuth needed), Step 3 = Connect at least 1 channel to publish. That kills the fear before the OAuth popup ever appears."

**Seyi challenges Chidinma:**
"Chidinma, you're right about outbound email spam, and I need to protect our 10-week launch window. If we cut multi-step email sequences and cap daily sends, can you actually ship all 4 channels on Day 1?"

**Chidinma answers:**
"Yes—if we put hard rails in Layer 3 and Layer 4. **Here is the fix:**
1. **Outbound Email:** Plain-text, single-touch pitches only (no multi-step follow-up drips in v0.2), capped at **20 emails/day per inbox**, spaced out automatically, and auto-paused if bounce rate exceeds 5%.
2. **Social Formats:** Single-image + caption posts only for Instagram and LinkedIn on Day 1 (no Reels, no multi-slide Carousels).
3. **OAuth vs. SMTP:** Separate them clearly—OAuth tokens auto-refresh; SMTP connections run a daily health check and alert the user immediately if credentials fail."

---

## Audit Summary

### 1. Framework Scorecard

| PRD Layer | Rating | Plain-English Reason |
| :--- | :---: | :--- |
| **Layer 1: What Is This App?** | **Weak** | Strong problem framing, but Goal G2 (`< 2 min` replies) directly contradicts the human-approval workflow described in Layer 2. |
| **Layer 2: Who Is It For?** | **Strong** | Clear personas with devices, data budgets, and frustrations, plus a well-separated User Journey and User Flow. Only needs onboarding reordered to reduce OAuth anxiety. |
| **Layer 3: What Are We Building?** | **Weak** | Missing exact rules for High/Medium/Low AI confidence, missing Day-1 format boundaries (single-image vs. Reels/Carousels, single-touch vs. drip emails), and blurs OAuth with SMTP. |
| **Layer 4: How Should It Work?** | **Weak** | Good security and cost-cap intent, but missing daily email sending caps to prevent user accounts from getting banned for spam. |
| **Layer 5: When and What If?** | **Strong** | Solid risks, open questions, labeled assumptions, and realistic edge cases. Needs one extra edge case for high email bounce/spam pauses. |

### 2. Reliability Check Audit

| Reliability Rule | Status | Notes |
| :--- | :---: | :--- |
| Follows the five-layer framework in exact order | **PASS** | Layers 1 through 5 appear in strict sequence. |
| Zero code (no snippets, payloads, or pseudocode) | **PASS** | No code anywhere in the document. |
| Zero database design (no schemas, tables, or data models) | **PASS** | No tables, fields, or ERDs included. |
| Every unstated detail labeled `[Assumption]` and listed in Layer 5 | **PASS** | All assumed numbers, caps, and persona details are labeled inline and consolidated. |
| Zero external website links | **PASS** | Only internal project file references are used. |
| All required layer elements present | **PASS** | Includes numbered goals, 3 personas, labeled Journey vs. Flow, prioritized features with Done When, screen list, AI rules, quality rules, and 4 edge cases. |

### 3. Top Fixes (Ranked Most Critical First)

1. **Define the 3-Tier AI Confidence & Auto-Reply Rule (Layers 1 & 3):** Resolve the contradiction between `< 2 min` replies and the Approval Queue by specifying that posts/pitches always require approval, while High-confidence FAQ replies can optionally auto-send (with Medium/Low always escalating).
2. **Add Strict Day-1 Format Boundaries for All 4 Channels (Layer 3):** Lock Day 1 to single-image + caption posts for Instagram/LinkedIn and plain-text, single-touch outbound email pitches (no Reels, Carousels, or multi-step drip sequences) so all 4 channels are actually buildable.
3. **Add Outbound Email Spam & Deliverability Guardrails (Layers 3, 4 & 5):** Enforce a 20-email/day sending cap, paced delivery, and an automatic campaign pause if bounce rate exceeds 5%, plus add this as Edge Case #5.
4. **Switch to Value-First Onboarding (Layers 2 & 3):** Let users generate and preview sample posts from their Brand Kit/FAQ *before* asking them to connect Instagram, LinkedIn, or Email OAuth. *(Note: Overridden by Founder in v0.2 to keep Full-Automation Onboarding.)*
5. **Separate OAuth Auto-Refresh from SMTP Health Checks (Layers 3 & 4):** Clarify that Meta/LinkedIn/Email OAuth tokens auto-refresh, while SMTP connections use periodic credential health checks with instant user alerts on failure.

### 4. Final Verdict

**Not ready to build.** While Version 0.1 has a clean structure and strong market clarity, its contradictory AI approval rules, unbounded Day-1 channel formats, and missing email spam guardrails would cause engineering rework and customer churn if handed to a build team as-is.