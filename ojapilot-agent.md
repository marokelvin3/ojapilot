# AGENTS.md — Ojapilot Coding Agent Manual

## Layer 1: Orientation

### Project Summary
Ojapilot is an autonomous AI marketing web application. Read `./ojapilot_prd_v0.3.md` for all product goals, users, MVP scope, screens, AI behaviour rules, and Paystack billing requirements; never duplicate or override PRD rules here.

### Context Map
| File Path | Contains | When Agent Must Read |
| :--- | :--- | :--- |
| `./ojapilot_prd_v0.3.md` | Single source of truth for scope, features, screens, AI rules, and edge cases | Before planning any task or feature |
| `./idea.md` | Original product concept and problem context | Once at initial repo onboarding |
| `./package.json` | Installed dependencies and runnable scripts | Before running commands or adding packages |
| `./.env.example` | Required environment variable names (no values) | Before touching auth, DB, AI, OAuth, or Paystack |
| `./prisma/schema.prisma` | Local Prisma data model | Before any data or query changes |

---

## Layer 2: Environment & Commands

### Tech Stack, Versions & Installations
* **Runtime:** Node.js `v26.13.0`
* **Package Manager:** `pnpm` (install dependencies via `pnpm install`)
* **Framework & Styling:** Next.js (App Router), TypeScript (`strict: true`), Tailwind CSS
* **Database & ORM:** Local database managed via Prisma ORM (`prisma`)
* **Auth:** Auth.js / NextAuth with Prisma adapter
* **AI & Background Jobs:** Vercel AI SDK (text + static image models) and Inngest (scheduled publishing, OAuth refresh, email pacing, 72-hour grace jobs)
* **Quality & Testing:** ESLint, Vitest
* **Hosting Target:** Local development now; Vercel for production deployment

### Commands
* **Install:** `pnpm install`
* **Dev Server:** `pnpm dev`
* **Production Build:** `pnpm build`
* **Typecheck:** `pnpm exec tsc --noEmit`
* **Lint:** `pnpm lint`
* **Tests:** `pnpm test`
* **Database Inspect:** `pnpm exec prisma studio`
* **Database Migrate (Ask First):** `pnpm exec prisma migrate dev`

### Folder Structure
```
/
├── AGENTS.md, ojapilot_prd_v0.3.md, idea.md, .env.example, package.json
├── prisma/                # schema.prisma and local migrations
├── src/
│   ├── app/               # Next.js App Router pages & API route handlers
│   ├── components/        # Reusable desktop-first, mobile-responsive UI
│   ├── lib/               # Prisma client, auth, encryption, env validation
│   └── services/          # Business logic & integrations (meta, linkedin, email, paystack, ai, jobs)
└── tests/                 # Unit and integration tests
```

---

## Layer 3: Standards & Safety

### Coding Conventions (Clean Code)
* **TypeScript Strictness:** `tsconfig.json` must keep `"strict": true`. Zero `any` types; zero `@ts-ignore` comments.
* **Lint & Typecheck Gate:** `pnpm lint` and `pnpm exec tsc --noEmit` must exit with code `0` and zero warnings on touched files.
* **Modularity:** Keep functions under 50 lines and files under 250 lines; separate UI (`src/components/`) from business logic (`src/services/`).
* **Error Handling:** Wrap every external integration call (Meta, LinkedIn, Email/SMTP, Paystack, AI) in typed error handlers; never fail silently.
* **Naming:** Use `PascalCase` for React components, `camelCase` for functions/variables, and `kebab-case` for file names.

### Security & Secrets
* **No Hardcoded Secrets:** Read all API keys, OAuth secrets, encryption keys, and DB URLs strictly from `process.env`; mirror variable names (never values) in `./.env.example`.
* **Credential Handling:** Route all credential encryption/decryption through `src/lib/` per `./ojapilot_prd_v0.3.md` Section 4.1; never return raw tokens or passwords in API responses.
* **No Secret Logging:** Never print tokens, passwords, Paystack secrets, or full customer payloads to `console.log`.
* **Input & Webhook Validation:** Validate all API inputs with strict schemas and verify Paystack/Meta webhook signatures before processing events.

---

## Layer 4: Hard Boundaries

### Always
* Run `pnpm exec tsc --noEmit`, `pnpm lint`, and `pnpm test` and confirm exit code `0` before declaring any task "done."
* Cite the exact section of `./ojapilot_prd_v0.3.md` that justifies every feature or change.

### Ask First (Require Explicit User Permission)
* Deleting any existing file or folder.
* Running database migrations, resets, or destructive schema edits (`prisma migrate`, `prisma db push --force-reset`).
* Installing new dependencies via `pnpm add`.
* Modifying authentication flows, OAuth token handling, or Paystack billing/grace-period logic.

### Never
* Commit, print, or push `.env` files, API keys, OAuth tokens, or SMTP passwords.
* Skip, delete, or weaken failing tests to make a check pass.
* Build any feature, screen, or channel outside `./ojapilot_prd_v0.3.md` Section 3.1.

---

## Layer 5: Agent Execution Workflow

### 1. Read & Plan
1. Read `./ojapilot_prd_v0.3.md` (relevant layer/section) and all applicable files in the Context Map.
2. Output a numbered plan (max 5 steps) listing exact files to create/edit before writing code.

### 2. Incremental Build Loop
* Implement **one small vertical slice** at a time (e.g., one screen or one integration service).
* Stop after each slice, verify it locally, and report before starting the next slice.

### 3. Definition of Done (Verification Loop)
Repeat until every check passes with zero errors:
1. **PRD Alignment:** Matches `./ojapilot_prd_v0.3.md` Sections 3.1 (Scope), 3.4 (AI Behaviour Rules), and 5.4 (Edge Cases).
2. **Typecheck:** `pnpm exec tsc --noEmit` exits `0`.
3. **Lint:** `pnpm lint` exits `0`.
4. **Tests:** `pnpm test` exits `0`.
5. **Secret Check:** `git diff` contains zero hardcoded keys, tokens, or `.env` values.

### 4. Reporting & Self-Update
* **Mandatory Report:** After every slice, report: (a) files changed, (b) exact commands run and pass/fail results, (c) PRD requirement satisfied, and (d) proposed next slice.
* **Self-Update Rule:** If a new script, folder, or convention is approved by the user, propose a targeted update to `AGENTS.md` (keeping it under 150 lines) in the same report.

## Skill Triggers
Load the matching skill in `.agent/skills/<name>/SKILL.md` before editing files in its scope:
| Skill | Activation | Trigger Paths / Keywords |
| :--- | :---: | :--- |
| `channel-auth-integrations` | Auto | `src/integrations/channels/`, `src/app/api/oauth/`, `src/inngest/channels/` — Meta, LinkedIn, Email OAuth/SMTP, inbound listeners, token refresh. |
| `ai-brand-grounding-queue` | Auto | `src/services/ai/`, `src/services/queue/`, `src/app/api/queue/` — Brand Kit/FAQ prompts, content sourcing, confidence tiers, Approval Queue. |
| `outbound-email-deliverability` | Auto | `src/services/outbound/`, `src/inngest/outbound/`, `src/app/api/outbound/` — outbound pitches, daily caps, opt-outs, SMTP/inbox bounce pauses. |
| `paystack-trial-billing` | **Manual** | Invoke by hand (`/paystack-trial-billing`) ONLY after user approval — `src/integrations/paystack/`, `src/services/billing/`, `src/app/api/webhooks/paystack/`. |
| `lean-responsive-ui` | Auto | `src/components/`, non-API `src/app/` routes (excludes `src/app/api/`) — pages, Approval Queue UI, low-bandwidth previews, plain-English banners. |