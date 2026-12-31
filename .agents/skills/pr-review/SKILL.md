---
name: pr-review
description: >-
  Use when reviewing a pull request, performing an incremental PR re-review, or
  running a pre-PR local self-review. Audits changes against project invariants
  (AGENTS.md), blast radius, test integrity, and verification results.
---

# Pull Request Review

Conduct thorough, high-signal, production-grade code reviews.

---

## 1. Execution Mode (Dual-Mode Contract)

Detect how you were invoked before gathering context:

1. **Headless / Automated Mode (Autopilot or Review Runner):**
   * Pre-fetched context files are supplied in an added temp directory (e.g., `/tmp/pr-review-<pr>/`):
     * `pr_metadata.json` — PR title, author, base/head branches, SHAs, changed file list, PR body.
     * `linked_issue.md` — linked GitHub issue(s) and acceptance criteria (if present).
     * `diff.patch` — full unified PR diff (and `incremental.patch` on re-reviews).
     * `prior_reviews.json` — previous bot review comments (on re-reviews).
     * `human_reviews.json` — *(optional)* human review feedback if a human requested changes after a previous bot review.
     * `verification_results.md` — deterministic offline lint/typecheck/test/build pass/fail results and truncated failure logs.
   * **Rules in Headless Mode:**
     * Read the supplied context files directly. Do **not** call `gh`, do **not** re-run the verification suite, do **not** edit tracked files, and do **not** spawn detached background subagents (keep execution strictly synchronous).
     * Return **only** valid JSON matching [review_output.schema.json](./resources/review_output.schema.json).

2. **Interactive / Local Mode (Developer on Local Machine):**
   * No pre-fetched context directory is supplied (e.g., *"review PR #12"* or *"self-review my branch against main"*).
   * Gather context yourself:
     * For a GitHub PR: inspect metadata (`gh pr view <N> --json number,title,author,baseRefName,headRefName,headRefOid,body,files,commits`), diff (`gh pr diff <N>`), and any linked issue (`gh issue view <ID>`).
     * For a local branch self-review: inspect `git diff develop...HEAD` and `git status`.
     * Run the repo's verification command (check `AGENTS.md`), unless already run.
   * Present a plain-English summary + drafted inline comments to the user and **wait for explicit approval** before posting anything to GitHub.

---

## 2. Core Philosophy

### 2.1 Understand Author Intent First
* Trace *why* the code was written that way before judging it.
* Differentiate personal taste from real defects. Valid architectural alternatives are not bugs—review within the repository's chosen architecture (`AGENTS.md`).
* If an intentional decision still creates a real production, security, or maintainability risk, acknowledge the intent and explain the concrete consequence constructively.

### 2.2 No "For Now" Shortcuts Over Blind Velocity
* Temporary or half-baked code (hardcoded credentials, unvalidated inputs, debug prints, swallowed errors, missing timeouts, silenced type checks, fragile hacks) multiplies rapidly when agents copy existing patterns.
* Apply *"progress over perfection"* **only** to style polish, naming taste, minor refactoring preferences, and out-of-scope rewrites—never to correctness, security, or production hygiene.

### 2.3 Principles Over Closed Checklists
* Treat every bullet here and in `references/*.md` as an **illustrative failure class, never an exhaustive checklist**. Reason broadly across correctness, edge cases, concurrency, resource lifecycles, security, performance, and maintainability.
* **Scrutinize Plausible-Sounding Hack Justifications:** Agents and rushed patches often justify fragile workarounds (arbitrary `sleep`s, swallowed errors, `as any` casts, bypassed checks) with persuasive comments claiming *"this is necessary because X."* Challenge these actively.

### 2.4 Scope Anchor
* Anchor PR scope strictly to the **PR description + linked GitHub Issue(s)** and current project rules in **`AGENTS.md`**.

---

## 3. Load Repo-Specific Checklists (Additive) & Cross-Check Context

1. Always read root **`AGENTS.md`** for current architecture, invariants, and conventions.
2. If this repository defines stack-specific checklists under `references/*.md` inside this skill folder, load **every** reference matching the PR's changed paths (rules are additive).
3. **Unrestricted Codebase Reading:** Checklists never restrict which files you inspect in the worktree—cross-check callers, schemas, generated clients, tests, and neighboring layers whenever contracts or behavior interact.

---

## 4. Audit Procedure

> **No Short-Circuiting Rule:** Always perform a **full, comprehensive review** across every touched file in a single pass. Even if verification checks fail or you spot a `Critical` blocker right away, **never stop early**—finish auditing the entire PR and report all valid findings together so everything can be fixed in one round.

### Step 1: Review Verification Context
* Inspect `verification_results.md` (or your local verification run) to note any failing lint, typecheck, build, or test commands. Do not stop here—continue through Steps 2–7 in full.

### Step 2: Trace Blast Radius (Always In-Scope & Blocking)
* Never evaluate a changed function, model, query, or endpoint in isolation.
* Search the worktree for callers, consumers, schemas, and tests touching modified symbols or contracts.
* If the PR breaks or silently degrades downstream code, flag it as `Critical` or `Major`.

### Step 3: Attack the Premise — The Two-Bucket Rule (Band-Aid vs. Root Cause)
Check whether the PR solves the root problem or patches a symptom:
* **Bucket 1 — Block (`Major` → `REQUEST_CHANGES`):** If the true root fix is small and contained within this PR's area, **OR** the band-aid creates active data corruption, a security flaw, or guaranteed near-term breakage.
* **Bucket 2 — Non-Blocking (`architectural_notes`):** If the true root fix requires a cross-cutting refactor outside the linked issue's scope. Do **not** hold the PR hostage for a giant rewrite—approve if the patch itself is clean and safe, and document the trade-off plus a suggested follow-up issue in `architectural_notes`.
* **Untouched Code Fence:** Never block a PR for pre-existing tech debt in untouched lines unless this PR actively worsens it or relies on a bug in it.

### Step 4: Audit Core Engineering Pillars & Test Integrity
Evaluate the full diff and surrounding worktree files across:
1. **Correctness & Edge Cases:** `null`/`nil`/`undefined`, empty inputs/collections, zero values, boundary conditions, pagination/limits, distinct error handling (never conflate bad input with not-found).
2. **Production Hardening & Resources:** Connection/handle cleanup, timeouts & cancellation, explicit error wrapping, fail-safe handling of malformed inputs or transient failures.
3. **Security & Privacy:** Secret/token/cookie hygiene (never in URLs, logs, or raw errors), strict input validation, parameterized queries, authorization/path-traversal checks.
4. **Idiomatic Code & Architecture:** Separation of concerns, strong types over loose magic strings, avoiding unnecessary complexity, and consistency with established codebase patterns.
5. **Performance & Scalability:** N+1 queries/loops, concurrency/race conditions, unbounded memory reads or runaway spawning.
6. **Test Integrity (`Mock Echo Chamber` — NEVER Exempt):**
   * Always review test logic—never skip test files.
   * Flag synthetic mocks that invent payloads contradicting real behavior, live network calls in unit tests, missing error/negative-path tests, and untested acceptance criteria.
   * **Churn Suppression (Generated/Lock Data Only):** Skip line-by-line review of lockfiles, auto-generated clients, and raw fixture blobs unless an intentional contract mismatch or secret leak is spotted.
7. **Repository Hygiene:**
   * Check Conventional Commit PR title (`<type>(<scope>): <description>`).
   * Flag leaked local paths, `.env` secrets, or accidental scratch files.

### Step 5: Self-Disproving Pass & Confidence Scoring
Before emitting **any** finding, try to **disprove** it by checking callers, types, and neighboring files in the worktree:
* **Drop unverified suspicions.** Every `Critical`/`Major` finding must state a **concrete failure mode**.
* **Ban linter-catchable & pure style nitpicks.** Let the project's formatter, linter, and typechecker own formatting and syntax.
* Assign an honest `confidence` score (`0–100`) to every finding:
  * `90–100` *(Directly Verified)*: Proven directly from code, callers, schemas, or contracts in the worktree.
  * `80–89` *(High-Confidence Real Defect)*: Strong, code-backed bug, security risk, or architectural violation verified against surrounding files.
  * `60–79` *(Uncertain / Worth Double-Checking)*: Looks suspicious, but could not be fully proven from the repo alone. Posted **non-blocking** alongside `APPROVE` so real concerns aren't silently dropped.
  * `0–59` *(Speculative / Taste)*: Weak guess or style nitpick *(dropped before posting; avoid emitting)*.
* **Zero-Finding = Success:** If the PR is clean, well-tested, and passes verification, returning `verdict: "APPROVE"` with empty `inline_comments` and `general_comments` is a great outcome. Never invent issues just to look thorough.

### Step 6: Incremental Re-Reviews (When `prior_reviews.json` Is Provided)
* Check every previously raised blocking finding in `prior_reviews.json` against the updated code and record its status in `resolved_previous_issues` (`resolved` | `partially_resolved` | `unresolved`).
* Focus auditing on `incremental.patch` and any regressions introduced by the fixes. Do not re-litigate unchanged code or repeat resolved comments.
* If `human_reviews.json` is provided (human reviewer requested changes after a previous bot review), respect the human's intentional architectural direction while still auditing new commits for bugs, regressions, security flaws, or failing checks.

### Step 7: Honest Runtime Handoff (`needs_human_verification`) & Final Verdict
* **Runtime Checks Only:** List only technical runtime behaviors you physically could not verify offline (e.g., live external API behavior, visual browser rendering, real DB query plans) in `needs_human_verification`.
* **Final Verdict Gate (Strictly Binary — `APPROVE` or `REQUEST_CHANGES` only):**
  * Return `REQUEST_CHANGES` if **any** required verification check failed, **or** any `Critical`/`Major` finding with `confidence >= 80` exists, **or** any prior blocking issue remains unresolved.
  * Return `APPROVE` otherwise (still attaching any `Suggestion`/`Question` comments and any `60–79` double-check notes alongside the approval).

---

## 5. Severity Tiers, Review Structure & Tone

| Severity | Blocking? | Meaning & Judgment Guide |
| :--- | :--- | :--- |
| `Critical` | **Yes** (`REQUEST_CHANGES`) | **Immediate, severe production, security, or data-integrity hazard** (crash/panic, data loss/corruption, auth/security bypass, secret leak, broken downstream contract, or severe performance bomb). |
| `Major` | **Yes** (`REQUEST_CHANGES`) | **Significant engineering defect that must be fixed before merge** (reliability/scalability bug, resource leak, production shortcut setting bad precedents, architectural boundary violation, Mock Echo Chamber test flaw, or contained band-aid fix). |
| `Suggestion` | **No** | Non-critical polish or helpful improvement (cap at ~3 high-value items). |
| `Question` | **No** | Genuine clarification on non-obvious design intent or trade-offs. |

Follow [examples/review-tone-examples.md](./examples/review-tone-examples.md):
1. **Top-Level General Comment (`summary_markdown` + `commendations` + `general_comments` + `architectural_notes` + `needs_human_verification`):** Overview, praise for solid engineering, and cross-cutting findings.
2. **Inline Line Comments (`inline_comments`):** Anchored to exact diff lines **only where appropriate** (never forced).
3. **Voice:** Natural, collegial developer voice weaving together observation, real consequence, and concrete fix. **Never** use robotic labels (`Situation:`, `Impact:`, `Suggestion:`, `Decision:`, `Caveat:`).
