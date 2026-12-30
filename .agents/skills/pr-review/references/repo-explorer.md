# `repo-explorer` Project-Specific Review Invariants

> Loaded additively by `pr-review` (`cidney-bot`) alongside root `AGENTS.md`.
> Focuses strictly on domain, privacy, and UX invariants that static linters cannot catch.

---

## 1. Zero-Knowledge E2EE & Secret Hygiene
- **Never store plaintext synced content in `apps/api`:** `sync_items` must only hold AES-256-GCM ciphertext (`ciphertextB64`, `ivB64`, `saltB64`), never decrypted repo analyses, chat titles, or chat messages.
- **Never sync secrets:** API keys (Gemini, OpenAI-compatible, Brave, Tavily), GitHub PATs, local OAuth tokens, and E2EE passphrases/derived keys must stay strictly in `LocalSecretsSchema` / `chrome.storage.local` and never enter `AppSettings`, `syncState`, or network sync payloads.
- **Fresh IVs:** Every `AES-256-GCM` encryption call must generate a fresh random 96-bit IV—never reuse an IV with the same key.
- **Zero prompt/token logging in `apps/api`:** Managed proxy routes (`/api/proxy/llm`, `/api/proxy/search`) and auth routes (`/auth/github/*`) must never log user prompts, repository code, search queries, API keys, JWTs, or OAuth tokens.

## 2. GitHub Access & Least-Privilege Auth
- **Minimal OAuth scope:** GitHub OAuth sign-in must request strictly `scope=read:user` (never blanket `repo` write access), and the backend must never persist the user's `githubAccessToken` in D1.
- **Path traversal & navigation safety:** Every repository file path passed to GitHub API calls must reject `..`, null bytes, and leading slashes. Every `NAVIGATE_TO_FILE` tab navigation must validate the target URL starts with `https://github.com/`.

## 3. No Silent Quality Degradation (Anti-Gimmick Rule)
- **Unauthenticated `/search/code`:** Never silently return empty results or filename-only matches without emitting `GITHUB_CODE_SEARCH_LOCKED` so both the LLM and UI explicitly tell the user full-text code search requires a GitHub connection.
- **Verified file citations only:** Never render unverified AI-generated file paths as clickable GitHub links—validate every link against the repo's real Git Tree.
- **Mermaid safety:** Render Mermaid with `securityLevel: 'strict'` and provide a clean fallback notice + raw source if diagram rendering fails.

## 4. Managed Proxy Billing Safety
- **No anonymous proxy calls:** `/api/proxy/*` and `/api/quota` must enforce `requireAuth`.
- **Check quotas BEFORE upstream calls:** Both per-user daily caps and the global monthly kill-switch (`global_quota`) must be checked before calling any upstream LLM/search provider, returning typed `429` codes (`USER_QUOTA_EXHAUSTED` / `GLOBAL_QUOTA_EXHAUSTED`).

## 5. Module Boundaries & Vendor Neutrality
- **`packages/shared` purity:** Zero imports from `apps/*`, `chrome.*`, DOM (`window`/`document`), or `@cloudflare/workers-types`.
- **No vendor AI lock-in:** Do not introduce Google ADK, LangChain, vector RAG DBs, or MCP server wrappers—use the app-owned `LLMProvider` and `SearchProvider` interfaces.
- **No raw `fetch` in side-panel UI:** Components under `apps/extension/entrypoints/sidepanel/` must call typed service modules/hooks rather than calling `fetch` directly.
