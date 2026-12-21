---
name: channel-auth-integrations
description: Use when building or debugging Instagram (Meta), LinkedIn, or Email OAuth/SMTP connections, inbound message listeners, token refresh jobs, SMTP health checks, or publishing adapters in src/integrations/channels/, src/app/api/oauth/, or src/inngest/channels/.
---
Load when: Creating or editing OAuth callbacks, SMTP credential validators, inbound channel listeners, token refresh jobs, or channel publishing adapters.
Skip when: Writing AI prompts, outbound email pacing/bounce logic, Paystack billing, or UI components.

## Purpose
Keep Ojapilot's third-party channel connections secure, isolated, and resilient to token or credential failures per `./ojapilot_prd_v0.3.md` (Sections 3.1, 3.2, 4.1, and 5.4).

## Step-by-Step Instructions
1. Read `./ojapilot_prd_v0.3.md` (Sections 3.1, 3.2, and 5.4) for allowed channels, Day-1 post format limits, and token-expiry edge cases.
2. Implement one isolated adapter per channel under `src/integrations/channels/` using modular capability interfaces (`SocialPublisher`, `InboundMessageListener`, `MessageResponder`, `ConnectionHealth`)—implement only the capabilities each channel supports.
3. Validate OAuth callbacks with a signed, single-use `state` token bound to the authenticated workspace before storing credentials.
4. Separate OAuth and SMTP lifecycles using `src/lib/` encryption helpers (per `AGENTS.md` Layer 3):
   - OAuth adapters register a pre-expiry Inngest refresh job.
   - SMTP adapters register a scheduled Inngest handshake health check.
5. Validate payload and media formats at the adapter entry point and reject anything outside PRD Section 3.1/3.2 before calling external APIs.
6. On refresh failure, revoked scope, or failed SMTP handshake, set only that channel to `DISCONNECTED`, pause its jobs, and emit a reconnect alert event.
7. Add Vitest unit tests with mocked providers covering CSRF `state` mismatch, inbound ingestion, expired token refresh, rate limits, and revoked access.

## Done Checklist
- [ ] Each channel implements only its supported capability interfaces with zero cross-channel side effects.
- [ ] Every OAuth callback verifies a signed `state` token tied to the active workspace.
- [ ] OAuth auto-refresh and SMTP health-check jobs run separately and pass mocked tests.
- [ ] Unsupported formats are rejected before external API calls; failures pause only the affected channel.

## Example
**Task:** Handle Meta token expiry in the Instagram adapter.
**Action:** Catch `401` → attempt one token refresh → if refresh fails, mark Instagram `DISCONNECTED`, pause pending Instagram publish/reply jobs, and emit a reconnect alert without affecting LinkedIn or Email.