# AI Agent Guidelines & Project Context — `repo-explorer`

> Root `AGENTS.md` is loaded automatically by Antigravity in both local sessions and cloud Remote Agents.
> Keep this file concise and high-signal—enforce repeatable rules in types, linters, and tests rather than growing prose walls.
> See [`docs/dev/AUTOPILOT_PLANNING_GUIDE.md`](./docs/dev/AUTOPILOT_PLANNING_GUIDE.md) for planning and 1-issue-1-PR autopilot setup instructions.

---

## 1. Project Context
- **Project**: `repo-explorer` — A Chromium-first Chrome Manifest V3 Side Panel extension (with a lightweight opt-in cloud sync & rate-limited free-tier proxy API) that breaks down GitHub repositories using AI so developers can study architecture, design patterns, and open-source contribution workflows. Runs local-first in IndexedDB with zero account required, supports provider-agnostic BYOK + 1-click Copy Packaged Repo Prompt, and offers opt-in zero-knowledge E2EE cross-machine sync. See [`docs/dev/IMPLEMENTATION_PLAN.md`](./docs/dev/IMPLEMENTATION_PLAN.md) for the complete architecture and feature spec.
- **Workflow Mode**: High-velocity greenfield project built via small **1-issue-1-PR** slices with automated verification (`pnpm run verify`) and independent PR review (`cidney-bot`).
- **Tech Stack & Tooling**:
  - **Language & Runtime**: TypeScript (strictest config), Node.js 22 LTS + pnpm 9 (pinned via `mise.toml`).
  - **Extension (`apps/extension`)**: WXT (Manifest V3), React 19, Tailwind CSS, Dexie.js (IndexedDB), Mermaid.js, `react-markdown`, browser-native Web Crypto (`crypto.subtle`).
  - **Shared Core (`packages/shared`)**: Pure TypeScript, Zod schemas, thin `fetch`-based `LLMProvider` (Gemini + OpenAI-compatible + ManagedProxy) & `SearchProvider` (Brave + Tavily + ManagedProxy) adapters, repo context/analysis/chat engines, E2EE crypto helpers.
  - **Cloud API (`apps/api`)**: Hono + Drizzle ORM + Cloudflare Workers + Cloudflare D1 (SQLite) + `jose` (JWT).
  - **Quality & Tests**: Biome (format + lint), `tsc --noEmit`, Vitest (offline unit & local D1 integration tests), Playwright (MV3 smoke tests).
- **Key Commands**:
  - Install dependencies: `pnpm install --frozen-lockfile`
  - Single strict verification command (format + lint + typecheck + test + build): `pnpm run verify`
  - Run locally / smoke test: `pnpm --filter @repo-explorer/extension dev` (extension HMR), `pnpm --filter @repo-explorer/api dev` (local Wrangler + D1), `pnpm run test:smoke` (offline fixture smoke check)
- **Architecture & Module Boundaries**:
  - `packages/shared/` — Pure domain logic, Zod schemas, provider/tool contracts, analysis/chat engines, and Web Crypto E2EE. **Strict rule:** Must NEVER import from `apps/*`, `chrome.*`, DOM (`window`/`document`), or `@cloudflare/workers-types`—only standard Web APIs so it runs identically in Node, Chrome, and Workers.
  - `apps/extension/` — WXT MV3 extension (`entrypoints/background.ts`, `entrypoints/content.ts`, `entrypoints/sidepanel/`, `src/github/`, `src/storage/`, `src/sync/`). May import from `@repo-explorer/shared`, never from `apps/api`. Side panel UI components must call typed service modules rather than raw `fetch`.
  - `apps/api/` — Thin Hono + Drizzle + Cloudflare D1 API (`src/db/`, `src/middleware/`, `src/routes/`). May import from `@repo-explorer/shared`, never from `apps/extension`. Never log user prompts, API keys, or tokens; never store plaintext synced chat/analysis payloads.
  - `fixtures/sample-repo/` — Deterministic offline GitHub repository fixture used by unit, integration, and smoke tests.

---

## 2. Engineering & Quality Standards

### Verification First ("Prove It Works")
- Never mark work complete based on code reading or mocked unit tests alone. Run the project's single `verify` command and produce concrete evidence that the feature works (tests covering happy + error paths, plus real runtime proof where applicable).
- Push repeatable rules down into strict types, linters, and automated tests rather than prose reminders. Whenever a recurring mistake slips through, add a lint rule or regression test so it cannot repeat.

### No "For Now" Shortcuts
- Do not introduce temporary hacks, swallowed errors, unvalidated config/env reads, ad-hoc debug prints, missing timeouts, or silenced type/lint errors unless explicitly tracked in a follow-up issue.
- Every merged PR becomes the example future agents copy—keep patterns clean and idiomatic from commit #1.

### Production-Grade Defaults
- **Explicit Error Handling**: Never ignore errors; propagate or wrap with actionable context.
- **Clean Separation of Concerns**: Keep core domain/parsing/analysis logic pure and decoupled from I/O, CLI/HTTP transport, and UI so it is trivial to test offline.
- **Offline-First Testing**: Unit tests must run deterministically offline with zero live network calls, using realistic fixtures (avoid synthetic mocks that contradict real behavior).
- **Security Hygiene**: Never hardcode secrets, log tokens/credentials, or pass unsanitized paths/inputs into shell commands or queries (guard against path traversal when scanning repositories).
- **Strict Issue Scope**: Build strictly what the linked GitHub issue asks for. Do not silently refactor unrelated files or pull in out-of-scope features.

### Interactive vs. Headless Verification Rule
- During an **interactive local session**, do not defer locally runnable checks into a `Needs Human Verification` note—run them together with the user before opening the PR.
- `Needs Human Verification` is strictly for **headless/automated reviews** to flag runtime checks that physically cannot run offline (e.g., live external APIs or visual browser layout).

---

## 3. Code Documentation & Commenting Rules
- **Natural Developer Voice**: Write clear, human comments explaining *why* non-obvious decisions, trade-offs, invariants, or edge cases exist.
- **No AI Slop Formatting**: Never use robotic prefixes (`Decision:`, `Caveat:`, `Situation:`, `Impact:`) or bulky `===` banner dividers. Use lightweight dividers (e.g., `// --- Section Name ---`) only where they genuinely help.

---

## 4. Git, Branching & Commit Guidelines
- **Branch Hierarchy & Merge Strategy**:
  - `main`: Release-only branch containing end-to-end verified, tagged releases (`v0.1.0`, `v0.2.0`, `v1.0.0`).
  - `develop`: Active integration branch. All feature, fix, and chore PRs target `develop`.
  - **Regular Merge Commits (`--merge`)**: Merge PRs into `develop` (and `develop` into `main` on release) using standard merge commits—preserving full logical commit history while still enabling single-command PR rollbacks (`git revert -m 1 <merge-sha>`). Never squash-merge `develop` into `main`.
- **1 Branch / 1 PR per Issue**: Use clear branch names (`feat/issue-<id>-<short-slug>`, `fix/issue-<id>-<short-slug>`, `chore/issue-<id>-<short-slug>`).
- **Conventional Commits**: `<type>(<scope>): <imperative summary>` (`feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `chore`).
- **Self-Contained Commit Messages**: Describe the concrete code/behavior change in plain domain terms so `git log` makes sense months later. Never reference ephemeral planning docs, step numbers, or prompt phases.
- **Small, Logical Commits**: Commit in small, single-purpose units rather than dumping an entire issue into one giant commit.
- **Push Policy**: In interactive local sessions, do not run `git push` unless explicitly requested. (Automated headless runners handle branch pushes and PR creation according to their pipeline.)

---

## 5. Local Tracking & Planning Docs (`docs/dev/`)
- **Running State**: Optionally maintain an uncommitted `docs/dev/CURRENT_STATE.md` to track completed issues, decisions, and next steps across sessions.
- **Implementation Plans**: Save any written implementation plan in `docs/dev/` with `implementation_plan` or `IMPLEMENTATION_PLAN` in the filename (e.g., `docs/dev/issue_5_implementation_plan.md`).
