---
name: outbound-email-deliverability
description: Use when building outbound email pitch queues, daily inbox caps, paced sending jobs, opt-out handling, or bounce-rate auto-pause logic in src/services/outbound/, src/inngest/outbound/, or src/app/api/outbound/.
---
Load when: Implementing outbound pitch scheduling, rate-limiting, suppression/opt-out lists, or bounce monitoring.
Skip when: Setting up SMTP/OAuth logins, writing AI pitch copy prompts, modifying billing, or building UI components.

## Purpose
Protect customer email domains from spam flags and suspensions by enforcing the outbound deliverability rails in `./ojapilot_prd_v0.3.md` (Sections 3.1, 3.2, 4.1, and 5.4).

## Step-by-Step Instructions
1. Read `./ojapilot_prd_v0.3.md` (Sections 3.1, 4.1, and 5.4) for exact pitch format rules, daily inbox caps, and bounce-rate pause thresholds.
2. Sanitize every outbound pitch to conform strictly to PRD Section 3.1/3.2 formatting before enqueueing.
3. Check the workspace suppression list (opted-out and hard-bounced addresses) immediately before dispatch and skip matches.
4. Enforce a per-inbox rolling 24-hour counter against the PRD daily cap and pace sends with randomized delays via Inngest jobs.
5. Append a plain-text opt-out instruction to every pitch and record opt-out replies permanently in the suppression list.
6. Track bounces from two real sources—immediate SMTP `5xx` rejections and asynchronous inbox bounce-back messages—and auto-pause the campaign if the bounce rate exceeds the PRD threshold.
7. Emit a pause alert containing a plain-English reason and next step (e.g., *"Pitches paused because too many email addresses bounced—clean your list before resuming"*).
8. Add Vitest unit tests covering daily cap deferral, suppression skips, SMTP `5xx` + inbox bounce counting, and automatic pause.

## Done Checklist
- [ ] Outbound pitches conform to PRD Section 3.1/3.2 formatting and opt-out rules.
- [ ] Dispatch defers excess sends once the per-inbox rolling 24-hour cap is reached.
- [ ] Suppressed addresses are never emailed again.
- [ ] Exceeding the PRD bounce threshold pauses the campaign and emits a plain-English alert.

## Example
**Task:** Dispatch 50 approved pitches from one inbox.
**Action:** Inngest paces up to the PRD daily cap across Day 1, defers the rest to the next 24-hour window, skips suppressed contacts, and pauses with a plain-English alert if SMTP `5xx` or bounce-back replies cross the PRD limit.