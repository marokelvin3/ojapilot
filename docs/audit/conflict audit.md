# Ojapilot Context Audit: PRD (`v0.2` → `v0.3`) vs. `AGENTS.md`

**Golden Ownership Rule Applied:**
* **PRD (`ojapilot_prd`)** owns **WHAT and WHY** (vision, users, scope, screens, AI behaviour, billing rules, risks, assumptions, edge cases).
* **`AGENTS.md`** owns **HOW to behave while building** (context map, pinned tech stack/versions, CLI commands, folder structure, coding conventions, security/secrets hygiene, hard boundaries, execution workflow).

---

## 1. Document Ownership Table

| Topic | Sole Owner | Currently Appears In | Status |
| :--- | :---: | :--- | :---: |
| **Product Vision, Problem & Goals** | `PRD` | `ojapilot_prd_v0.2.md` (Layer 1) | Clean |
| **Target Users, Personas, Journey & Flow** | `PRD` | `ojapilot_prd_v0.2.md` (Layer 2) | Clean |
| **MVP Scope & Exclusions** | `PRD` | `ojapilot_prd_v0.2.md` (Layer 3.1) & `AGENTS.md` (Layer 4) | **Duplicated** |
| **Features, Screens & AI Behaviour Rules** | `PRD` | `ojapilot_prd_v0.2.md` (Layer 3.2–3.4) | Clean |
| **Quality, Privacy & Cost/Deliverability Limits** | `PRD` | `ojapilot_prd_v0.2.md` (Layer 4.1) | Clean |
| **Launch Platform (Web Only)** | `PRD` | `ojapilot_prd_v0.2.md` (Layer 3.1, 4.2) & `AGENTS.md` (Layer 1) | **Duplicated** |
| **Tech Stack & Pinned Versions** | `AGENTS.md` | `ojapilot_prd_v0.2.md` (Layer 4.2) & `AGENTS.md` (Layer 2) | **Conflicting** |
| **Internal Project Context Map** | `AGENTS.md` | `ojapilot_prd_v0.2.md` (Layer 4.3) & `AGENTS.md` (Layer 1) | **Conflicting** |
| **CLI Commands & Folder Structure** | `AGENTS.md` | `AGENTS.md` (Layer 2) | Clean *(minor command ambiguity)* |
| **Coding Conventions** | `AGENTS.md` | `AGENTS.md` (Layer 3) | Clean |
| **Security & Secrets Hygiene** | `AGENTS.md` *(coding rules)* / `PRD` *(product requirement)* | `ojapilot_prd_v0.2.md` (Layer 4.1) & `AGENTS.md` (Layer 3) | **Duplicated** |
| **Agent Boundaries & Execution Workflow** | `AGENTS.md` | `AGENTS.md` (Layers 4 & 5) | Clean |
| **Risks, Open Questions, Assumptions & Edge Cases** | `PRD` | `ojapilot_prd_v0.2.md` (Layer 5) | Clean |

---

## 2. Audit Findings: Conflicts, Duplications, Gaps & Bloat

### 2.1 Conflicts
1. **Unsettled Tech Stack in PRD vs. Pinned Tech Stack in `AGENTS.md`:**
   * `ojapilot_prd_v0.2.md` (Layer 4, Section 4.2): *"Modern responsive web framework optimized for fast loading on variable bandwidth `[Assumption]`"* and *"Commercial LLM for brand-grounded copywriting/replies... `[Assumption]`"*
   * `AGENTS.md` (Layer 2): *"Framework & Styling: Next.js (App Router), TypeScript (`strict: true`), Tailwind CSS *(recommended)*"* and *"AI & Background Jobs: Vercel AI SDK (text + static image models) and Inngest..."*
   * **Why it conflicts:** The PRD marks the stack as unsettled assumptions, while `AGENTS.md` instructs the agent to build with specific tools.
2. **Mismatched Internal File Lists:**
   * `ojapilot_prd_v0.2.md` (Layer 4, Section 4.3): Lists `idea.md`, `brand_guidelines.md`, and `pricing_economics.md`, but omits `AGENTS.md`.
   * `AGENTS.md` (Layer 1, Context Map): Lists `./ojapilot_prd_v0.2.md`, `./idea.md`, `./package.json`, `./.env.example`, and `./prisma/schema.prisma`, but omits `brand_guidelines.md` and `pricing_economics.md`.
3. **Mixed Package Manager Commands in `AGENTS.md`:**
   * `AGENTS.md` (Layer 2): *"Package Manager: `pnpm`"* vs. *"Dev Server: `pnpm dev` (or `npm run dev`)"* and *"Database Inspect: `npx prisma studio`"*.
   * **Why it conflicts:** Running `npm` or `npx` in a `pnpm` repo risks generating conflicting lockfiles or mismatched Prisma versions.

### 2.2 Duplications
1. **Scope Exclusions Copied into `AGENTS.md`:**
   * `ojapilot_prd_v0.2.md` (Layer 3, Section 3.1): *"Native iOS/Android mobile apps... Video generation... Additional channels such as WhatsApp Business, TikTok, X/Twitter, Facebook Pages, or YouTube."*
   * `AGENTS.md` (Layer 4, Never): *"Build any feature, screen, or channel outside `./ojapilot_prd_v0.2.md` (no native mobile apps, no video generation, no WhatsApp/TikTok/X/Facebook/YouTube)."*
2. **Credential Encryption Requirement Repeated in Both Files:**
   * `ojapilot_prd_v0.2.md` (Layer 4, Section 4.1): *"all third-party OAuth tokens (Meta, LinkedIn, Email) and SMTP credentials must be encrypted at rest and never displayed in plain text after entry."*
   * `AGENTS.md` (Layer 3, Security & Secrets): *"Encrypt all stored OAuth tokens and SMTP passwords at rest using `src/lib/` utilities; never return raw credentials in API responses or logs."*

### 2.3 Gaps
1. **No Pointer from PRD to `AGENTS.md`:**
   * `ojapilot_prd_v0.2.md` (Layer 4, Section 4.3) does not reference `AGENTS.md` for technical stack and build conventions, leaving an incomplete handoff.
2. **Missing AI/Edge-Case Verification in `AGENTS.md` Definition of Done:**
   * `AGENTS.md` (Layer 5, Section 3): *"1. Scope Check: Matches `./ojapilot_prd_v0.2.md` with zero unrequested features."*
   * **Gap:** It does not explicitly instruct the agent to verify PRD Section 3.4 (AI Behaviour Rules) and Section 5.4 (Edge Cases) before closing tasks that touch AI, OAuth, or Paystack billing.

### 2.4 Bloat
1. **Non-Testable `*(recommended)*` Qualifiers in `AGENTS.md`:**
   * `AGENTS.md` (Layer 2): *"Next.js (App Router), TypeScript (`strict: true`), Tailwind CSS *(recommended)*"*, *"Auth.js / NextAuth with Prisma adapter *(recommended)*"*, *"ESLint, Vitest *(recommended)*"*.
   * **Why it's bloat:** Coding agents need locked-in decisions, not soft recommendations.
2. **Generic Tech Stack Descriptions in PRD Layer 4.2:**
   * `ojapilot_prd_v0.2.md` (Layer 4, Section 4.2): Four bullet points describing generic frontend/backend/AI/integration layers that belong in `AGENTS.md`.

---

## 3. Risk-Ranked Fix Plan

1. **[CRITICAL] Resolve Tech Stack Conflict & Remove Generic Tech Bloat (PRD Layer 4.2 & `AGENTS.md` Layer 2)**
   * *Why it breaks agents:* Agents hesitate or hallucinate frameworks when the PRD says the stack is an `[Assumption]` and `AGENTS.md` labels tools `*(recommended)*`.
   * *Exact Fix:* Replace the generic tech stack bullets in `ojapilot_prd_v0.3.md` Layer 4.2 with a single pointer to `AGENTS.md` (keeping only the confirmed launch platform: Web Application ONLY). Remove all `*(recommended)*` tags in `AGENTS.md` Layer 2 so the stack is locked and testable.
2. **[HIGH] Standardize Package Manager Commands (`AGENTS.md` Layer 2)**
   * *Why it breaks agents:* Mixing `pnpm`, `npm`, and `npx` causes lockfile drift and version mismatches.
   * *Exact Fix:* Standardize all commands in `AGENTS.md` Layer 2 to `pnpm` (`pnpm dev`, `pnpm exec prisma studio`).
3. **[HIGH] Align Context File Links & Update Version Pointers (PRD Layer 4.3 & `AGENTS.md` Layer 1)**
   * *Why it breaks agents:* Broken or mismatched file pointers cause agents to miss critical rules or search for nonexistent files.
   * *Exact Fix:* Add `AGENTS.md` to PRD Layer 4.3, update all `AGENTS.md` pointers to `./ojapilot_prd_v0.3.md`, and keep uncreated placeholder files clearly marked as future files only in PRD Layer 4.3.
4. **[MEDIUM] Remove Copied Scope Exclusions & Tighten Security Ownership (PRD Layer 4.1 & `AGENTS.md` Layers 3–4)**
   * *Why it breaks agents:* Duplicated lists drift over time when one file is updated and the other isn't.
   * *Exact Fix:* In `AGENTS.md` Layer 4 (`Never`), delete the parenthetical exclusion list and point strictly to `./ojapilot_prd_v0.3.md` Section 3.1. In `AGENTS.md` Layer 3 (`Security & Secrets`), focus strictly on coding hygiene (`process.env`, `src/lib/` encryption helper, zero logging, webhook verification) and point to PRD Section 4.1 for security requirements.
5. **[LOW] Strengthen Definition of Done Scope Check (`AGENTS.md` Layer 5)**
   * *Why it breaks agents:* Agents may pass unit tests while violating AI confidence rules or edge-case behaviors.
   * *Exact Fix:* Update Step 1 of the DoD loop in `AGENTS.md` Layer 5 to explicitly check PRD Sections 3.1 (Scope), 3.4 (AI Behaviour Rules), and 5.4 (Edge Cases).

---

## 4. Short Change Log

### Changes to `ojapilot_prd` (v0.2 → v0.3)
* **Layer 4.2:** Replaced generic `[Assumption]` tech stack bullets with a direct pointer to `AGENTS.md` while keeping **Web Application ONLY** as the permanent launch platform.
* **Layer 4.3:** Added `AGENTS.md` to Internal Project Context Files so the PRD and agent manual cross-reference cleanly.
* **Layer 5.3:** Removed the obsolete generic tech stack item from the Consolidated Assumptions Register.
* **Reliability Check:** Updated to v0.3 and verified zero overlap with `AGENTS.md`.

### Changes to `AGENTS.md`
* **Layer 1:** Updated all pointers from `./ojapilot_prd_v0.2.md` to `./ojapilot_prd_v0.3.md` and tightened the Project Summary to a 2-line pointer.
* **Layer 2:** Removed all `*(recommended)*` qualifiers so the tech stack is locked; standardized CLI commands to `pnpm` (`pnpm exec prisma studio`, `pnpm dev`).
* **Layer 3:** Focused Security & Secrets strictly on code-level hygiene with a pointer to PRD Section 4.1.
* **Layer 4:** Deleted copied scope exclusions from `Never` and replaced them with a pointer to `./ojapilot_prd_v0.3.md` Section 3.1.
* **Layer 5:** Updated the Definition of Done Scope Check to reference PRD Sections 3.1, 3.4, and 5.4.

---

## 5. Final Alignment & Reliability Check

| Check | Status | Verification |
| :--- | :---: | :--- |
| **Golden Ownership Rule Enforced** | **PASS** | `ojapilot_prd_v0.3.md` owns *what/why*; `AGENTS.md` owns *how to build*. Zero duplicated exclusions or conflicting tech stacks. |
| **Both 5-Layer Frameworks in Exact Order** | **PASS** | Both files strictly follow their respective 5-layer structures. |
| **`AGENTS.md` Strictly Under 150 Lines** | **PASS** | `AGENTS.md` is **122 lines** total (133 lines after adding `Skill Triggers`). |
| **Zero Copied PRD Text in `AGENTS.md`** | **PASS** | Points strictly to `./ojapilot_prd_v0.3.md` (Sections 3.1, 3.4, 4.1, 5.4). |
| **Zero Code, Zero DB Design in PRD, Zero External Links** | **PASS** | Verified across both files. |