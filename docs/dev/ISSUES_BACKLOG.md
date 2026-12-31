# `repo-explorer` — GitHub Labels & 1-Issue-1-PR Backlog

> **Purpose:** Complete, ready-to-create GitHub labels and 23 self-contained implementation issues for `repo-explorer`.
> Every issue follows `.github/ISSUE_TEMPLATE/implementation.yml` and [`docs/dev/AUTOPILOT_PLANNING_GUIDE.md`](./AUTOPILOT_PLANNING_GUIDE.md) so an autonomous coding agent (with zero memory of our planning conversation) can implement, verify, and open a clean PR for each slice.
>
> **Architecture Reference:** [`docs/dev/IMPLEMENTATION_PLAN.md`](./IMPLEMENTATION_PLAN.md) and [`AGENTS.md`](../../AGENTS.md).

---

## 0. GitHub Labels Setup

Run this once after creating the GitHub repository (before creating issues #1–#23):

```bash
# Area labels
gh label create "area:shared"    --color "5319e7" --description "Shared domain logic, Zod schemas & crypto (packages/shared)" --force
gh label create "area:extension" --color "1d76db" --description "Chrome MV3 runtime, GitHub client, Dexie storage & sync engine" --force
gh label create "area:ui"        --color "0e8a16" --description "Side panel React UI, Mermaid viewer, chat UI & onboarding UX" --force
gh label create "area:ai"        --color "f9d0c4" --description "LLM/search adapters, repo analysis pipeline & chat agent" --force
gh label create "area:backend"   --color "2ca02c" --description "Cloudflare Workers + Hono + Drizzle/D1 API (apps/api)" --force
gh label create "area:security"  --color "b60205" --description "Client-side E2EE Web Crypto, GitHub OAuth/JWT & quota safety" --force
gh label create "area:devops"    --color "7f7f7f" --description "Monorepo scaffold, CI/CD, tooling & verify pipeline" --force
gh label create "area:qa"        --color "e377c2" --description "Fixtures, offline integration tests & Playwright E2E smoke tests" --force

# Type labels
gh label create "type:feature"       --color "a2eeef" --description "New feature or capability" --force
gh label create "type:bug"           --color "d73a4a" --description "Bug fix" --force
gh label create "type:chore"         --color "ededed" --description "Tooling, scaffolding, or maintenance task" --force
gh label create "type:research"      --color "fbca04" --description "Research / investigation / design decision" --force
gh label create "type:documentation" --color "0075ca" --description "Documentation improvements" --force

# Priority labels
gh label create "priority:blocker" --color "b60205" --description "Launch or foundation blocker" --force
gh label create "priority:high"    --color "d93f0b" --description "High priority" --force

# Phase labels
gh label create "phase:1-foundation" --color "c5def5" --description "Phase 1: Monorepo foundation & core context engine" --force
gh label create "phase:2-core"       --color "c5def5" --description "Phase 2: LLM adapters, 2-pass analysis & core side panel" --force
gh label create "phase:3-chat"       --color "c5def5" --description "Phase 3: Grounded tool-calling chat & web search" --force
gh label create "phase:4-cloud"      --color "c5def5" --description "Phase 4: Cloud backend, E2EE sync & managed free-tier proxy" --force
gh label create "phase:5-polish"     --color "c5def5" --description "Phase 5: Playwright smoke tests & release polish" --force

# Autopilot workflow labels
gh label create "agent:ready"       --color "008672" --description "Bounded, ready for autonomous agent pickup" --force
gh label create "agent:auto-merge"  --color "7057ff" --description "Auto-merge into develop once verify + cidney-bot approve" --force
gh label create "agent:in-progress" --color "fbca04" --description "Claimed by autonomous runner" --force
gh label create "needs-human"       --color "d93f0b" --description "Needs human review or decision" --force
```

### GitHub Milestones Setup (Release Gates)

Create the 3 release milestones before creating issues `#1`–`#23` (create issues in **exact numerical order 1 → 23** on a fresh repo so every `Blocked by: #N` reference matches 1-to-1):

```bash
gh api repos/:owner/:repo/milestones -f title="v0.1.0" -f description="Release 1: Usable Local-First MVP (Issues #1-#13 + post-test fix issues)"
gh api repos/:owner/:repo/milestones -f title="v0.2.0" -f description="Release 2: Grounded Chat & Local Library (Issues #14-#16 + post-test fix issues)"
gh api repos/:owner/:repo/milestones -f title="v1.0.0" -f description="Release 3: Cloud E2EE Sync, Free-Tier Proxy & Launch Polish (Issues #17-#23 + post-test fix issues)"
```

| GitHub Milestone | Assigned Issues | Notes |
|---|---|---|
| **`v0.1.0`** | `#1`–`#13` | Includes `#13` (web search adapters) because `#12` Guided Settings depends on `#13`. Any bugs found during `v0.1.0` Chrome testing are added as new issues in `v0.1.0` before cutting the release to `main`. |
| **`v0.2.0`** | `#14`–`#16` | Add any chat/library bugs found during `v0.2.0` testing as new issues in `v0.2.0` before cutting to `main`. |
| **`v1.0.0`** | `#17`–`#23` | Add any sync/quota/E2E bugs found during `v1.0.0` testing as new issues in `v1.0.0` before cutting to `main`. |

---

## Phase 1 — Foundation & Core Repo Context Engine

---

### Issue #1: `[DevOps]: Foundation monorepo scaffold, strict tooling, fixture repo & verify command`
**Labels:** `area:devops`, `area:qa`, `type:chore`, `priority:blocker`, `phase:1-foundation`, `agent:ready` *(No `agent:auto-merge` — human review foundation PR)*

#### Goal & why it matters
Establish the clean, strict TypeScript monorepo foundation and single offline `pnpm run verify` command before any feature code lands. Every future PR copies the conventions set here, so strict types, module boundaries, deterministic test fixtures, and CI must work from commit #1.

#### Description & scope
Set up the workspace layout defined in `docs/dev/IMPLEMENTATION_PLAN.md` and `AGENTS.md`:
- **Root config:**
  - `mise.toml` pinning `node = "22"` and `pnpm = "9"`.
  - `pnpm-workspace.yaml` with `packages/*` and `apps/*`.
  - `tsconfig.base.json` with strictest TypeScript flags (`strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, `noFallthroughCasesInSwitch`, `noUnusedLocals`, `noUnusedParameters`).
  - `biome.json` enforcing formatting + strict linting across all workspaces (including disallowing `any`, console noise where appropriate, and unused imports).
  - Root `package.json` with single strict command:
    - `pnpm run verify`: runs `format:check` → `lint` → `typecheck` → `test` → `build` (fail-fast nonzero exit).
    - `pnpm run test:smoke`: offline fixture smoke script placeholder wired to `packages/shared` + fixture validation.
- **Workspaces (minimal clean skeletons):**
  - `packages/shared/` (`@repo-explorer/shared`): exports a minimal health/version constant + Vitest unit test; configured with `lib: ["ES2022"]` (NO DOM / Chrome / Cloudflare Worker types to enforce purity at compile time).
  - `apps/extension/` (`@repo-explorer/extension`): WXT Manifest V3 extension skeleton with React 19, Tailwind CSS, `sidePanel` permission in `wxt.config.ts`, minimal `entrypoints/background.ts`, `entrypoints/content.ts`, and `entrypoints/sidepanel/` rendering a placeholder view; builds cleanly with `wxt build`.
  - `apps/api/` (`@repo-explorer/api`): Hono + Cloudflare Workers (`wrangler.toml`) skeleton exposing `GET /health` returning `{ ok: true, service: "repo-explorer-api" }` + offline Vitest test exercising `app.request('/health')` + dry-run bundle check.
- **Deterministic Offline Fixture (`fixtures/sample-repo/`):**
  - Realistic mini repository fixture containing `README.md`, `CONTRIBUTING.md`, `package.json`, `Dockerfile`, `src/index.ts`, `src/routes/users.ts`, `src/services/auth.ts`, `src/db/schema.ts`, plus a GitHub-API-shaped `tree.json` (including noise entries like `node_modules/pkg/index.js`, `package-lock.json`, `dist/bundle.min.js`, `assets/logo.png` to test filtering later).
- **CI & Agent Harness Files:**
  - `.github/workflows/ci.yml` running `pnpm install --frozen-lockfile` and `pnpm run verify` on PRs and pushes to `develop` and `main`.
  - Verify existing `.agents/environment.json` and `.agents/skills/verify/SKILL.md` align with the exact workspace scripts created in this PR (tighten `.agents/environment.json` to `pnpm install --frozen-lockfile` once `pnpm-lock.yaml` is committed).

#### Acceptance criteria
- [ ] `pnpm install --frozen-lockfile` and `pnpm run verify` exit 0 completely offline.
- [ ] `packages/shared` fails `tsc --noEmit` if DOM (`window`/`document`), `chrome`, or Cloudflare Worker types are referenced (enforced via `tsconfig.json` `lib`/`types`).
- [ ] `apps/extension` builds a valid Chrome MV3 bundle (`side_panel` manifest entry present in build output).
- [ ] `apps/api` serves `GET /health` returning HTTP 200 JSON in an offline Vitest test and passes dry-run Worker bundling.
- [ ] `fixtures/sample-repo/` includes both source/manifest files and `tree.json` with realistic noise entries.
- [ ] `.github/workflows/ci.yml` is created and `.agents/environment.json` + `.agents/skills/verify/SKILL.md` match the implemented commands and scripts.

#### Dependencies
Blocked by: None
Related: None

#### Verification & proof of work
- Run `pnpm run verify` and paste full pass summary (format, lint, typecheck, test, extension build, API build check).
- Verify built MV3 `manifest.json` inside `apps/extension/.output/` includes `side_panel` and `sidePanel` permission.
- Run a quick negative check during development (do not commit) confirming Biome/TypeScript catches an unused variable or invalid import boundary.

#### Out of scope
- Real feature logic (schemas, GitHub client, LLM adapters, Drizzle DB tables, or real UI tabs).
- Deploying to Cloudflare or publishing to Chrome Web Store.

---

### Issue #2: `[Shared]: Define Zod schemas & core domain interfaces`
**Labels:** `area:shared`, `type:feature`, `priority:blocker`, `phase:1-foundation`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Establish the single source of truth for all runtime-validated data shapes and provider contracts in `packages/shared`. Every downstream extension, AI, and backend issue builds directly on these types so layers never drift out of sync.

#### Description & scope
Add strictly typed Zod schemas and pure TypeScript interfaces in `packages/shared/src/`:
- **`schemas/repo.ts`**: `RepoRefSchema` (`owner`, `repo`, `branch`, `commitSha?`), `GitTreeEntrySchema`, `RepoFileSchema`, `ActiveTabContextSchema` (`url`, `repoRef?`, `filePath?`, `pageType`: `'repo_home' | 'blob' | 'tree' | 'pull' | 'issue' | 'other'`, `selectedText?`).
- **`schemas/analysis.ts`**: `TriageFilePickSchema` (`path`, `reason`, `priority`), `TriageResultSchema`, `AnalysisSectionsSchema` (`overview`, `architecture`, `mermaidDiagram?`, `studyGuide`, `contributorQuickstart`), `RepoAnalysisSchema` (keyed by `owner/repo@commitSha`, includes `filesRead[]`, timestamps, soft-delete `deletedAt?`).
- **`schemas/chat.ts`**: `ChatToolCallSchema`, `ChatToolResultSchema`, `ChatMessageSchema` (`id`, `sessionId`, `role`, `content`, `tabContext?`, `toolCalls?`, `warnings?`, `createdAt`), `ChatSessionSchema` (`id`, `repoFullName`, `title`, `createdAt`, `updatedAt`, `deletedAt?`).
- **`schemas/settings.ts`**: `LLMProviderConfigSchema` (`mode`: `'managed_default' | 'gemini' | 'openai_compatible'`, `model`, `baseUrl?`), `SearchProviderConfigSchema` (`mode`: `'managed_default' | 'brave' | 'tavily' | 'disabled'`), `AppSettingsSchema` (non-secret preferences; secrets typed separately in `LocalSecretsSchema` so they can never accidentally serialize into sync payloads).
- **`schemas/sync.ts` & `schemas/quota.ts`**: `EncryptedEnvelopeSchema` (`ciphertextB64`, `ivB64`, `saltB64`, `keyVersion`), `SyncItemSchema` (`entityType`: `'analysis' | 'chat_session' | 'vault_check'`, `entityId`, `envelope`, `updatedAt`, `deletedAt?`), `SyncPullResponseSchema`, `SyncPushRequestSchema`, `SyncPushResponseSchema`, `QuotaStatusSchema`, `AppErrorCodeSchema` (typed errors: `GITHUB_RATE_LIMIT`, `GITHUB_AUTH_REQUIRED`, `GITHUB_ORG_SSO_REQUIRED`, `USER_QUOTA_EXHAUSTED`, `GLOBAL_QUOTA_EXHAUSTED`, `LLM_ERROR`, `SEARCH_ERROR`, `E2EE_INVALID_PASSPHRASE`).
- **`contracts/providers.ts`**: Pure interfaces `LLMProvider` (`streamChat`, `testConnection`), `SearchProvider` (`search`, `testConnection`), `GitHubClient` (`getRepoMeta`, `getRecursiveTree`, `getFileContent`, `searchCode`, `getRateLimit`), and `ToolDefinition` / `ToolExecutor`.
- Re-export everything cleanly from `packages/shared/src/index.ts`.

#### Acceptance criteria
- [ ] All schemas parse valid payloads and reject malformed payloads with clear Zod errors.
- [ ] `LocalSecretsSchema` is structurally separate from `AppSettingsSchema` and `SyncItemSchema` (secrets cannot be included in sync payloads).
- [ ] `packages/shared` compiles with zero DOM, `chrome.*`, or Cloudflare Worker imports.
- [ ] Unit tests cover valid parsing, edge cases (empty strings, invalid repo slugs, path traversal strings rejected in repo paths, malformed base64), and invalid inputs for every schema file.

#### Dependencies
Blocked by: #1
Related: None

#### Verification & proof of work
- `pnpm run verify` passes with zero errors/warnings.
- Vitest suite in `packages/shared` tests happy + rejection cases across all schema modules (`repo`, `analysis`, `chat`, `settings`, `sync`, `quota`).

#### Out of scope
- Implementing provider adapters, HTTP calls, IndexedDB storage, or UI components.

---

### Issue #3: `[Extension]: Build GitHub REST API client with rate-limit, SSO & path sanitization`
**Labels:** `area:extension`, `type:feature`, `priority:high`, `phase:1-foundation`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Provide a rock-solid, security-hygienic GitHub REST API client inside `apps/extension` that works seamlessly across Guest mode (60 req/hr), signed-in `read:user` OAuth mode (5,000 req/hr on public repos), and local Fine-Grained PAT mode (private & organization repos), with explicit, actionable error reporting.

#### Description & scope
Implement `GitHubClient` (from `@repo-explorer/shared`) in `apps/extension/src/github/`:
- **`client.ts`**:
  - Accepts injectable `fetch` (for 100% offline deterministic testing) and token provider (`pat` takes precedence over local `oauthToken`; no header when unauthenticated).
  - Methods:
    - `getRepoMeta(owner, repo)` — fetches default branch, description, private flag, stars, language, and resolves latest default-branch `commitSha`.
    - `getRecursiveTree(owner, repo, ref)` — `GET /repos/{owner}/{repo}/git/trees/{ref}?recursive=1` (handles `truncated: true` gracefully by surfacing a warning flag).
    - `getFileContent(owner, repo, path, ref)` — validates & sanitizes `path` against traversal (`..`, null bytes, leading `/`), decodes UTF-8 base64 content safely, rejects binary/oversized files cleanly.
    - `searchCode(owner, repo, query)` — calls `GET /search/code`; if unauthenticated (`401` or no token), returns an explicit typed `GITHUB_AUTH_REQUIRED` error (never silently returns empty results!).
    - `getRateLimit()` — `GET /rate_limit` + parses `x-ratelimit-remaining`, `x-ratelimit-limit`, `x-ratelimit-reset` headers on every response and invokes an optional rate-limit observer callback.
  - Timeouts via `AbortSignal` on all requests.
- **`errors.ts`**: Maps HTTP status & GitHub headers (`X-GitHub-SSO`, `x-ratelimit-remaining: 0`, `401`, `403`, `404`) into structured typed errors (`GITHUB_RATE_LIMIT` with reset timestamp, `GITHUB_ORG_SSO_REQUIRED` with org SSO URL if present, `GITHUB_AUTH_REQUIRED`, `NOT_FOUND`).

#### Acceptance criteria
- [ ] All 5 `GitHubClient` methods are implemented with strict input validation and `AbortSignal` timeouts.
- [ ] Token precedence works: Fine-Grained PAT > local OAuth `read:user` token > unauthenticated.
- [ ] Path sanitization blocks traversal attempts (`../secret`, `/etc/passwd`, `%2e%2e`).
- [ ] Every response parses rate-limit headers (`remaining`, `limit`, `resetAt`) and exposes them to callers.
- [ ] Unauthenticated `searchCode` explicitly returns typed `GITHUB_AUTH_REQUIRED` (no silent empty fallback).
- [ ] `403` with `X-GitHub-SSO` header maps to `GITHUB_ORG_SSO_REQUIRED` with actionable context.
- [ ] Never logs Authorization headers or tokens anywhere.

#### Dependencies
Blocked by: #2
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly.
- Offline Vitest suite (using mocked `fetch` + `fixtures/sample-repo/`) covers: public fetch, PAT/OAuth precedence, UTF-8 base64 decoding (including multi-byte Unicode), path-traversal rejection, `403` rate-limit parsing, `X-GitHub-SSO` org error, unauthenticated `searchCode` rejection, and timeout abort.

#### Out of scope
- Active tab URL parsing / Chrome extension messaging (Issue #4).
- Caching analyses in IndexedDB (Issue #8).

---

### Issue #4: `[Extension]: Implement active GitHub tab context tracker (background + content)`
**Labels:** `area:extension`, `type:feature`, `priority:high`, `phase:1-foundation`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Let the side panel automatically know which GitHub repo, branch, file, PR, or highlighted code snippet the user is viewing—and let clicking any verified file link in the side panel jump the active GitHub tab straight to that file/line—without heavy or fragile GitHub DOM injection.

#### Description & scope
Implement URL parsing, lightweight content observation, and typed message passing in `apps/extension/`:
- **`src/github/urlParser.ts`** (pure function, trivial to unit test):
  - Parses GitHub URLs into `ActiveTabContext`:
    - Repo home (`https://github.com/owner/repo`)
    - File view (`.../blob/<ref>/<path>#L10-L25`) — extracts `branch/ref`, `filePath`, optional line range
    - Directory view (`.../tree/<ref>/<path>`)
    - Pull Request (`.../pull/<num>`) & Issue (`.../issues/<num>`)
    - Non-GitHub or non-repo pages (`github.com/settings`, `github.com/notifications`, `github.com/explore`, `google.com`) cleanly return `repoRef: undefined`.
  - Helper `buildGitHubFileUrl(repoRef, filePath, lineRange?)` for safe clickable links.
- **`src/messaging/protocol.ts`**: Typed Chrome runtime message contracts (`GET_ACTIVE_TAB_CONTEXT`, `ACTIVE_TAB_UPDATED`, `NAVIGATE_TO_FILE`, `GET_SELECTION`).
- **`entrypoints/content.ts`**: Lightweight, passive script running on `https://github.com/*` that ONLY reads `window.location.href` and `window.getSelection()?.toString()` (trimmed & length-capped, e.g. 4,000 chars) on demand or GitHub Turbo navigation (`turbo:load` / `popstate`). Injects zero visible UI into GitHub's DOM.
- **`entrypoints/background.ts`**:
  - Configures Chrome `sidePanel.setPanelBehavior({ openPanelOnActionClick: true })`.
  - Listens to `chrome.tabs.onActivated` and `chrome.tabs.onUpdated` to broadcast `ACTIVE_TAB_UPDATED` to the side panel.
  - Handles `NAVIGATE_TO_FILE` by validating the target URL starts with `https://github.com/` and updating the active tab safely.

#### Acceptance criteria
- [ ] `urlParser.ts` accurately handles repo roots, nested blob paths, branches with slashes (best-effort + ref resolution), `#L` / `#L10-L25` anchors, PRs, issues, and ignores non-repo GitHub pages (`settings`, `explore`, `orgs`, `marketplace`).
- [ ] `content.ts` performs zero DOM mutations on GitHub pages and caps selected text length cleanly.
- [ ] `NAVIGATE_TO_FILE` rejects any non-`https://github.com/` URL (prevents open redirect / `javascript:` URLs).
- [ ] Unit tests cover URL parsing edge cases, safe link builder, and message protocol validation.

#### Dependencies
Blocked by: #2
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly (including `wxt build`).
- Vitest tests cover 15+ GitHub URL variants + non-GitHub URLs + `NAVIGATE_TO_FILE` URL validation.

#### Out of scope
- Side panel React UI components (Issue #9).
- GitHub OAuth flow or background E2EE sync scheduling (Issues #18, #20).

---

### Issue #5: `[Shared]: Build deterministic repo context engine & prompt packager`
**Labels:** `area:shared`, `area:ai`, `type:feature`, `priority:high`, `phase:1-foundation`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Power BOTH the 2-pass repo analysis pipeline and the 1-click "Copy Packaged Repo Prompt" feature from a single pure, deterministic engine. Filtering noise, detecting manifests, selecting high-signal files heuristically, and enforcing token budgets in pure code keeps token costs low and makes "Copy Packaged Repo Prompt" work even with zero API keys.

#### Description & scope
Implement pure modules in `packages/shared/src/context/`:
- **`treeFilter.ts`**:
  - Filters out noise deterministically: `node_modules/`, `.git/`, `vendor/`, `dist/`, `build/`, `.next/`, `coverage/`, lockfiles (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `Cargo.lock`, `poetry.lock`, `go.sum`), binaries/images/fonts/archives, minified files (`*.min.js`, `*.map`).
  - Formats a compact, readable indented tree string capped to a configurable line/token budget (preserving top-level & core source directories when huge).
- **`manifestDetector.ts`**:
  - Identifies high-priority documentation & manifest files (`README*`, `CONTRIBUTING*`, `ARCHITECTURE*`, `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `pom.xml`, `Dockerfile`, `docker-compose*.yml`, `.github/workflows/*.yml`) and infers preliminary stack tags deterministically.
- **`heuristicSelector.ts`**:
  - Scores and ranks non-manifest source files when no LLM triage key is configured (or as a fallback): prioritizes entry points (`index.*`, `main.*`, `app.*`, `server.*`), routers/controllers, schemas/models, core `src/` / `pkg/` / `internal/` / `cmd/` files over test fixtures/snapshots.
- **`tokenBudget.ts`**:
  - Fast deterministic token estimator (chars/4 with safety margin) and intelligent file truncator (preserves top imports/declarations + clear truncation marker `[... truncated N lines ...]` so prompts never overflow context limits).
- **`promptPackager.ts`**:
  - Supports 3 presets: `'architecture'` (*Architecture Breakdown*), `'study_patterns'` (*Study Patterns & Reading Guide*), and `'contributor'` (*Contributor Onboarding*).
  - Outputs `{ promptText, estimatedTokens, includedFiles, truncatedFiles }` combining the chosen preset instructions, repo metadata, pruned tree, and budgeted file contents.

#### Acceptance criteria
- [ ] Running `treeFilter` on `fixtures/sample-repo/tree.json` strips `node_modules/`, `package-lock.json`, `dist/bundle.min.js`, and `assets/logo.png` while retaining all real source & manifest files.
- [ ] `manifestDetector` accurately extracts manifests and stack hints from `fixtures/sample-repo/`.
- [ ] `heuristicSelector` deterministically selects entry points, routes, auth service, and schema files in ranked order.
- [ ] `tokenBudget` enforces hard max token ceilings across multi-file packages without exceeding the budget.
- [ ] `promptPackager` produces clean, ready-to-paste prompts for all 3 presets with accurate token estimates.

#### Dependencies
Blocked by: #2
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly.
- Offline Vitest tests against `fixtures/sample-repo/` validate tree filtering, manifest detection, heuristic ranking, token ceiling enforcement, oversized-file truncation, and all 3 prompt presets.
- Include a smoke test printing the generated prompt summary (included files + estimated tokens) for `fixtures/sample-repo/`.

#### Out of scope
- LLM-based triage or synthesis calls (Issue #7).
- Copy Prompt UI (Issue #11).

---

## Phase 2 — AI Providers, Repo Analysis & Core Side Panel

---

### Issue #6: `[AI]: Implement provider-agnostic LLM adapters (Gemini + OpenAI-compatible)`
**Labels:** `area:ai`, `area:shared`, `type:feature`, `priority:high`, `phase:2-core`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Prevent vendor lock-in (no Google ADK / LangChain) by implementing two clean, thin `fetch`-based `LLMProvider` adapters: one native **Google Gemini** adapter (for free Google AI Studio keys) and one generic **OpenAI-compatible** adapter (covering GitHub Models, Groq, OpenRouter, Ollama, and OpenAI).

#### Description & scope
Implement in `packages/shared/src/llm/`:
- **`sseParser.ts`**: Robust Server-Sent Events (SSE) stream parser handling chunk boundaries across UTF-8 multibyte splits, `data: [DONE]`, empty heartbeats, and error frames.
- **`geminiAdapter.ts`**:
  - Implements `LLMProvider` against Gemini's `streamGenerateContent?alt=sse` endpoint.
  - Supports system instructions, multi-turn conversation messages, structured JSON output mode (`responseMimeType: "application/json"`), standard tool definitions (`functionDeclarations`), tool-call chunks, tool-result turns, `AbortSignal` cancellation, and request timeouts.
  - Implements `testConnection()` (lightweight minimal check returning clear pass/fail + actionable message for invalid key / quota / network error).
- **`openaiCompatibleAdapter.ts`**:
  - Implements `LLMProvider` against configurable `${baseUrl}/chat/completions` (`stream: true`).
  - Supports presets metadata helper (GitHub Models, Groq, OpenRouter, Ollama local, OpenAI) while allowing custom Base URL + model.
  - Supports streaming text deltas, incremental `tool_calls` argument accumulation across SSE chunks, JSON mode, `AbortSignal`, timeouts, and `testConnection()`.
- **`registry.ts`**: Factory `createLLMProvider(config, secrets)` returning the matching `LLMProvider`.
- Injectable `fetch` parameter on all adapters so every test runs 100% offline.

#### Acceptance criteria
- [ ] Both adapters implement the exact `LLMProvider` contract from `@repo-explorer/shared` (text streaming + tool calls + JSON mode + `testConnection`).
- [ ] `sseParser` handles fragmented chunks split mid-line and mid-UTF-8 character without corruption.
- [ ] `AbortSignal` aborts in-flight streams cleanly without hanging promises or unhandled rejections.
- [ ] HTTP `401`, `429`, `5xx`, and malformed JSON responses produce typed, actionable errors (never leaking API keys in error messages).
- [ ] Zero vendor SDKs or heavy frameworks added—pure TypeScript + Web `fetch`.

#### Dependencies
Blocked by: #2
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly.
- Offline Vitest tests using recorded SSE fixture streams cover: Gemini text stream, Gemini function-call stream, OpenAI text stream, OpenAI multi-chunk tool-call argument assembly, abort mid-stream, `401`/`429` error mapping, and `testConnection`.

#### Out of scope
- `ManagedProxyLLMProvider` (Issue #22).
- Settings UI (Issue #12).

---

### Issue #7: `[AI]: Build 2-pass repo analysis orchestrator, path verifier & Mermaid validator`
**Labels:** `area:ai`, `area:shared`, `type:feature`, `priority:high`, `phase:2-core`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Deliver the core value of `repo-explorer`: a fast, deterministic, anti-gimmick repository breakdown engine that produces verified file citations and valid Mermaid architecture diagrams rather than shallow README summaries or hallucinated links.

#### Description & scope
Implement in `packages/shared/src/analysis/`:
- **`prompts.ts`**: Carefully engineered prompts for:
  - Pass 1 (Architectural Triage): strict JSON output asking for 12–20 highest-signal files + rationale given pruned tree + README + manifests.
  - Pass 2 (Deep Synthesis): structured output across the 4 core views (**Overview & Tech Stack**, **Architecture & Data Flow + Mermaid**, **Study Guide: Patterns & Reading Path**, **Contributor Quickstart**), explicitly citing real repo file paths.
- **`pathVerifier.ts`**:
  - Extracts all markdown/backtick file path references from generated analysis text and validates them against the real `Set<string>` from the repo's Git Tree.
  - Marks valid paths as verified clickable links; flags/strips non-existent hallucinated paths so zero dead links ever reach the user.
- **`mermaidValidator.ts`**:
  - Extracts Mermaid fenced code blocks, performs deterministic structural/syntax checks (valid diagram header like `flowchart`/`graph`/`sequenceDiagram`, balanced brackets/quotes, no unescaped problematic HTML/labels), and supports a single bounded LLM repair pass (or clean fallback notice) when invalid syntax is detected.
- **`orchestrator.ts`**:
  - Runs the full pipeline with progress callbacks (`mapping` → `triaging` → `fetching_files` → `synthesizing` → `verifying` → `done`):
    1. Fetch metadata + tree + manifests (using `GitHubClient` + `context/`).
    2. Pass 1 triage via `LLMProvider` (Zod-validated JSON; gracefully falls back to `heuristicSelector` with a warning if triage JSON fails).
    3. Parallel file fetch (concurrency-limited, e.g. max 6 in flight) within token budget; supports optional user-supplied `overrideFiles[]` for custom re-runs.
    4. Pass 2 streamed synthesis with live partial section callbacks, followed by `pathVerifier` + `mermaidValidator`, returning a complete `RepoAnalysis` tagged with `commitSha` and `filesRead[]`.
  - Supports `AbortSignal` cancellation at every stage.

#### Acceptance criteria
- [ ] Full 2-pass pipeline runs end-to-end offline against `fixtures/sample-repo/` with a deterministic mock `LLMProvider` and mock `GitHubClient`.
- [ ] Invalid Pass 1 JSON falls back cleanly to `heuristicSelector` without crashing and records a non-silent warning.
- [ ] `pathVerifier` verifies real paths (`src/services/auth.ts`) and rejects hallucinated paths (`src/does-not-exist.ts`).
- [ ] `mermaidValidator` accepts valid flowcharts/sequence diagrams and catches/repairs broken syntax (e.g., invalid header or unclosed brackets), falling back cleanly if repair also fails.
- [ ] `AbortSignal` cancels cleanly during file fetch or LLM streaming.

#### Dependencies
Blocked by: #5, #6
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly.
- Offline Vitest tests cover full pipeline happy path on `fixtures/sample-repo/`, Pass 1 malformed JSON fallback, hallucinated path stripping, Mermaid valid/repaired/fallback cases, custom `overrideFiles[]`, and cancellation.

#### Out of scope
- Rendering Mermaid SVG in DOM (Issue #10).
- Persisting analyses to IndexedDB (Issue #8).

---

### Issue #8: `[Extension]: Implement Dexie IndexedDB local store & extension settings store`
**Labels:** `area:extension`, `type:feature`, `priority:high`, `phase:2-core`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Make `repo-explorer` truly local-first and instant: repo breakdowns and multi-thread chats persist permanently across browser restarts, power instant local full-text search over decrypted records, and keep sensitive API keys/PATs strictly isolated in `chrome.storage.local`.

#### Description & scope
Implement in `apps/extension/src/storage/`:
- **`db.ts`** (Dexie.js):
  - Tables:
    - `analyses`: primary key `id` (`owner/repo@commitSha`), indexed by `repoFullName`, `updatedAt`, `deletedAt`.
    - `chatSessions`: primary key `id` (UUID), indexed by `repoFullName`, `updatedAt`, `deletedAt`.
    - `chatMessages`: primary key `id` (UUID), indexed by `sessionId`, `[sessionId+createdAt]`.
    - `syncState`: primary key `[entityType+entityId]`, indexed by `dirty`, `lastSyncedAt`.
  - Typed repository helpers: `saveAnalysis`, `getLatestAnalysisForRepo`, `getAnalysisById`, `listAnalyzedRepos`, `createChatSession`, `renameChatSession`, `softDeleteChatSession`, `listChatSessionsForRepo`, `appendChatMessage`, `replaceMessagesFrom` (for edit & retry), `listDirtySyncItems`, `markSynced`.
  - Soft deletes (`deletedAt`) automatically mark `syncState.dirty = 1` so future E2EE sync propagates deletions across machines.
- **`localSearch.ts`**:
  - Instant case-insensitive client-side search across non-deleted `analyses` (repo name + section text) and `chatSessions` / `chatMessages` (title + message content), returning ranked snippets with repo/session references.
- **`settingsStore.ts`**:
  - Wraps `chrome.storage.local` (with an injectable storage adapter for offline Node/Vitest tests).
  - Stores `AppSettings` and `LocalSecrets` (Gemini key, OpenAI-compatible key, Brave/Tavily key, GitHub PAT, local OAuth token, cached E2EE key material) validated via Zod on read/write.
  - Exposes `clearAllSecrets()` and `clearAllLocalData()`.

#### Acceptance criteria
- [ ] Dexie DB CRUD operations work cleanly for analyses, chat sessions, messages, soft deletes, and dirty sync tracking (tested offline via `fake-indexeddb`).
- [ ] `localSearch` finds matches across repo names, analysis sections, renamed chat titles, and chat message text, ignoring soft-deleted items.
- [ ] `settingsStore` validates settings & secrets with Zod and never mixes secrets into `AppSettings` or `syncState`.
- [ ] `replaceMessagesFrom` supports chat edit-and-retry cleanly inside a Dexie transaction.

#### Dependencies
Blocked by: #2
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly.
- Offline Vitest tests (using `fake-indexeddb` + in-memory storage adapter) cover all CRUD operations, commit-SHA lookup, rename, soft-delete propagation to `syncState`, local search ranking, and Zod validation of corrupted storage values.

#### Out of scope
- E2EE encryption or network sync (Issues #17, #20).
- Settings or Library UI components (Issues #12, #16).

---

### Issue #9: `[UI]: Build side panel shell, repo header, rate-limit status & analysis runner state`
**Labels:** `area:ui`, `area:extension`, `type:feature`, `priority:high`, `phase:2-core`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Create the core Side Panel shell that reacts automatically to the user's active GitHub tab, clearly surfaces auth/rate-limit state (zero silent surprises), runs/cancels the 2-pass repo analysis with live progress steps, and caches results in Dexie.

#### Description & scope
Implement in `apps/extension/entrypoints/sidepanel/`:
- **App Shell & Top Navigation (`App.tsx`, `components/TopNav.tsx`):**
  - Clean, developer-focused Tailwind layout (dark + light mode support via system/settings).
  - Primary navigation between: **Analysis**, **Chat** *(placeholder wired in #15)*, **Copy Prompt** *(placeholder wired in #11)*, **Library** *(placeholder wired in #16)*, and **Settings** *(placeholder wired in #12)*.
- **Active Repo Header (`components/RepoHeader.tsx`):**
  - Subscribes to active tab context (`#4`). Shows a helpful empty state when not on a GitHub repository page (with quick links to previously analyzed repos).
  - Displays `owner/repo`, active branch, cached `commitSha` badge (and **"Repo updated — Re-analyze"** indicator when live HEAD differs from cached analysis), plus **Analyze** / **Re-analyze** / **Cancel** buttons.
- **Transparent Rate-Limit & Auth Status Banner (`components/StatusBanner.tsx`):**
  - Displays subtle remaining GitHub API calls whenever remaining `< 15` (and clear inline callout with exact reset time + 1-click **Sign in / Add Token** action if `GITHUB_RATE_LIMIT` or `GITHUB_ORG_SSO_REQUIRED` occurs).
- **Analysis Runner Hook/Service (`hooks/useRepoAnalysis.ts`, `components/FilesReadDrawer.tsx`):**
  - Connects `GitHubClient` + `createLLMProvider` + `orchestrator` + Dexie cache (UI components call this service hook, never raw `fetch`).
  - Streams live stage indicators (`Mapping tree…` → `Selecting key files…` → `Reading 14 files…` → `Synthesizing…`).
  - **Transparent Sources ("Files Read" drawer):** Shows exact files read during analysis, lets user toggle/add files from the filtered tree, and click **Re-run with selected files**.

#### Acceptance criteria
- [ ] Switching GitHub tabs updates the Repo Header automatically and loads any cached Dexie analysis for `owner/repo` immediately.
- [ ] Clicking **Analyze** runs the orchestrator with live progress stages, supports **Cancel** (`AbortController`), and persists the completed analysis to Dexie.
- [ ] Low GitHub rate limit (`< 15`), exhausted rate limit (`403`), and org SAML SSO errors render clear, actionable inline banners (no cryptic stack traces or silent failures).
- [ ] "Files Read" drawer lists all analyzed files and supports re-running with a customized file subset.
- [ ] Zero raw `fetch` calls inside `entrypoints/sidepanel/` components.

#### Dependencies
Blocked by: #3, #4, #7, #8
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly (including `wxt build`).
- Vitest + React Testing Library tests verify: non-GitHub empty state, cached analysis load, live analysis progress + cancel, low/exhausted rate-limit banner rendering, and Files Read re-run trigger.

#### Out of scope
- The 4 rich Analysis tab views and Mermaid SVG renderer (Issue #10).
- Full Copy Prompt, Settings, Chat, and Library views (Issues #11, #12, #15, #16).

---

### Issue #10: `[UI]: Build 4 analysis views, verified clickable file links & interactive Mermaid viewer`
**Labels:** `area:ui`, `type:feature`, `priority:high`, `phase:2-core`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Deliver the flagship study views of `repo-explorer`: clean, scannable breakdowns across all 4 tabs, interactive Mermaid architecture diagrams that never break into ugly error boxes, and verified clickable file links that jump your active GitHub tab directly to the code.

#### Description & scope
Implement inside `apps/extension/entrypoints/sidepanel/components/analysis/`:
- **`AnalysisTabs.tsx`**: 4 clean sub-tabs matching the structured breakdown:
  1. **Overview & Stack** (project summary, stack badges, rationale)
  2. **Architecture & Data Flow** (component breakdown + embedded `MermaidViewer`)
  3. **Study Guide** (notable coding/backend patterns + ordered *"Read These Files First"* checklist/cards with clickable links)
  4. **Contributor Quickstart** (setup/test commands with copy-code buttons, `CONTRIBUTING.md` highlights, good starting files)
- **`VerifiedMarkdown.tsx`**:
  - Renders Markdown (`react-markdown` + `remark-gfm`) with clean syntax-highlighted code blocks + 1-click Copy buttons.
  - Custom link/code renderer that checks cited file paths against the analysis's verified path set and wires verified links to `NAVIGATE_TO_FILE` (navigating the active GitHub tab straight to that file/line). Unverified paths render as plain code, never broken links.
- **`MermaidViewer.tsx`**:
  - Renders Mermaid diagrams locally via `mermaid` (`securityLevel: 'strict'`) into SVG.
  - Interactive controls: **Zoom In / Zoom Out / Reset**, **Expand fullscreen modal** (inside side panel), **Copy Mermaid source**, and **Download SVG**.
  - **Graceful fallback:** If Mermaid throws a render error despite validation, cleanly displays an inline notice + the copyable raw Mermaid source code instead of a broken Mermaid error SVG.

#### Acceptance criteria
- [ ] All 4 tabs render cleanly for both streaming partial results and completed cached analyses.
- [ ] Verified file links dispatch `NAVIGATE_TO_FILE` with the exact repo, branch/SHA, path, and optional line number; hallucinated paths are never rendered as clickable GitHub links.
- [ ] `MermaidViewer` renders valid Mermaid diagrams with `securityLevel: 'strict'`, supports zoom/copy, and falls back cleanly on malformed diagram syntax.
- [ ] Code blocks include syntax highlighting and a working 1-click Copy button.

#### Dependencies
Blocked by: #9
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly (including `wxt build`).
- Vitest + React Testing Library tests verify all 4 tabs, verified vs. unverified link behavior, `NAVIGATE_TO_FILE` dispatch, and `MermaidViewer` happy-path + syntax-error fallback rendering.

#### Out of scope
- Chat UI (Issue #15).
- Copy Packaged Repo Prompt UI (Issue #11).

---

### Issue #11: `[UI]: Build 1-click "Copy Packaged Repo Prompt" view`
**Labels:** `area:ui`, `type:feature`, `priority:high`, `phase:2-core`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Make "Copy Packaged Repo Prompt" a first-class, zero-API-key workflow so users can curate a repo's highest-signal files and copy an expert prompt in one click to paste into Google AI Pro (Gemini web), Claude, or ChatGPT anytime.

#### Description & scope
Implement in `apps/extension/entrypoints/sidepanel/components/prompt/`:
- **`CopyPromptView.tsx`**:
  - Connects to the active repo's filtered file tree (`#3`, `#5`)—works completely without any LLM API key configured (uses `heuristicSelector` automatically, or pre-selects files from an existing cached analysis if available).
  - **Preset selector:** *Architecture Breakdown*, *Study Patterns & Reading Guide*, *Contributor Onboarding*.
  - **Included files preview & controls:** Lists selected files with estimated per-file token badges, checkboxes to toggle files on/off, and an input to add another file from the filtered repo tree.
  - **Live token counter & budget selector** (e.g. `32k` / `64k` / `100k` target budget) with clear truncation indicator if any large file was trimmed.
  - **1-click "Copy Packaged Prompt"** button (copies via `navigator.clipboard.writeText`, shows crisp *"Copied (~18,400 tokens) — paste into Gemini, Claude, or ChatGPT"* confirmation) plus an optional collapsible preview of the prompt header.

#### Acceptance criteria
- [ ] Works end-to-end with zero LLM API keys configured (using `heuristicSelector` + `promptPackager`).
- [ ] Switching presets or toggling files updates the estimated token count live.
- [ ] Clicking **Copy Packaged Prompt** fetches any not-yet-loaded selected files, packages them within budget, copies to clipboard, and shows clear success or error feedback.
- [ ] Surfaces clear inline GitHub rate-limit/auth messages if GitHub fetching fails.

#### Dependencies
Blocked by: #5, #9
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly.
- Vitest + React Testing Library tests verify preset switching, file toggling, live token estimate recalculation, clipboard copy call with expected packaged prompt content, and error state handling.

#### Out of scope
- External web-chat DOM injection or scraping (explicitly out of scope per `IMPLEMENTATION_PLAN.md`).

---

### Issue #12: `[UI]: Build Guided Settings, live "Test Connection" & Guest vs. Sign-In onboarding`
**Labels:** `area:ui`, `area:extension`, `type:feature`, `priority:high`, `phase:2-core`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Usability is a core differentiator: developers shouldn't have to guess how to create a read-only Fine-Grained GitHub PAT or a free Google AI Studio key, nor wonder why signing in matters. Guided step-by-step micro-guides, direct deep-links, live connection checks, and a clear Guest vs. Sign-In summary make setup effortless.

#### Description & scope
Implement in `apps/extension/entrypoints/sidepanel/components/settings/`:
- **`OnboardingCard.tsx`** (non-blocking first-run banner/card, dismissible & reopenable from Settings):
  - Clearly compares **Guest Mode** (zero login, local-only, GitHub's 60 req/hr public cap, BYOK or Copy Prompt) vs. **Sign in with GitHub (`read:user` — zero write access)** (5,000 req/hr + full-text code search on public repos, built-in free daily AI & web search quota, optional E2EE multi-machine sync).
  - Direct CTAs: **Continue as Guest**, **Configure BYOK Key**, or **Sign in with GitHub** *(wired to OAuth in #20, clearly labeled "Coming soon / Connect backend" if backend URL is unconfigured)*.
- **`SettingsView.tsx`**:
  - **LLM Provider section:** Select mode (`Gemini (Free Tier / BYOK)`, `OpenAI-Compatible` with quick presets for GitHub Models / Groq / OpenRouter / Ollama / OpenAI, or `Built-in Free Default` when signed in), model picker, masked API key input, expandable **numbered micro-guide + direct deep-link** (e.g., `https://aistudio.google.com/apikey`), and live **"Test Connection"** button.
  - **GitHub Access section:** Explains clearly that public repos get 5,000 req/hr when signed in, and a **Fine-Grained PAT (`Contents: Read-only`)** is only needed for private/org repos (or 5,000 req/hr without signing in). Includes expandable **4-step numbered micro-guide** + direct link to `https://github.com/settings/personal-access-tokens/new` + live **"Test Connection"** showing detected rate limit (`e.g., Connected — 4,992 / 5,000 req/hr remaining`) and clear org SSO troubleshooting hints.
  - **Web Search section (Optional):** Select mode (`Disabled`, `Brave Search`, `Tavily`, or `Built-in Default`), masked key input, deep-linked setup guide, and live **"Test Connection"** button.
  - **Local Data section:** Show local IndexedDB usage summary + **Clear local cache / keys** with confirmation dialog.
  - **Account & Sync placeholder slot:** Clean section ready for Issue #20 to mount E2EE Sync controls.

#### Acceptance criteria
- [ ] All credential inputs are masked by default with a show/hide toggle and persist strictly via `settingsStore` (`LocalSecretsSchema`).
- [ ] Every credential section (Gemini, OpenAI-compatible, GitHub PAT, Brave/Tavily) renders an expandable step-by-step micro-guide with direct external links (`rel="noopener noreferrer"`).
- [ ] Every **"Test Connection"** button runs the real adapter/client validation and renders crisp pass feedback (with rate limit where applicable) or actionable failure feedback.
- [ ] Onboarding card clearly communicates Guest vs. Sign-In (`read:user`, zero repo write access) benefits without blocking immediate local usage.

#### Dependencies
Blocked by: #3, #6, #8, #9, #13
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly.
- Vitest + React Testing Library tests verify: saving/loading settings & masked secrets, provider mode switching, expandable micro-guides + deep-link URLs, "Test Connection" success & error states for LLM/GitHub/Search, and dismissing onboarding card.

#### Out of scope
- GitHub OAuth sign-in callback execution and E2EE passphrase/sync controls (Issue #20).
- Managed free-tier quota display (Issue #22).

---

## Phase 3 — Natural Tool-Calling AI Chat & Web Search

---

### Issue #13: `[AI]: Implement provider-agnostic web search adapters (Brave & Tavily)`
**Labels:** `area:ai`, `area:shared`, `type:feature`, `phase:3-chat`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Give the chat agent optional web search (for checking recent framework docs, breaking changes, or dependency health) without tying the extension to any single LLM vendor or framework like Google ADK.

#### Description & scope
Implement `SearchProvider` (from `@repo-explorer/shared`) in `packages/shared/src/search/`:
- **`braveAdapter.ts`**: Calls Brave Web Search API (`X-Subscription-Token`), normalizes top N results (default 5) to `{ title, url, snippet, publishedDate? }`, enforces timeout + `AbortSignal`, and maps `401`/`429` cleanly.
- **`tavilyAdapter.ts`**: Calls Tavily `/search` API (`search_depth: "basic"`), normalizes top N results to the exact same shape, enforces timeout + `AbortSignal`, and maps `401`/`429` cleanly.
- **`registry.ts`**: Factory `createSearchProvider(config, secrets)` returning `SearchProvider | null` (returns `null` gracefully when mode is `'disabled'` or no key is set).
- Injectable `fetch` parameter for 100% offline deterministic testing.

#### Acceptance criteria
- [ ] Both Brave and Tavily adapters return identically normalized `SearchResult[]` shapes and implement `testConnection()`.
- [ ] Empty queries are rejected cleanly before making a network call; results cap snippet length so search results cannot blow LLM context budgets.
- [ ] `401`, `429`, network failures, and timeouts return typed `SEARCH_ERROR` objects without leaking API keys.
- [ ] Works in pure `packages/shared` (zero browser/Worker-only imports).

#### Dependencies
Blocked by: #2
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly.
- Offline Vitest tests cover Brave + Tavily happy paths, snippet truncation, `401`/`429`/timeout errors, `testConnection`, and `createSearchProvider` disabled behavior.

#### Out of scope
- `ManagedProxySearchProvider` (Issue #22).
- Wiring search into the chat tool loop (Issue #14).

---

### Issue #14: `[AI]: Build grounded multi-step chat agent engine (bounded tools + tab context)`
**Labels:** `area:ai`, `area:shared`, `type:feature`, `priority:high`, `phase:3-chat`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Make the side-panel chat feel genuinely natural, smart, and trustworthy—like ChatGPT/Claude with live repository superpowers—by combining a balanced system prompt, automatic active-tab awareness, bounded multi-step tool calling, and honest (never silent) handling when full-text code search requires authentication.

#### Description & scope
Implement in `packages/shared/src/chat/`:
- **`systemPrompt.ts`**:
  - Balanced prompt explicitly instructing the model:
    - **Repository facts:** Always ground claims about *this repo* in actual files read via tools; never invent file paths, symbols, or behavior.
    - **General engineering knowledge:** Freely teach software architecture, design patterns, tradeoffs, and comparisons with other ecosystems.
    - **Honest limitations:** If a tool reports that full-text code search is locked because the user is unauthenticated, clearly state that limitation rather than pretending the full repo was searched.
  - Injects repo metadata, cached analysis overview summary (if available), pruned tree, and the active GitHub tab snapshot (`url`, `branch`, `filePath`, `pageType`, `selectedText`).
- **`tools.ts`**:
  - Standard JSON tool definitions + executors:
    - `read_file({ path, startLine?, endLine? })` — reads via `GitHubClient` (sanitized & line-sliced within token budget).
    - `list_dir({ path })` — lists children directly from the repo's filtered Git Tree (0 extra API calls!).
    - `search_code({ query })` — calls `GitHubClient.searchCode`; if `GITHUB_AUTH_REQUIRED`, **does NOT silently degrade**: performs a clearly labeled filename-only match on the Git Tree AND returns `{ degraded: true, reason: 'GITHUB_AUTH_REQUIRED', matches }` AND emits a structured `warning` event (`GITHUB_CODE_SEARCH_LOCKED`) so the UI renders an explicit 1-click sign-in/token callout.
    - `web_search({ query })` — only registered in tool definitions when a `SearchProvider` is configured/active.
- **`historyCompactor.ts`**:
  - Keeps recent turns verbatim and compacts older turns cleanly once estimated history tokens exceed a configurable threshold.
- **`agentLoop.ts`**:
  - Bounded multi-step loop (`maxSteps = 6` default, configurable):
    - Streams events via an `AsyncIterable<ChatStreamEvent>`: `tool_start`, `tool_end`, `warning`, `text_delta`, `done`, `error`.
    - Supports `AbortSignal` cancellation mid-tool or mid-stream.
    - Runs `pathVerifier` on final response links so cited file paths are verified against the real tree.

#### Acceptance criteria
- [ ] Multi-step tool chaining works (e.g., `search_code` → `read_file` → streamed final answer) and stops cleanly at `maxSteps` with a helpful wrap-up response instead of looping infinitely.
- [ ] Active tab context (current file path + highlighted selection) is cleanly injected so prompts like *"explain this"* resolve to the viewed file.
- [ ] Unauthenticated `search_code` emits an explicit `GITHUB_CODE_SEARCH_LOCKED` warning event AND informs the LLM of the limitation (zero silent quality degradation).
- [ ] `web_search` tool is exposed only when a `SearchProvider` is present and executes identically across Gemini and OpenAI-compatible adapters.
- [ ] Long conversation histories compact cleanly without losing the system prompt or most recent turns.

#### Dependencies
Blocked by: #6, #13
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly.
- Offline Vitest tests against `fixtures/sample-repo/` cover: direct answer (0 tools), multi-step tool loop (2–3 tool calls), `maxSteps` cap enforcement, unauthenticated `search_code` explicit warning emission, `web_search` tool invocation & omission when disabled, history compaction, and `AbortSignal` cancellation.

#### Out of scope
- Chat React UI components (Issue #15).
- Persisting chat threads to Dexie (handled via `#8`, wired in `#15`/`#16`).

---

### Issue #15: `[UI]: Build natural AI chat view (streaming, tool steps, inline callouts)`
**Labels:** `area:ui`, `type:feature`, `priority:high`, `phase:3-chat`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Give developers a fluid, first-class side-panel chat interface that streams tokens immediately, shows live tool activity (`Reading src/services/auth.ts…`), understands the file currently open on GitHub, and surfaces clear inline actions whenever a fixable limit (like unauthenticated code search) occurs.

#### Description & scope
Implement in `apps/extension/entrypoints/sidepanel/components/chat/`:
- **`useRepoChat.ts`**: Service hook connecting active repo + active tab snapshot + `agentLoop` (`#14`) + Dexie chat persistence (`#8`). Supports streaming updates, cancel (`AbortController`), edit-and-retry of any previous user message (truncating subsequent turns via `replaceMessagesFrom` and re-running), and automatic session title generation from the first user message.
- **`ChatView.tsx` & `MessageBubble.tsx`**:
  - Renders streaming Markdown via `VerifiedMarkdown` (`#10`) with syntax highlighting, copy buttons, and clickable verified file links that jump the active GitHub tab straight to that code.
  - **Live Tool Step Chips:** Subtle collapsible activity strip during/after a turn (`Read src/services/auth.ts`, `Searched "validateToken"`, `Searched web: "Hono middleware"`).
  - **Context-Aware Quick Actions:** When viewing a file/PR on GitHub, shows a 1-click **"Explain current file in context"** chip (plus starter study prompts on an empty thread like *"Walk me through a request end-to-end"* or *"What design patterns stand out here?"*).
  - **Explicit Inline Callouts (No Silent Degradation):** If `GITHUB_CODE_SEARCH_LOCKED`, `GITHUB_RATE_LIMIT`, or quota warnings fire during a turn, renders a crisp inline callout right under the message with a 1-click button to open Settings / Sign in with GitHub.
  - **Controls:** Auto-resizing composer (`Enter` to send, `Shift+Enter` newline), **Stop generating** button while streaming, **Edit & Retry** + **Copy** actions on messages, and an optional **Web Search** quick toggle (shows tooltip if unconfigured).

#### Acceptance criteria
- [ ] Messages stream token-by-token, persist to Dexie, and reload cleanly after reopening the side panel.
- [ ] Active GitHub tab context (`filePath`, selection) is displayed subtly above the composer (*"Viewing `src/services/auth.ts`"*) and sent with the turn.
- [ ] Live tool-call progress chips appear as tools execute and remain inspectable in a compact collapsed trace afterward.
- [ ] **Stop generating** aborts the active stream cleanly without losing partial text; **Edit & Retry** updates the message, clears downstream turns, and regenerates.
- [ ] `GITHUB_CODE_SEARCH_LOCKED` warning renders a visible inline callout with a direct 1-click fix CTA (never hidden).

#### Dependencies
Blocked by: #9, #10, #14
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly (including `wxt build`).
- Vitest + React Testing Library tests verify: streaming message render, tool-step chips, "Explain current file" chip injection, Stop button abort, Edit & Retry flow, and explicit inline callout on `GITHUB_CODE_SEARCH_LOCKED`.

#### Out of scope
- Multi-thread sidebar switcher, rename/delete UI, and global local library search (Issue #16).

---

### Issue #16: `[UI]: Build chat thread management & instant local library search`
**Labels:** `area:ui`, `area:extension`, `type:feature`, `phase:3-chat`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Let users effortlessly juggle multiple study threads per repo (rename, switch, start fresh, delete) and instantly search across every repository breakdown and chat conversation stored locally in IndexedDB—even offline and with E2EE enabled.

#### Description & scope
Implement in `apps/extension/entrypoints/sidepanel/components/`:
- **`chat/ThreadBar.tsx`**:
  - Compact header above `ChatView` showing the active thread title, a dropdown/drawer listing all threads for the current repo, **New Thread** button, inline **Rename Thread**, and **Delete Thread** (with confirmation, invoking Dexie soft delete).
- **`library/LibraryView.tsx`**:
  - **Instant Search bar** (debounced ~100ms, powered by `localSearch.ts` from `#8`) searching across all analyzed repos, analysis breakdowns, chat titles, and chat messages locally in IndexedDB.
  - Filter pills: **All**, **Repos**, **Chats**.
  - Displays matching snippets with highlighted query terms; clicking a repo opens its cached analysis (even if not currently on that GitHub tab, with a 1-click link to open on GitHub), and clicking a chat opens that exact thread directly.
  - Shows clean empty states when no repos have been analyzed yet or no matches are found.

#### Acceptance criteria
- [ ] Users can create, switch between, rename, and delete multiple chat threads per repository; changes persist in Dexie and mark `syncState` dirty.
- [ ] Library search returns instant client-side matches across repo names, analysis content, renamed chat titles, and chat messages, excluding soft-deleted items.
- [ ] Clicking any search result navigates smoothly to that repo's analysis or exact chat thread.

#### Dependencies
Blocked by: #8, #15
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly.
- Vitest + React Testing Library tests verify: creating/switching/renaming/deleting threads, instant local search filtering across repos & chats, soft-deleted exclusion, and result navigation.

#### Out of scope
- Cloud sync status badges or remote push/pull triggers (Issue #20).

---

## Phase 4 — Cloud Backend, Zero-Knowledge E2EE Sync & Built-In Default Quotas

---

### Issue #17: `[Security]: Implement client-side E2EE Web Crypto module (PBKDF2 + AES-256-GCM)`
**Labels:** `area:shared`, `area:security`, `type:feature`, `priority:high`, `phase:4-cloud`, `agent:ready` *(No `agent:auto-merge` — cryptography)*

#### Goal & why it matters
Deliver auditable, zero-knowledge client-side encryption using browser-standard Web Crypto (`crypto.subtle`) so synced repo analyses and chat histories are mathematically unreadable by the server or database administrator.

#### Description & scope
Implement pure Web Crypto helpers in `packages/shared/src/crypto/` (zero third-party crypto packages; runs identically in Node 22 and Chrome):
- **`keyDerivation.ts`**:
  - `generateSalt()` (16 random bytes via `crypto.getRandomValues`).
  - `deriveKeyFromPassphrase(passphrase, salt, iterations = 310_000)` using `PBKDF2` + `SHA-256` producing an `AES-GCM` 256-bit `CryptoKey`.
  - `exportKeyBase64(key)` / `importKeyBase64(rawKeyB64)` for caching derived key material locally in `chrome.storage.local` on an unlocked machine (never transmitted).
- **`recoveryKey.ts`**:
  - Encodes/decodes a human-readable, checksummed Recovery Key (e.g. grouped Base32 blocks `XXXX-XXXX-...`) representing the derived key or backup key so users can recover access on a new machine cleanly.
- **`envelope.ts`**:
  - `encryptJson(data, key, saltB64, keyVersion = 1)` → `EncryptedEnvelope` using a fresh 96-bit random IV per encryption (`AES-256-GCM`).
  - `decryptJson(envelope, key, schema)` → decrypts, parses JSON, and validates with Zod; throws typed `E2EE_INVALID_PASSPHRASE` on GCM authentication tag failure (wrong key or tampered ciphertext).
  - `createVaultCheck(key, saltB64)` & `verifyVaultCheck(envelope, key)` encrypting/verifying the fixed sentinel `{ v: 1, check: "repo-explorer-e2ee-ok" }` so a new machine immediately verifies a user's passphrase before syncing.

#### Acceptance criteria
- [ ] Every `encryptJson` call generates a unique 96-bit random IV (encrypting identical plaintext twice yields distinct ciphertexts).
- [ ] Decryption fails with typed `E2EE_INVALID_PASSPHRASE` if the passphrase is wrong, the ciphertext is modified by 1 bit, or the IV is tampered with.
- [ ] `verifyVaultCheck` returns `true` for the right passphrase/recovery key and `false` for an incorrect one.
- [ ] Recovery key round-trips losslessly and rejects malformed/bad-checksum keys cleanly.
- [ ] Uses only standard `globalThis.crypto.subtle` (works identically in Node 22 Vitest and Chrome).

#### Dependencies
Blocked by: #2
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly.
- Offline Vitest suite verifies: round-trip encryption/decryption (including large Unicode JSON), unique IVs per call, bit-flip tamper rejection, wrong-passphrase rejection, `vault_check` verification, and recovery key encode/decode/invalid-checksum handling.

#### Out of scope
- Network sync endpoints or Chrome storage integration (Issues #19, #20).

---

### Issue #18: `[Backend]: Cloud API foundation — Drizzle D1 schema, GitHub OAuth (read:user) & JWT auth`
**Labels:** `area:backend`, `area:security`, `type:feature`, `priority:high`, `phase:4-cloud`, `agent:ready` *(No `agent:auto-merge` — auth & DB schema)*

#### Goal & why it matters
Stand up the thin, portable Hono + Drizzle + Cloudflare D1 backend foundation supporting opt-in GitHub sign-in (strictly minimal `read:user` scope—never write access to repos), stateless JWT sessions, and 1-click full account/data deletion.

#### Description & scope
Implement in `apps/api/`:
- **`src/db/schema.ts` & `drizzle/` migrations** (Drizzle ORM SQLite/D1):
  - `users`: `id` (UUID PK), `githubId` (unique text), `githubLogin` (text), `createdAt`, `updatedAt`.
  - `syncItems`: `userId`, `entityType` (`'analysis' | 'chat_session' | 'vault_check'`), `entityId`, `ciphertextB64`, `ivB64`, `saltB64`, `keyVersion`, `updatedAt` (integer ms), `deletedAt` (nullable integer ms); composite PK `(userId, entityType, entityId)` + index on `(userId, updatedAt)`.
  - `quotaUsage`: `userId`, `usageDate` (`YYYY-MM-DD`), `analysesCount`, `chatTurnsCount`, `searchCount`, `tokensUsed`; composite PK `(userId, usageDate)`.
  - `globalQuota`: `usageMonth` (`YYYY-MM` PK), `totalLlmRequests`, `totalSearchRequests`, `totalTokens`.
- **`src/middleware/auth.ts` & `src/middleware/errorHandler.ts`**:
  - `jose` HS256 JWT sign/verify helper (`createSessionToken`, `requireAuth` middleware attaching `userId` + `githubLogin`).
  - Strict CORS middleware (allows configured extension origin(s)) and structured JSON error handler using `AppErrorCodeSchema`.
  - **Zero secret/token logging** anywhere.
- **`src/routes/auth.ts`**:
  - `GET /auth/github/start` — builds GitHub OAuth authorize URL with strictly minimal `scope=read:user` and CSRF `state` parameter (signed/verified).
  - `POST /auth/github/exchange` — exchanges OAuth `code` + verified `state` with GitHub (injectable `fetch` for offline tests), fetches GitHub user profile, upserts `users` row in D1, issues app JWT, and returns `{ token: appJwt, githubAccessToken, user }` so Chrome can keep the minimal `read:user` token locally for 5,000 req/hr public-repo access—**the backend NEVER stores `githubAccessToken` in D1**.
  - `GET /api/me` (authenticated) — returns `{ id, githubLogin, createdAt }`.
  - `DELETE /api/account` (authenticated) — atomically deletes all `syncItems`, `quotaUsage`, and the `users` row for the authenticated user (1-click "Delete all synced data & account").

#### Acceptance criteria
- [ ] Drizzle schema generates clean SQL migrations runnable against local Cloudflare D1 / SQLite.
- [ ] GitHub OAuth requests strictly `scope=read:user` (never `repo`) and verifies CSRF `state`.
- [ ] Backend never persists `githubAccessToken` in D1 and never logs JWTs, OAuth codes, or tokens.
- [ ] `requireAuth` rejects missing, expired, or invalid-signature JWTs with HTTP `401`.
- [ ] `DELETE /api/account` removes all user rows across `syncItems`, `quotaUsage`, and `users`.

#### Dependencies
Blocked by: #2
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly (including Worker dry-run bundle).
- Offline Vitest integration tests against a local SQLite/D1 test database verify: migration application, OAuth exchange happy path + invalid state rejection, JWT auth guard (`401` on invalid/expired), `GET /api/me`, and cascading `DELETE /api/account`.

#### Out of scope
- Sync push/pull routes (Issue #19).
- LLM/search proxy routes (Issue #21).

---

### Issue #19: `[Backend]: Implement encrypted delta sync API endpoints (GET /api/sync, POST /api/sync/push)`
**Labels:** `area:backend`, `area:security`, `type:feature`, `priority:high`, `phase:4-cloud`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Provide fast, user-isolated encrypted delta sync endpoints so multiple machines (home + work laptops) stay seamlessly synchronized while the server stores strictly opaque E2EE ciphertext blobs.

#### Description & scope
Implement in `apps/api/src/routes/sync.ts` (all routes protected by `requireAuth`):
- **`GET /api/sync?since=<epochMs>&limit=<n>`**:
  - Returns encrypted `sync_items` belonging strictly to `auth.userId` with `updated_at > since`, ordered ascending by `updated_at` with pagination cursor (`nextSince`, `hasMore`) plus the user's `vault_check` record if present.
  - Enforces strict per-user isolation (`WHERE user_id = ?`).
- **`POST /api/sync/push`**:
  - Validates request body with `SyncPushRequestSchema` (bounded batch size, e.g., max 50 items per request, max item payload size e.g. 512 KB to prevent abuse).
  - For each pushed item:
    - Applies deterministic **Last-Write-Wins (LWW)** based on `updatedAt`:
      - If no existing row or incoming `updatedAt >= existing.updatedAt`, upserts the encrypted envelope (`ciphertextB64`, `ivB64`, `saltB64`, `keyVersion`, `updatedAt`, `deletedAt`).
      - If an existing server row has a strictly newer `updatedAt`, does NOT overwrite it and returns the newer server row in `conflicts[]` so the client can reconcile cleanly without silent data loss.
  - Returns `{ acceptedIds[], conflicts[], serverTime }`.
- **`DELETE /api/sync/data`**:
  - Deletes all `sync_items` for `auth.userId` while keeping the user account intact (supports 1-click "Delete all synced cloud data" without deleting login).

#### Acceptance criteria
- [ ] All sync endpoints validate inputs via `@repo-explorer/shared` Zod schemas and enforce strict `user_id` isolation (User A can never read, overwrite, or delete User B's items).
- [ ] Delta pull (`since`) returns only records updated after `since` plus pagination when exceeding `limit`.
- [ ] Push applies LWW cleanly and returns newer server versions in `conflicts[]` instead of silently clobbering them.
- [ ] Oversized batches or oversized individual ciphertext payloads return HTTP `413` / `400` cleanly.
- [ ] Soft deletions (`deletedAt`) persist and propagate via `GET /api/sync`.

#### Dependencies
Blocked by: #18
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly.
- Offline Vitest integration tests against local D1/SQLite cover: push + delta pull round-trip, pagination, LWW conflict detection, soft-delete propagation, cross-user isolation (User A vs. User B), payload size limits, and `DELETE /api/sync/data`.

#### Out of scope
- Client-side sync engine and UI (Issue #20).

---

### Issue #20: `[Extension]: Build E2EE sync engine, GitHub OAuth sign-in & opt-in Sync UI`
**Labels:** `area:extension`, `area:ui`, `area:security`, `type:feature`, `priority:high`, `phase:4-cloud`, `agent:ready` *(No `agent:auto-merge` — E2EE & auth UX)*

#### Goal & why it matters
Complete true cross-machine sync across home and multiple work laptops: users can opt in via GitHub OAuth (`read:user`), set their one-time Sync Passphrase (with a copyable Recovery Key), and watch repo analyses and chats stay synced automatically across every browser while remaining unreadable to the server.

#### Description & scope
Implement across `apps/extension/src/sync/` and `apps/extension/entrypoints/sidepanel/components/settings/`:
- **`src/sync/authClient.ts`**:
  - Launches GitHub OAuth flow via `chrome.identity.launchWebAuthFlow` (against backend `/auth/github/start` + `/auth/github/exchange`).
  - Stores app JWT and local-only `read:user` GitHub token in `settingsStore` (`LocalSecretsSchema`); handles Sign Out cleanly (clears tokens + cached E2EE key material).
- **`src/sync/syncEngine.ts`**:
  - **Setup / Unlock Flow:**
    - First-time Sync setup: derives `AES-256-GCM` key from user's Sync Passphrase, creates & pushes `vault_check`, caches derived key locally in `chrome.storage.local` (so user never re-types on this machine), and returns formatted Recovery Key for user to save.
    - New-machine unlock: pulls `vault_check`, verifies entered passphrase (or pasted Recovery Key) via `verifyVaultCheck` before pulling/decrypting any records; surfaces clear error if wrong passphrase.
  - **Delta Push/Pull:**
    - Encrypts dirty Dexie `analyses` and `chatSessions` (bundling each session's messages in the encrypted session envelope) and pushes via `POST /api/sync/push`.
    - Pulls `GET /api/sync?since=...`, decrypts locally into Dexie (applying soft deletes), updates `lastPulledAt`, and handles offline/network retries cleanly without blocking local UI.
  - Triggered on side-panel open, debounced after local writes, and manually via **Sync Now**.
- **`SyncSettingsSection.tsx` & `SyncStatusPill.tsx`** (mounted inside Settings `#12` and Repo Header `#9`):
  - Opt-in toggle with plain-English **Privacy & Passphrase Notice** explaining zero-knowledge E2EE, that forgotten passphrases cannot be reset by the server, and showing the copyable Recovery Key upon setup.
  - Subtle header sync indicator (`Local only` | `Synced` | `Syncing…` | `Unlock Sync` | `Sync Error`).
  - **1-click "Delete all synced cloud data"** button (calls `DELETE /api/sync/data` with confirmation) and **Sign Out** button.

#### Acceptance criteria
- [ ] Sync is strictly opt-in; users who never enable it remain 100% local with zero sync network calls.
- [ ] First-time setup encrypts & uploads `vault_check`, displays Recovery Key, and caches derived key locally so reopening Chrome does not re-prompt for the passphrase.
- [ ] Entering a wrong passphrase on a second machine fails cleanly at `vault_check` without corrupting local Dexie data.
- [ ] End-to-end offline simulation of **Machine A → Sync API → Machine B** verifies analyses, chats, renames, and soft deletes sync and decrypt identically on Machine B while the server only ever holds ciphertext.
- [ ] Raw API keys, GitHub PATs, and passphrases are NEVER uploaded in sync payloads.

#### Dependencies
Blocked by: #8, #12, #17, #19
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly (including `wxt build`).
- Offline Vitest integration test simulating two independent Dexie instances (Machine A & Machine B) syncing through the real Hono + local SQLite sync routes (verifying ciphertext on server, plaintext equality on Machine B, wrong passphrase rejection, and cloud data deletion).

#### Out of scope
- Managed free-tier LLM/search proxy (Issues #21, #22).

---

### Issue #21: `[Backend]: Implement managed free-tier LLM & search proxy with hard quotas`
**Labels:** `area:backend`, `area:ai`, `area:security`, `type:feature`, `priority:high`, `phase:4-cloud`, `agent:ready` *(No `agent:auto-merge` — billing & abuse guardrails)*

#### Goal & why it matters
Let friends and new users try `repo-explorer` immediately after signing in with GitHub (zero API keys needed) while guaranteeing **zero surprise bills** and blocking bot abuse via strict per-user daily limits and a global monthly kill-switch in D1.

#### Description & scope
Implement in `apps/api/src/routes/proxy.ts` and `apps/api/src/services/quota.ts` (all routes protected by `requireAuth` — zero anonymous proxy access):
- **`quota.ts`**:
  - Configurable limits via Worker env vars with conservative defaults:
    - Per-user daily caps: `DAILY_ANALYSES_LIMIT` (default `5`), `DAILY_CHAT_TURNS_LIMIT` (default `25`), `DAILY_SEARCH_LIMIT` (default `15`).
    - Global monthly kill-switch: `GLOBAL_MONTHLY_LLM_LIMIT` (default `2000`), `GLOBAL_MONTHLY_SEARCH_LIMIT` (default `800`).
  - Atomic D1 check-and-increment helpers returning typed quota errors (`USER_QUOTA_EXHAUSTED` with reset midnight UTC, or `GLOBAL_QUOTA_EXHAUSTED`) BEFORE calling any upstream provider.
- **`GET /api/quota`**: Returns the user's current `QuotaStatus` (used/remaining daily analyses, chat turns, searches, reset time, and whether global quota is active).
- **`POST /api/proxy/llm`**:
  - Validates request payload (request type `'analysis' | 'chat'`, messages, tools, bounded `maxTokens` ceiling so no caller can abuse huge output requests).
  - Checks global monthly cap + user daily cap; rejects with HTTP `429` + typed error code if exceeded.
  - Forwards to configured upstream default model (e.g., Gemini Flash via Worker secret `UPSTREAM_LLM_API_KEY`) and streams SSE bytes straight back to the client (`streamSSE`).
  - **Zero prompt logging:** Never logs or stores prompt contents, repo code, or model responses.
- **`POST /api/proxy/search`**:
  - Validates query, checks global + user daily search caps, forwards to configured upstream search provider (Brave or Tavily via `UPSTREAM_SEARCH_API_KEY`), returns normalized `SearchResult[]`.
  - Never logs search queries.

#### Acceptance criteria
- [ ] Unauthenticated requests to `/api/proxy/*` and `/api/quota` are rejected with HTTP `401`.
- [ ] Exceeding per-user daily limit returns HTTP `429` with `code: "USER_QUOTA_EXHAUSTED"` without calling upstream.
- [ ] Exceeding global monthly kill-switch returns HTTP `429` with `code: "GLOBAL_QUOTA_EXHAUSTED"` without calling upstream—even for a brand-new user.
- [ ] `/api/proxy/llm` streams SSE chunks cleanly and enforces an upper bound on request size / `maxTokens`.
- [ ] Zero prompt text, search queries, or upstream API keys are ever logged or persisted in D1.

#### Dependencies
Blocked by: #6, #13, #18
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly.
- Offline Vitest integration tests (mocked upstream `fetch` + local SQLite/D1) cover: authenticated LLM SSE streaming, authenticated search forwarding, per-user daily cap enforcement (`429`), global monthly kill-switch (`429` blocking new users too), `GET /api/quota`, and `401` on anonymous requests.

#### Out of scope
- Extension-side `ManagedProxy` adapters and quota UI (Issue #22).

---

### Issue #22: `[AI]: Wire extension ManagedProxy adapters, default routing & quota UX`
**Labels:** `area:ai`, `area:ui`, `type:feature`, `phase:4-cloud`, `agent:ready`, `agent:auto-merge`

#### Goal & why it matters
Connect the extension cleanly to the managed free-tier proxy using the exact same `LLMProvider` and `SearchProvider` interfaces—so signed-in users get instant out-of-the-box AI analysis, chat, and web search with clear quota visibility and a smooth fallback to BYOK or Copy Prompt when limits are hit.

#### Description & scope
Implement across `packages/shared/` and `apps/extension/`:
- **`packages/shared/src/llm/managedProxyAdapter.ts`**: Implements `LLMProvider` calling `POST ${apiBaseUrl}/api/proxy/llm` with Bearer JWT, streaming SSE chunks, and translating HTTP `429` (`USER_QUOTA_EXHAUSTED` / `GLOBAL_QUOTA_EXHAUSTED`) into typed errors.
- **`packages/shared/src/search/managedProxyAdapter.ts`**: Implements `SearchProvider` calling `POST ${apiBaseUrl}/api/proxy/search` with Bearer JWT and typed `429` handling.
- **Registry updates:** Wire `'managed_default'` mode in `createLLMProvider` and `createSearchProvider`. When a user signs in with GitHub and has not configured a BYOK key yet, offer/default cleanly to `'managed_default'` with a transparent privacy note (*"Free default calls pass through the repo-explorer proxy unlogged; switch to BYOK anytime for direct browser-to-provider calls"*).
- **Quota UX in Settings & Inline Callouts (`apps/extension/entrypoints/sidepanel/`):**
  - Display compact daily usage bars (`Analyses: 2/5`, `Chat turns: 8/25`, `Web searches: 3/15` today) when using `'managed_default'`.
  - When `USER_QUOTA_EXHAUSTED` or `GLOBAL_QUOTA_EXHAUSTED` occurs, render a clear, friendly inline banner with 1-click buttons to **Add a free Gemini key (30s)** or **Copy Packaged Repo Prompt**.

#### Acceptance criteria
- [ ] `ManagedProxyLLMAdapter` and `ManagedProxySearchAdapter` implement the exact shared interfaces with zero UI/core-engine changes required to swap between Default and BYOK.
- [ ] Quota status renders accurately in Settings when signed in on `'managed_default'`.
- [ ] Both `USER_QUOTA_EXHAUSTED` and `GLOBAL_QUOTA_EXHAUSTED` render actionable inline banners offering BYOK setup and 1-click Copy Packaged Repo Prompt.
- [ ] Clear privacy note explains the difference between Built-in Default (proxied, unlogged) and BYOK (direct from browser).

#### Dependencies
Blocked by: #12, #21
Related: None

#### Verification & proof of work
- `pnpm run verify` passes cleanly.
- Offline Vitest tests cover both managed proxy adapters (streaming, search, `429` error codes, `401` handling) + React Testing Library tests for quota bars and quota-exhausted fallback banners.

#### Out of scope
- Paid billing or Stripe integration.

---

## Phase 5 — End-to-End Verification & Launch Polish

---

### Issue #23: `[QA]: Add Playwright MV3 extension smoke suite, keyboard shortcuts & docs polish`
**Labels:** `area:qa`, `area:ui`, `area:devops`, `type:feature`, `priority:high`, `phase:5-polish`, `agent:ready` *(No `agent:auto-merge` — release readiness)*

#### Goal & why it matters
Prove the entire built Chrome Manifest V3 extension actually works end-to-end in real Chromium (not just JSDOM unit tests), polish daily-driver ergonomics (keyboard shortcuts and edge-case UI states), and provide clear README + self-hosting docs for open-source users.

#### Description & scope
- **Playwright MV3 Extension Smoke Suite (`tests/e2e/`):**
  - Boots headless Chromium with the real built extension (`apps/extension/.output/chrome-mv3`), routing GitHub & LLM endpoints to a tiny local mock HTTP server backed by `fixtures/sample-repo/` (100% offline, deterministic).
  - Verifies end-to-end in a real browser:
    1. Side panel opens and detects the mocked GitHub repo.
    2. Analysis runs, populates all 4 tabs, renders a real Mermaid `<svg>`, and renders verified clickable file links.
    3. 1-click **Copy Packaged Repo Prompt** builds and copies a valid prompt.
    4. Chat sends a prompt, executes a mocked tool call, renders the tool-step chip, streams the response, and persists across side-panel reload.
  - Wired into `pnpm run test:smoke` (and documented in `.agents/skills/verify/SKILL.md`).
- **Ergonomics & Polish:**
  - Keyboard shortcuts inside side panel (`/` focuses Library search, `Cmd/Ctrl+K` switches repo/thread, `Esc` closes drawers/cancels edit).
  - Audit and polish loading skeletons, empty states, and responsive narrow-panel layout (360px–520px Chrome side panel widths).
- **Public Open-Source Documentation (`README.md`):**
  - Clear user guide (installing/loading unpacked in Chrome/Edge/Brave, Guest vs. Sign-In vs. BYOK vs. Private Repo Fine-Grained PAT, E2EE Sync privacy model).
  - Developer & self-hosting guide (local setup with `mise` + `pnpm`, running `pnpm run verify`, deploying `apps/api` to Cloudflare Workers + D1, and exporting D1 SQL backups).

#### Acceptance criteria
- [ ] `pnpm run verify` and `pnpm run test:smoke` both pass 100% offline.
- [ ] Playwright smoke test loads the real built MV3 extension in Chromium and verifies Analysis (including Mermaid `<svg>`), Copy Packaged Prompt, and Chat streaming + persistence.
- [ ] Side panel UI lays out cleanly without horizontal overflow at 360px width.
- [ ] `README.md` documents installation, Guest/Sign-In/PAT/BYOK usage, E2EE verification, local dev, and Cloudflare self-hosting/export clearly.

#### Dependencies
Blocked by: #11, #12, #16, #20, #22
Related: None

#### Verification & proof of work
- Run `pnpm run verify` AND `pnpm run test:smoke`, pasting full Playwright test output and confirming zero console errors during the smoke run.
- Confirm `.agents/skills/verify/SKILL.md` reflects the exact smoke test invocation.

#### Out of scope
- Chrome Web Store submission packaging/screenshots (manual release step).
- Post-v1 backlog items (Firefox port, PR diff review mode, multi-repo comparison).
