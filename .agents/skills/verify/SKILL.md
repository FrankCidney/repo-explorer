---
name: verify
description: >-
  Run the full offline verification suite and concrete runtime proof checks for
  repo-explorer before marking an issue complete or opening a pull request.
---

# Verify `repo-explorer`

Use this skill to prove changes work end-to-end before committing or opening a PR.

---

## 1. Single Strict Verification Command (Always Required)

Run from the repository root:

```bash
pnpm run verify
```

This single command must exit `0` completely offline and runs:
1. Format check (`biome check`)
2. Strict lint across `packages/shared`, `apps/extension`, and `apps/api`
3. Strict TypeScript typecheck (`tsc --noEmit` across all workspaces)
4. Full offline Vitest suite (unit tests, `fake-indexeddb` storage tests, and local SQLite/D1 API integration tests)
5. Production builds (`wxt build` for Chrome MV3 extension + Cloudflare Worker dry-run bundle check for `apps/api`)

Never silence errors, weaken `tsconfig` flags, or skip failing tests to make `pnpm run verify` pass.

---

## 2. Targeted Runtime Proof (Match Your Changed Area)

In addition to `pnpm run verify`, include concrete runtime evidence matching the files you changed:

- **Shared core (`packages/shared`) / Repo Context & AI engines:**
  - Verify deterministic behavior against [`fixtures/sample-repo/`](../../../fixtures/sample-repo/) (zero live external API calls).
  - Include actual test output showing expected prompt packaging, verified file links, Mermaid validation, or bounded chat tool loop execution.
- **Chrome MV3 Extension (`apps/extension`):**
  - Confirm `wxt build` outputs a valid MV3 manifest under `apps/extension/.output/chrome-mv3/manifest.json` (including `side_panel` and `sidePanel` permission).
  - Once Issue #23 lands, run `pnpm run test:smoke` (offline Playwright MV3 extension smoke suite against mock fixtures) for UI or runtime changes.
- **Cloud API (`apps/api`):**
  - Run offline Hono + local SQLite/D1 integration tests covering happy path, auth rejection (`401`), quota caps (`429`), and per-user data isolation.
  - Confirm `wrangler deploy --dry-run` (or equivalent bundle check) succeeds with zero Node-only runtime import errors.

---

## 3. PR Evidence Checklist

Paste into the **Verification & Acceptance Evidence** section of `.github/pull_request_template.md`:
1. Exact command(s) run (`pnpm run verify`, plus `pnpm run test:smoke` when applicable) and exit status.
2. Summary of new/updated tests covering both happy paths and failure/edge cases.
3. Concrete runtime proof (test/smoke output, manifest check, or API request/response trace).
