---
name: paystack-trial-billing
description: Use when manually invoked (/paystack-trial-billing) to implement or modify Paystack NGN/USD checkout, subscriptions, webhook verification, trial feature gates, or failed-renewal grace periods in src/integrations/paystack/, src/services/billing/, or src/app/api/webhooks/paystack/.
---
Load when: Explicitly invoked by hand (`/paystack-trial-billing`) after user permission per `AGENTS.md` Layer 4.
Skip when: Any task where the user has not explicitly authorized billing, subscription, or trial-gating changes.

## Purpose
Implement tamper-proof Paystack NGN/USD billing, server-side trial gating, and safe failed-renewal grace periods per `./ojapilot_prd_v0.3.md` (Sections 3.2, 4.1, and 5.4).

## Step-by-Step Instructions
1. Confirm explicit user permission per `AGENTS.md` Layer 4, then read `./ojapilot_prd_v0.3.md` (Sections 3.2, 4.1, and 5.4) for exact trial caps, NGN/USD plans, and grace-period rules.
2. Implement Paystack checkout initialization in `src/integrations/paystack/` mapping workspace currency (`NGN` or `USD`) to the corresponding PRD plan code and metadata (`workspaceId`).
3. Verify Paystack webhook HMAC-SHA512 signatures on the raw request body using `crypto.timingSafeEqual`; reject invalid signatures with `401` before parsing or mutating state.
4. Make webhook handlers idempotent via the Paystack event/reference ID and verify the target `workspaceId` exists in Prisma before updating subscription status.
5. Implement a server-side `assertEntitlement(workspaceId, action)` guard in `src/services/billing/` enforcing trial caps, active-paid access, grace-period access, and post-grace pauses.
6. On failed local renewal, set status to `GRACE_PERIOD`, trigger dunning alerts, and schedule an Inngest grace-expiry job that re-checks live Prisma status before pausing (no-op if the user already paid and returned to `ACTIVE`).
7. Add Vitest unit tests covering checkout initialization, invalid/duplicate webhooks, trial cap blocks, mid-grace payment recovery, and post-grace pauses.

## Done Checklist
- [ ] NGN/USD checkout binds `workspaceId` metadata and matches PRD pricing tiers.
- [ ] Webhook verification uses `crypto.timingSafeEqual` on the raw body and ignores duplicate events.
- [ ] All trial-limited actions enforce `assertEntitlement` server-side.
- [ ] Grace-expiry job re-checks live status so recovered workspaces are never paused.

## Example
**Task:** Handle `invoice.payment_failed` followed by a successful payment 24 hours later.
**Action:** Verify HMAC with `timingSafeEqual` → set `GRACE_PERIOD` and schedule expiry job → next-day payment webhook sets `ACTIVE` → expiry job wakes at 72h, sees `ACTIVE`, and exits without pausing.