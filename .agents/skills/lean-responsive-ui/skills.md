---
name: lean-responsive-ui
description: Use when building or editing UI pages, layouts, forms, Approval Queue cards, or status banners in src/components/ or non-API routes under src/app/ (excluding src/app/api/) for desktop-first, mobile-responsive, low-bandwidth screens.
---
Load when: Creating or modifying Next.js UI pages, layouts, components, responsive forms, image previews, or status banners.
Skip when: Editing any file under `src/app/api/`, backend adapters, AI services, Inngest jobs, or Paystack webhooks.

## Purpose
Deliver fast, desktop-first, mobile-responsive screens usable on mid-range phones over spotty mobile data with clear, non-technical language per `./ojapilot_prd_v0.3.md` (Layers 2, 3.3, and 4.1).

## Step-by-Step Instructions
1. Read `./ojapilot_prd_v0.3.md` (Sections 2.2, 3.3, and 4.1) to confirm screen goals, mobile-approval ergonomics, and speed targets.
2. Build desktop-first layouts that collapse cleanly to single-column mobile views with primary actions (`Approve`, `Edit`, `Reject`, `Reconnect`) sized at `>= 44px` tap targets.
3. Optimize for low bandwidth: lazy-load thumbnails, serve compressed static previews, and paginate queues instead of loading unbounded lists.
4. Implement all four UI states on every data-driven screen: `Loading` (skeleton), `Empty` (clear next-step button), `Error` (plain-English retry), and `Success`.
5. Map internal statuses (`DISCONNECTED`, `GRACE_PERIOD`, `PAST_DUE`) and technical errors into plain, human-friendly banners with one direct fix button—never expose raw enum codes or developer jargon to users.
6. Verify keyboard navigation, visible focus rings, and readable contrast on every new interactive element.

## Done Checklist
- [ ] Layout works on desktop and collapses to single-column mobile with `>= 44px` primary buttons.
- [ ] Thumbnails are compressed and lazy-loaded; all queues are paginated.
- [ ] Loading, Empty, Error, and Success states are present with zero blank screens.
- [ ] All banners and errors use plain everyday English (zero raw status codes) and link directly to the fix screen.

## Example
**Task:** Render a failed-renewal banner at the layout level.
**Action:** When workspace status is `GRACE_PERIOD`, display *"Your card renewal failed — update your card within 72 hours so your posts keep running"* with a `>= 44px` **Update Card** button linking to Billing.