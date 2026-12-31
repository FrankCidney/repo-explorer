# `repo-explorer` — General Plan & Project Specification

> **Purpose:** Complete, self-contained product specification, technical architecture, and phased build plan for `repo-explorer`. Designed so any developer or autonomous coding agent can understand the entire system and execute 1-issue-1-PR tasks without needing prior conversation context.
>
> **Companion Docs:**
> - [`AGENTS.md`](../../AGENTS.md) — Concise engineering rules, commands, and module boundaries.
> - [`docs/dev/AUTOPILOT_PLANNING_GUIDE.md`](./AUTOPILOT_PLANNING_GUIDE.md) — Autonomous 1-issue-1-PR execution and review workflow.

---

## 1. Project Summary

`repo-explorer` is a Chromium-first Manifest V3 browser extension (Google Chrome, Edge, Brave, Arc) that docks in the browser's **Side Panel** alongside GitHub and uses AI to break down repositories so developers can quickly learn unfamiliar codebases, study backend/architecture patterns, and onboard as open-source contributors.

- **Local-First & Zero-Friction:** Works out of the box with no account required—all repo analyses and chat threads persist locally in Chrome's IndexedDB.
- **Built to Share:** Designed cleanly for personal daily use across multiple machines (home + multiple work laptops) *and* effortless sharing with other developers or technical PMs.
- **Zero Vendor Lock-In:** Clean TypeScript interfaces decouple core logic from any single LLM vendor (no Google ADK, no LangChain) and any single search or hosting provider.
- **Privacy by Architecture:** Opt-in cloud sync uses **client-side End-to-End Encryption (E2EE)** with a one-time Sync Passphrase per machine so neither the server nor the database administrator can read users' chats or private repo analyses. The repository is intended to be public/open source so anyone can audit the encryption and behavior directly.

---

## 2. Complete Feature Specification (What We Are Building)

### 2.1 Side Panel & Live GitHub Context
- **Native Chrome Side Panel:** Opens cleanly beside `github.com` tabs without fragile heavy DOM injection into GitHub's UI.
- **Automatic Repo & Tab Awareness:** Detects the active tab's `owner/repo`, branch/ref, current file path, open PR/issue page, and any text highlighted by the user.
- **Clickable Verified File Links:** Clicking any cited file path or line reference in an analysis or chat message navigates the active GitHub tab directly to that file/line.
- **Commit-SHA Caching & Freshness:** Analyses are cached locally keyed by `owner/repo@commit_sha` so revisiting a repo is instant and free; shows when the repo's default branch has moved ahead with a 1-click **Re-analyze** action.

### 2.2 Structured Repository Breakdown (4 Core Tabs)
Clicking **Analyze Repository** runs a deterministic 2-pass pipeline and streams a structured breakdown into four focused views:
1. **Overview & Tech Stack:** Plain-English summary of what the project does, core languages/frameworks/libraries detected, and *why* those tools fit the problem.
2. **Architecture & Data Flow:** High-level system architecture, component responsibilities, request/data flow walkthrough, and a rendered interactive **Mermaid diagram** (with zoom, pan/copy Mermaid source, and automatic syntax validation/repair).
3. **Study Guide (Patterns & Reading Path):** Notable coding, backend, and architecture patterns actually present in the codebase (e.g., middleware pipeline, repository pattern, worker queues) plus an ordered **"Read These Files First"** reading path with clickable GitHub links.
4. **Contributor Quickstart:** Local setup commands, test/lint commands, key `CONTRIBUTING.md` rules, repo conventions, and good starting points for a first contribution.

### 2.3 Anti-Gimmick Reliability Guardrails
- **File-Path Verification:** Every file link cited by the AI is validated against the repository's real GitHub file tree before becoming clickable—eliminating hallucinated or dead links.
- **Mermaid Syntax Validation & Repair:** Generated Mermaid blocks are validated before rendering, with an automatic repair/fallback path so users never hit broken error boxes.
- **Transparent Sources Inspector:** Displays the exact list of files the AI read to produce the analysis, with the ability to include/exclude specific files and re-run focused on a subsystem.
- **Safe Path Handling & Token Budgeting:** Noise files (`node_modules`, lockfiles, binaries, minified bundles, build output) are filtered deterministically, and large files are smartly truncated within context budgets instead of failing unpredictably.

### 2.4 1-Click "Copy Packaged Repo Prompt" (First-Class Feature)
- Powered by the same **Repo Context Engine** (tree filtering + high-signal file selection + token budgeting) used for live AI analysis—works even with **zero API keys** configured (using deterministic heuristic selection when no LLM key is set).
- **Prompt Presets:** Users can pick a goal preset before copying: *Architecture Breakdown*, *Study Patterns & Reading Guide*, or *Contributor Onboarding*.
- **Control & Transparency:** Shows included files (with checkboxes to add/remove) and an estimated token count before copying a clean, ready-to-paste prompt to the clipboard—ideal for pasting into external web chats such as consumer **Google AI Pro (Gemini)**, Claude, or ChatGPT.

### 2.5 Natural, Grounded Side-Panel AI Chat
Designed to feel like a real, capable coding assistant rather than a rigid RAG widget:
- **Balanced Reasoning & Grounding:** Strictly grounded on facts about *the current repository* (verifies files via tools, never invents symbols/paths), while freely drawing on general software engineering knowledge to explain concepts, idioms, and architectural tradeoffs.
- **Automatic "What I'm Looking At" Context:** Every turn quietly includes lightweight context about the active GitHub tab (repo, branch, current file/PR/issue, selected snippet) plus a 1-click **"Explain current file in context"** shortcut—no need to paste paths or re-explain what you're viewing.
- **Bounded Multi-Step Tool Calling:** Read-only tools let the model investigate the repo live across multiple steps per turn (capped at e.g. 5–6 steps to keep latency and quota predictable):
  - `read_file(path, startLine?, endLine?)`
  - `list_dir(path)`
  - `search_code(query)`
  - `web_search(query)` *(optional, provider-agnostic—for checking modern library docs, recent breaking changes, or dependency health)*
- **Transparent Progress:** Shows subtle live step indicators (`Reading src/auth/guard.ts…`, `Searching for enqueueJob…`) while tools run.
- **Full Chat Polish:**
  - Token-by-token streaming with **Stop generating** button.
  - Proper Markdown, tables, and syntax-highlighted code blocks.
  - **Edit & retry** previous messages, copy responses, and clickable file/line links.
  - Multiple named **chat threads per repository** with **rename** and **delete**.
  - Smart long-thread context management (keeps recent turns verbatim, compacts older turns cleanly).

### 2.6 Local Library & Instant Search
- Browse all previously analyzed repositories and saved chat threads in the side panel (works offline).
- **Instant Local Search:** Fast client-side search across decrypted repo names, analysis content, chat titles, and chat messages stored in IndexedDB.

### 2.7 Flexible AI & Search Providers (Defaults + BYOK)
- **Built-In Free Defaults (Zero-Key Trial):** Users who sign in with GitHub get a modest, rate-limited built-in free daily quota for both LLM analysis/chat and web search (proxied through the backend with strict per-user daily caps and a global monthly safety cap—no prompt logging, zero risk of surprise bills).
- **Bring Your Own Key (BYOK) — Swappable Anytime:**
  - **Google Gemini** (native adapter — supports free Google AI Studio keys with no credit card).
  - **Any OpenAI-Compatible Provider** (single generic adapter supporting **GitHub Models**, **Groq**, **OpenRouter `:free`**, **Ollama** local models, **OpenAI**, etc. via configurable Base URL + Model + API Key).
  - **Optional Web Search BYOK:** Brave Search API or Tavily API key (or gracefully disabled if neither default quota nor key is enabled).
  - **Optional GitHub Personal Access Token (PAT) for Private & Org Repos:** Local-only **Fine-Grained PAT (`Contents: Read`)** unlocks private personal and organization repositories (subject to any org SAML SSO / admin approval rules) and raises GitHub's API limit from 60 → 5,000 req/hr even if the user never signs into an account.

### 2.8 GitHub Access, Private Repos & Rate Limits
Because the extension calls `api.github.com` **directly from each user's browser**, GitHub—not our app—enforces per-user rate limits (users never share a rate-limit pool):
- **Not signed in & no PAT (Guest Mode — Public repos only):** Works immediately out of the box. GitHub allows **60 requests/hour per user IP** (~2–3 full repo analyses/hour). GitHub's `/search/code` full-text search endpoint requires authentication (`401` if unauthenticated). **No silent degradation:** if the chat agent needs full-text code search while unauthenticated, the tool explicitly reports that code search is locked (and only filename matching was available), and the UI displays a clear inline callout with a 1-click **Sign in with GitHub** / **Add Token** action so the user knows *why* and how to fix it immediately.
- **Signed in with GitHub (`read:user` minimal scope — Public repos at full speed):** Our GitHub OAuth sign-in intentionally requests only minimal identity scope (**never** blanket `repo` write access). Keeping that read-only identity token strictly in local Chrome storage (never stored in D1) automatically unlocks **5,000 requests/hour per user** and full-text GitHub `/search/code` across all **public** repositories—no PAT needed for public repos.
- **Private & Organization Repositories (Local Fine-Grained PAT):** To analyze private personal or org repos, the user adds a strictly read-only **Fine-Grained GitHub PAT (`Contents: Read`)** scoped to only the specific repos/orgs they choose. It stays exclusively in `chrome.storage.local` (never sent to our backend). If an org enforces SAML SSO or token approval, the extension detects GitHub's `403`/`404` SSO response and shows a plain-English fix guide.

### 2.9 Usability, Onboarding & Transparent UX Principles (First-Class Requirement)
Developer tools fail when setup feels cryptic or features quietly degrade. Every UI view must follow these concrete usability standards:
- **Crystal-Clear Guest vs. Sign-In Benefits:** Make it immediately obvious—both on first run (non-blocking welcome card) and in Settings—what works with **zero login** vs. what **Sign in with GitHub (`read:user` — zero repo write access)** unlocks:
  1. **5,000 req/hr** GitHub limit + **full-text code search** on all public repos (vs. GitHub's 60 req/hr guest cap).
  2. **Built-in free daily AI & web search quota** to try immediately with zero API keys.
  3. **Optional zero-knowledge E2EE sync** across home & work machines.
- **No Silent Quality Degradation:** Never quietly return worse answers when a fixable limit hits. Surface clear, actionable inline banners with 1-click recovery for:
  - Unauthenticated full-text code search limitation (with 1-click GitHub sign-in / PAT setup).
  - Low or exhausted GitHub API rate limit (show remaining count when `< 15`, plus exact reset time and 1-click sign-in).
  - Exhausted shared free quota (with 1-click BYOK setup or *Copy Packaged Repo Prompt*).
  - Invalid/missing LLM or search credentials, or GitHub org SSO/403 blocks.
- **Guided In-App Setup for All Keys (Zero Guessing):**
  - Every optional credential (Fine-Grained GitHub PAT, Google AI Studio Gemini key, OpenAI-compatible provider, Brave/Tavily search key) includes an expandable **step-by-step numbered micro-guide** right inside Settings, with **direct deep-links** to the exact creation page (e.g., GitHub's New Fine-Grained Token page specifying exact `Contents: Read-only` permission, Google AI Studio API Keys page) and a live **"Test Connection"** button showing immediate pass/fail feedback and detected rate limits/status.

### 2.10 Optional Accounts & Zero-Knowledge Cross-Machine Sync
- **No Account Required Locally:** Everything works locally without signing in.
- **Opt-In GitHub OAuth Sign-In:** Only used for (a) Cross-Machine Sync, (b) Built-in Free Default Quotas, and (c) automatically bumping public-repo GitHub API limits to 5,000 req/hr without needing a PAT.
- **Client-Side E2EE Sync (One-Time Passphrase per Machine):**
  - When opting into Sync, the user sets a **Sync Passphrase** (plus receives a copyable **Recovery Key**).
  - Chrome's native **Web Crypto API** (`PBKDF2` key derivation + `AES-256-GCM`) derives the encryption key locally and caches it in local Chrome storage on that machine—entered only once per laptop.
  - All repo analyses and chat threads are encrypted locally *before* upload and decrypted into IndexedDB on pull. Neither the server nor database admin can read user content.
  - Includes a clear privacy disclaimer and **1-click "Delete all synced cloud data"**.

### 2.11 Explicitly Deferred & Architectural Non-Choices
**Deferred (Post-v1 Backlog):**
- Firefox (`browser.sidebarAction`) port
- GitHub PR diff review mode & "Good First Issue" triage automation
- Multi-repo side-by-side comparison
- Paid billing / Stripe subscriptions

**Intentionally Skipped (Design Guardrails — Do Not Introduce):**
- **Vector RAG / Embeddings:** Poor fit for understanding software architecture compared to deterministic tree navigation + targeted file reading + live code search.
- **MCP Server:** Unnecessary indirection inside a browser extension calling GitHub REST APIs directly in-process.
- **Heavy Vendor AI Frameworks (e.g., Google ADK, LangChain):** Create vendor lock-in and obscure streaming/tool-calling control; thin app-owned `LLMProvider` / `SearchProvider` adapters keep providers trivially swappable.
- **Consumer Web-Session Scraping (e.g., hijacking Google AI Pro cookies):** Fragile and violates Terms of Service; supported legitimately via Google AI Studio free keys + 1-click *Copy Packaged Repo Prompt*.

---

## 3. Tech Stack & Rationale

| Layer | Technology | Why |
|---|---|---|
| **Language** | **TypeScript (strictest mode)** | Native to Chrome extensions; catches agent mistakes at compile time; shared end-to-end across extension, core engine, and API. |
| **Monorepo & Runtime** | **pnpm workspaces** + **mise** (Node 22 LTS, pnpm 9) | Fast dependency resolution, strict workspace boundaries, reproducible runtime locally and in CI/Remote Agents. |
| **Extension Framework** | **WXT** (Manifest V3) | Clean modern MV3 bundler with HMR, typed Chrome APIs, and effortless side panel + background + content script entrypoints. |
| **UI & Diagrams** | **React 19** + **Tailwind CSS** + **Mermaid.js** + **react-markdown** | Clean component architecture, high agent reliability, local diagram rendering, syntax-highlighted Markdown. |
| **Local Database** | **IndexedDB via Dexie.js** | Persistent, fast, offline-capable local DB inside Chrome (hundreds of MBs) powering instant loads and instant local search over decrypted history. |
| **Shared Validation** | **Zod** | Single source of truth for runtime validation + TS types across API contracts, settings, sync envelopes, and LLM structured JSON outputs. |
| **Cloud Backend** | **Hono** on **Cloudflare Workers** | Tiny, modern Web-standard TS framework with native SSE streaming; Workers free tier never sleeps/pauses (~5ms startup); Hono also runs unchanged on Node.js (Oracle/Render/Railway) for full portability. |
| **Cloud Database** | **Cloudflare D1 (SQLite)** + **Drizzle ORM** | Standard SQLite with permanent free tier, typed migrations, offline local test execution via Wrangler, and 1-command `.sql` export for portability to Postgres/SQLite anywhere. |
| **Auth & Crypto** | **GitHub OAuth** + **`jose`** (JWT) + **Web Crypto (`crypto.subtle`)** | Zero third-party crypto risk on client (`PBKDF2` + `AES-256-GCM`); lightweight stateless JWT verification on Workers. |
| **AI & Search** | **Thin `fetch` Adapters** (`LLMProvider`, `SearchProvider`) | Zero vendor lock-in (no Google ADK / LangChain); full control over streaming, `AbortSignal`, tool calls, timeouts, and error handling. |
| **Quality & Testing** | **Biome** (or ESLint + Prettier) + **Vitest** + **Playwright** | Single fast offline `pnpm run verify` command checking formatting, lint, strict types, unit/integration tests, and full production builds. |

---

## 4. Architecture & Module Boundaries

### 4.1 Monorepo Directory Structure

```text
repo-explorer/
├── packages/
│   └── shared/                     # Pure TS core — ZERO Chrome/DOM/Cloudflare Worker runtime imports
│       └── src/
│           ├── schemas/            # Zod schemas (repo, analysis, chat, settings, sync, quota, errors)
│           ├── contracts/          # Interfaces: LLMProvider, SearchProvider, GitHubClient, ToolExecutor
│           ├── context/            # Tree filter, manifest detector, token budgeter, prompt packager
│           ├── analysis/           # 2-pass orchestrator, cited-path verifier, Mermaid validator/repair
│           ├── chat/               # Bounded tool-calling agent loop, system prompt builder, history compactor
│           ├── llm/                # GeminiAdapter, OpenAICompatibleAdapter, ManagedProxyLLMAdapter
│           ├── search/             # BraveSearchAdapter, TavilySearchAdapter, ManagedProxySearchAdapter
│           └── crypto/             # Web Crypto E2EE (PBKDF2, AES-256-GCM, recovery key formatting)
├── apps/
│   ├── extension/                  # WXT Chrome MV3 Side Panel extension
│   │   ├── entrypoints/
│   │   │   ├── background.ts       # Service worker: sidePanel toggle, tab state sync, OAuth, background sync
│   │   │   ├── content.ts          # Lightweight GitHub page reader (current file/branch/PR/selection)
│   │   │   └── sidepanel/          # React UI (App, Analysis tabs, Chat, Copy Prompt, History, Settings)
│   │   └── src/
│   │       ├── github/             # GitHub REST API client (PAT auth, rate limits, path sanitization)
│   │       ├── storage/            # Dexie IndexedDB repo/chat store + chrome.storage settings/secrets
│   │       └── sync/               # E2EE sync orchestrator (passphrase unlock, delta pull/push, retry queue)
│   └── api/                        # Hono + Drizzle ORM + Cloudflare Workers + D1
│       ├── drizzle/                # Versioned SQL migrations
│       └── src/
│           ├── db/                 # Drizzle schema (users, sync_items, quota_usage) + DB factory
│           ├── middleware/         # JWT auth (jose), CORS, structured error handler
│           └── routes/             # /health, /auth/github, /account, /sync, /proxy/llm, /proxy/search
├── fixtures/
│   └── sample-repo/                # Deterministic mock GitHub repo (tree JSON + real source files) for offline tests
├── docs/dev/                       # Planning & architecture docs
├── .agents/                        # skills/pr-review, skills/verify, environment.json
├── .github/                        # ISSUE_TEMPLATE, pull_request_template.md, workflows/ci.yml
├── mise.toml                       # Pinned Node 22 + pnpm 9
├── pnpm-workspace.yaml
├── tsconfig.base.json              # Strict compiler flags shared by all workspaces
└── package.json                    # Root scripts including single `pnpm run verify`
```

### 4.2 Strict Dependency & Layer Rules
Enforced via TypeScript project references and linter boundary rules:
1. **`packages/shared` depends on NOTHING from `apps/*`** — no `chrome.*`, no `window`/`document`, no `@cloudflare/workers-types`. Uses only standard Web APIs (`fetch`, `AbortController`, `TextDecoder`, `crypto.subtle`) so every module runs identically in Node 22 (Vitest), Chrome, and Cloudflare Workers.
2. **`apps/extension` and `apps/api` may import from `@repo-explorer/shared`**, never from each other.
3. **UI components (`apps/extension/entrypoints/sidepanel/`) never call `fetch` directly** — they call typed domain services (`analysis`, `chat`, `storage`, `sync`, `github`).
4. **No secret leakage:** API keys, GitHub PATs, and E2EE passphrases/derived keys stay strictly in local `chrome.storage.local` (or Worker env secrets on backend), are never included in sync payloads, and are never logged.

---

## 5. Key Data Flows & Core Contracts

### 5.1 2-Pass Repo Analysis & Prompt Packaging Flow
```text
GitHub Tab (owner/repo@ref)
   │
   ▼
[1. Deterministic Map & Filter]  (0 LLM tokens — pure code in packages/shared/context)
   • Fetch repo metadata + default branch commit SHA + recursive Git Tree
   • Filter noise (lockfiles, binaries, node_modules, dist, images)
   • Auto-fetch manifests & docs (README, CONTRIBUTING, package.json/go.mod/pyproject.toml/Cargo.toml, CI)
   │
   ├──► [Copy Packaged Prompt Path] (optional: uses heuristic selector if no LLM key)
   │       • Select top files within token budget → attach chosen preset prompt → Copy to Clipboard
   │
   ▼
[2. Pass 1: Architectural Triage] (Fast LLM call → strict Zod JSON schema; heuristic fallback on failure)
   • Input: pruned tree + README + manifests
   • Output: 12–20 highest-signal architectural file paths + rationale per file
   │
   ▼
[3. Parallel Fetch + Token Budget] (pure code + GitHubClient)
   • Fetch selected files in parallel (with concurrency limit & safe path validation)
   • Enforce token budget with intelligent truncation
   │
   ▼
[4. Pass 2: Streamed Synthesis + Guardrails] (packages/shared/analysis)
   • Stream 4 structured sections: Overview & Stack, Architecture & Data Flow (Mermaid),
     Study Guide (Patterns & Reading Order), Contributor Quickstart
   • Verify every cited file path against real Git Tree before linking
   • Validate Mermaid syntax (auto-repair or safe code fallback if invalid)
   • Save to Dexie IndexedDB keyed by `owner/repo@commit_sha` (+ queue E2EE sync if enabled)
```

### 5.2 Grounded Multi-Step Chat Agent Flow
1. User sends a message in a repo's chat thread.
2. Extension captures active tab snapshot (`url`, `branch`, `filePath`, `prOrIssue`, `selectedText`).
3. Chat engine builds context: balanced system prompt + repo overview summary + pruned tree + active tab snapshot + recent conversation turns (compacted if thread exceeds budget).
4. **Bounded Tool Loop (max 5–6 iterations per turn):**
   - Calls `LLMProvider.streamChat({ system, messages, tools, signal })`.
   - If the model emits tool calls (`read_file`, `list_dir`, `search_code`, or optional `web_search`), the engine executes them, emits live UI status events (`Reading src/server.ts…`), appends tool outputs, and loops.
   - Streams final answer tokens to UI with verified clickable file/line links.
5. Saves message + tool trace metadata to Dexie IndexedDB (+ queues E2EE sync if enabled).

### 5.3 Data Models

#### Local IndexedDB (`Dexie` in `apps/extension/src/storage/`)
- `analyses`: `id` (`owner/repo@sha`), `repoFullName`, `owner`, `repo`, `commitSha`, `branch`, `sections` (Overview, Architecture + Mermaid, StudyGuide, Contributor), `filesRead[]`, `createdAt`, `updatedAt`, `deletedAt?`
- `chatSessions`: `id` (UUID), `repoFullName`, `title`, `createdAt`, `updatedAt`, `deletedAt?`
- `chatMessages`: `id` (UUID), `sessionId`, `role` (`user` | `assistant` | `tool`), `content`, `tabContext?`, `toolCalls?`, `createdAt`
- `syncState`: `entityType` (`analysis` | `chat_session`), `entityId`, `localUpdatedAt`, `lastSyncedAt`, `dirty`

#### Cloud Database (`Cloudflare D1 / Drizzle` in `apps/api/src/db/`)
- `users`: `id` (UUID), `github_id` (unique), `github_login`, `created_at`, `updated_at`
- `sync_items`: `user_id`, `entity_type` (`analysis` | `chat_session`), `entity_id`, `ciphertext_b64` (AES-256-GCM encrypted JSON blob), `iv_b64`, `salt_b64`, `key_version`, `updated_at` (epoch ms), `deleted_at?` — composite PK `(user_id, entity_type, entity_id)`
- `quota_usage`: `user_id`, `usage_date` (`YYYY-MM-DD`), `analyses_count`, `chat_turns_count`, `search_count`, `tokens_used` — composite PK `(user_id, usage_date)`
- `global_quota`: `usage_month` (`YYYY-MM`), `total_llm_requests`, `total_search_requests`, `total_tokens` — hard safety kill-switch table

### 5.4 Zero-Knowledge E2EE Sync Protocol
- **Key Derivation:** User enters Sync Passphrase once per machine → `PBKDF2-SHA256` (e.g., 310,000 iterations) with per-user salt produces a 256-bit `AES-GCM` `CryptoKey` (also exportable as a formatted Recovery Key).
- **Local Key Caching:** Derived key material is cached locally in `chrome.storage.local` on that machine (never sent to the backend) so the user never re-types the passphrase on that browser.
- **Passphrase Verification:** On first setup, the client encrypts a known sentinel JSON payload (`{ "v": 1, "check": "repo-explorer-e2ee-ok" }`) and stores it as a special sync item (`entity_type = "vault_check"`). When unlocking on a new machine, decrypting `vault_check` verifies the passphrase immediately before syncing data.
- **Delta Sync:**
  - Pull: `GET /api/sync?since=<lastPulledAt>` → decrypt changed items locally → upsert into Dexie (soft deletes via `deletedAt` propagate across machines).
  - Push: Encrypt dirty local records with fresh 96-bit random IVs → `POST /api/sync/push` → server applies last-write-wins by `updated_at` (returning server version if a newer edit exists so the client reconciles safely without silent data loss).

### 5.5 Managed Default Free-Tier Proxy Guardrails
- Endpoints: `POST /api/proxy/llm` (SSE streaming) and `POST /api/proxy/search`.
- **Auth required:** Only authenticated GitHub users (valid JWT); zero anonymous calls.
- **Per-User Daily Limits (configurable via Worker env vars):** e.g., 5 analyses/day, 25 chat turns/day, 15 web searches/day.
- **Global Monthly Hard Cap:** Checked in `global_quota` before every upstream request. When exhausted, returns HTTP `429` with a typed error code (`GLOBAL_QUOTA_EXHAUSTED` or `USER_QUOTA_EXHAUSTED`) so the extension shows an actionable prompt to add a free BYOK key or use *Copy Packaged Repo Prompt*.
- **Zero Prompt Logging:** Worker streams bytes directly to/from upstream without persisting prompt or response text.

---

## 6. Verification & "Prove It Works" Strategy

Designed for the **Inverted Trust Pyramid** in [`docs/dev/AUTOPILOT_PLANNING_GUIDE.md`](./AUTOPILOT_PLANNING_GUIDE.md):

1. **Single Strict Verification Command:** `pnpm run verify`
   - Runs in order with fail-fast nonzero exit:
     1. Format check (`biome check` / prettier check)
     2. Strict lint across all workspaces (including import-boundary rules)
     3. Strict TypeScript typecheck (`tsc --noEmit` across `shared`, `extension`, `api`)
     4. Full offline test suite (`vitest run` covering `packages/shared`, `apps/extension`, and `apps/api` against local D1/SQLite)
     5. Production builds (`wxt build` for Chrome MV3 extension + Worker dry-run bundle check for `apps/api`)
2. **100% Offline Deterministic Tests:**
   - Zero live network calls in unit/integration tests.
   - `fixtures/sample-repo/` contains a realistic multi-file repository snapshot (GitHub tree payload + source files + manifests + `CONTRIBUTING.md`) used to test the Context Engine, Analysis Orchestrator, Chat Tool Loop, and UI rendering end-to-end.
3. **Runtime Proof Skill (`.agents/skills/verify/SKILL.md`):**
   - Documents how an agent runs `pnpm run verify`, boots the local Hono+D1 API (`wrangler dev --local`) or runs the Playwright extension smoke test against mock fixtures to produce concrete runtime evidence before opening a PR.

---

## 7. Release-Organized 1-Issue-1-PR Roadmap (3 Releases, 23 Planned Issues)

Every issue below is tightly scoped to **1 focused PR (~2–6 logical files)**, with clear acceptance criteria and a shallow dependency graph. Full autopilot-ready issue descriptions (matching `.github/ISSUE_TEMPLATE/implementation.yml`), GitHub labels, and milestone creation commands live in [`docs/dev/ISSUES_BACKLOG.md`](./ISSUES_BACKLOG.md).

The roadmap is organized into **3 GitHub Milestones (`v0.1.0`, `v0.2.0`, `v1.0.0`)**. Each milestone follows the same cycle:
1. **Autopilot wave on `develop`:** The runner works through all `agent:ready` issues in the active milestone until none remain open, then pauses and alerts you.
2. **Human end-to-end verification:** Test `develop` like a real user (load unpacked in Chrome, verify real GitHub repos / live flows).
3. **Milestone fix-issue buffer (expected!):** Any bugs, UX rough edges, or edge cases uncovered during testing are filed as new `type:bug` / `type:chore` issues **assigned to the same active milestone** (e.g., `v0.1.0`) with `agent:ready`. The autopilot (or you interactively) implements, verifies, reviews, and merges those fixes into `develop`—repeat until the release feels solid.
4. **Cut the release:** Merge `develop` → `main` via a **regular merge commit** (`--merge`, never squashed), create an annotated tag (`v0.1.0`), publish the GitHub Release, close the milestone, and advance the runner to the next milestone.

---

### Release 1 — Milestone `v0.1.0`: Usable Local-First MVP (`#1`–`#13`)
*Delivers a complete, usable Chrome MV3 Side Panel extension with 4-tab AI breakdown, interactive Mermaid diagrams, verified clickable GitHub links, 1-click Copy Packaged Repo Prompt, Dexie IndexedDB caching, Guided Settings (BYOK + PAT + Search connection test), and provider-agnostic search adapters.*

*(Note: Issue `#13` is included in `v0.1.0` because `#12` Guided Settings depends on `#13` for the live Web Search "Test Connection" check.)*

#### Stage 1A — Foundation & Core Repo Context Engine (`phase:1-foundation`)
| # | Issue Title | Areas | Blocked By | Auto-Merge? |
|---|---|---|---|---|
| **1** | Foundation scaffold, strict tooling, fixture repo & `verify` command | `area:devops` `area:qa` | None | No |
| **2** | Shared Zod schemas & core domain interfaces (`packages/shared`) | `area:shared` | #1 | Yes |
| **3** | GitHub REST API client (PAT/OAuth, rate limits, SSO & path sanitization) | `area:extension` | #2 | Yes |
| **4** | Active GitHub tab context tracker (`background` + `content` scripts) | `area:extension` | #2 | Yes |
| **5** | Deterministic repo context engine & prompt packager (`packages/shared`) | `area:shared` `area:ai` | #2 | Yes |

#### Stage 1B — AI Providers, 2-Pass Analysis & Core Side Panel (`phase:2-core` + `#13`)
| # | Issue Title | Areas | Blocked By | Auto-Merge? |
|---|---|---|---|---|
| **6** | Provider-agnostic LLM adapters: Gemini & OpenAI-compatible | `area:ai` `area:shared` | #2 | Yes |
| **7** | 2-pass repo analysis orchestrator, path verifier & Mermaid validator | `area:ai` `area:shared` | #5, #6 | Yes |
| **8** | Local persistence (Dexie IndexedDB) & extension settings store | `area:extension` | #2 | Yes |
| **9** | Side panel shell, repo header, rate-limit status & analysis runner state | `area:ui` `area:extension` | #3, #4, #7, #8 | Yes |
| **10** | 4 analysis views, verified clickable file links & interactive Mermaid viewer | `area:ui` | #9 | Yes |
| **11** | Side panel UI: 1-click "Copy Packaged Repo Prompt" view | `area:ui` | #5, #9 | Yes |
| **13** | Provider-agnostic web search adapters (Brave & Tavily) | `area:ai` `area:shared` | #2 | Yes |
| **12** | Side panel UI: Guided Settings, live "Test Connection" & onboarding card | `area:ui` `area:extension` | #3, #6, #8, #9, #13 | Yes |

* **`v0.1.0` Release Gate & Fix Buffer:** Run `pnpm run verify`, load unpacked extension in Chrome against 2–3 real GitHub repos, test Analysis tabs + Mermaid + Copy Prompt + Settings/PAT/BYOK. File any bugs found as new issues in milestone `v0.1.0`, let autopilot/human resolve them on `develop`, then cut `v0.1.0` on `main`.

---

### Release 2 — Milestone `v0.2.0`: Grounded Chat & Local Library (`#14`–`#16`)
*Delivers natural, grounded multi-step tool-calling side-panel chat (`read_file`, `list_dir`, `search_code`, optional `web_search`), live active-tab context, multi-thread management, and instant offline full-text library search.*

| # | Issue Title | Areas | Blocked By | Auto-Merge? |
|---|---|---|---|---|
| **14** | Grounded multi-step chat agent engine (bounded tools + tab context) | `area:ai` `area:shared` | #6, #13 | Yes |
| **15** | Side panel UI: natural AI chat view (streaming, tool steps, inline callouts) | `area:ui` | #9, #10, #14 | Yes |
| **16** | Side panel UI: chat thread management & instant local library search | `area:ui` `area:extension` | #8, #15 | Yes |

* **`v0.2.0` Release Gate & Fix Buffer:** Run `pnpm run verify`, test live streaming chat, tool calls, "Explain current file", Stop/Edit-and-Retry, thread switching, and library search in Chrome. File any bugs found as new issues in milestone `v0.2.0`, resolve on `develop`, then cut `v0.2.0` on `main`.

---

### Release 3 — Milestone `v1.0.0`: Cloud E2EE Sync, Free-Tier Proxy & Launch Polish (`#17`–`#23`)
*Delivers opt-in GitHub OAuth (`read:user`), zero-knowledge E2EE cross-machine sync (`PBKDF2` + `AES-256-GCM`), Hono + D1 managed free-tier proxy with hard daily/monthly quotas, Playwright MV3 smoke suite, keyboard shortcuts, and public open-source & self-hosting docs.*

#### Stage 3A — Cloud Backend, E2EE Sync & Managed Quotas (`phase:4-cloud`)
| # | Issue Title | Areas | Blocked By | Auto-Merge? |
|---|---|---|---|---|
| **17** | Client-side E2EE Web Crypto module (`PBKDF2` + `AES-256-GCM`) | `area:shared` `area:security` | #2 | No |
| **18** | Cloud API foundation: Drizzle D1 schema, GitHub OAuth (`read:user`) & JWT | `area:backend` `area:security` | #2 | No |
| **19** | Cloud API encrypted delta sync endpoints (`GET /api/sync`, `POST /api/sync/push`) | `area:backend` `area:security` | #18 | Yes |
| **20** | Extension E2EE sync engine & opt-in Sync/Passphrase UI | `area:extension` `area:ui` `area:security` | #8, #12, #17, #19 | No |
| **21** | Cloud API managed free-tier LLM & search proxy with hard quotas | `area:backend` `area:ai` `area:security` | #6, #13, #18 | No |
| **22** | Extension managed proxy adapters, default routing & quota UX | `area:ai` `area:ui` | #12, #21 | Yes |

#### Stage 3B — E2E Verification & Launch Polish (`phase:5-polish`)
| # | Issue Title | Areas | Blocked By | Auto-Merge? |
|---|---|---|---|---|
| **23** | Playwright MV3 extension smoke suite, keyboard shortcuts & docs polish | `area:qa` `area:ui` `area:devops` | #11, #12, #16, #20, #22 | No |

* **`v1.0.0` Release Gate & Fix Buffer:** Run `pnpm run verify` + `pnpm run test:smoke`, verify live multi-machine E2EE sync + quota limits + self-hosting flow. File any release blockers as new issues in milestone `v1.0.0`, resolve on `develop`, then cut `v1.0.0` on `main` and attach the packaged extension `.zip` to the GitHub Release.

---

## 8. Branching & Release Rules

- **`develop`** — Active integration branch. All feature, bugfix, and post-test milestone fix PRs target `develop` and merge via **regular merge commits (`--merge`)** so full commit history is preserved while keeping single-command PR rollback (`git revert -m 1 <merge-sha>`).
- **`main`** — Release-only branch. Updated strictly from `develop` via a **regular merge commit** (never squashed) after the active milestone's Release Gate and Fix Buffer pass, then tagged (`v0.1.0`, `v0.2.0`, `v1.0.0`) and published as a GitHub Release.
- **Adding fix issues during a release gate:** Any new issue created during milestone testing (e.g., `#24`, `#25`) is assigned directly to the active GitHub Milestone (`v0.1.0`, `v0.2.0`, or `v1.0.0`). Because the autopilot runner filters strictly by `milestone` + `agent:ready`, it automatically picks up and resolves those fix issues on `develop` without leaking into the next release's issues.
