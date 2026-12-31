# Planning & Issue Authoring Guide for `repo-explorer` (Autopilot Setup)

> **Audience:** The planning agent and Frank while designing `repo-explorer`, choosing the tech stack/architecture, and generating the initial GitHub issues.
> **Why this doc exists:** `repo-explorer` is our testbed for high-velocity, autonomous **1-issue → 1-PR → independent review → auto-merge** development (inspired by Lauren Tan's verification-first workflow). Getting the **repo foundation** and **issue structure** right during planning is what keeps automated code clean instead of turning into slop.

---

## 1. The Automation Model We Are Planning For

After planning is done and issues are created on GitHub, an automated runner will work through the backlog (including overnight while Frank's computer is off):

1. **Coder agent** picks up one `agent:ready` issue, builds it on a clean branch/worktree, runs the repo's verification suite, and opens a PR (`Closes #<N>`).
2. **Fresh-context Reviewer agent (`cidney-bot`)** reviews the PR diff + test results in a brand-new session (zero memory of writing the code) and returns a strict `APPROVE` or `REQUEST_CHANGES`.
3. **Capped fix loop (max 2 retries):** If changes are requested, the coder fixes and re-verifies. If still stuck, it labels `needs-human` and moves on.
4. **Auto-merge (opt-in via label):** When automated checks pass **and** `cidney-bot` approves, PRs from `agent:auto-merge` issues merge into `develop` (via regular merge commit) automatically and the runner moves to the next unblocked issue. `main` stays reserved for verified tagged releases.

Because the repo is starting **from scratch**, design the codebase and issues specifically to make this loop fast, deterministic, and hard to break.

---

## 2. Repo Architecture & Verification Rules (Design These During Planning)

Follow the **Inverted Trust Pyramid**—enforce quality with compilers, linters, and real tests instead of relying on long prose instructions:

1. **Design one single `verify` command from Issue #1** (e.g., `mise run verify`, `make verify`, or `npm run verify`):
   * Runs formatting check, strict linting, strict typechecking, unit/integration tests, and build in one command with a clean nonzero exit on any failure.
   * Must run **100% offline** (zero live external API calls in unit tests) and stay fast so agents can run it repeatedly during an issue.
2. **Turn on strictest practical static checks immediately:**
   * Enable strict typing, strict linting, and clear module boundaries right in the initial scaffold so agents cannot silently introduce loose types, dead code, or tangled imports.
3. **Design for "Prove It Works" runtime verification:**
   * Passing mocked unit tests is not enough. Plan a concrete way for an agent to boot/run `repo-explorer` against a small deterministic fixture (e.g., a tiny sample local git repo) and verify real end-to-end output (CLI output, API response, or browser check if there is a UI).
4. **Keep folder/module boundaries clean and obvious:**
   * Agents copy whatever patterns already exist in the repo. Clean, repetitive, decoupled patterns (domain logic separated from CLI/HTTP/UI/filesystem I/O) pay massive dividends across dozens of automated PRs.

---

## 3. Rules for Generating GitHub Issues (Critical!)

Every implementation issue you create should be **directly executable by an agent with zero memory of our planning chat**:

### A. Keep Issues Small & Focused (1 Issue = 1 PR)
* Target **one clear vertical slice or subsystem** per issue (roughly 1–6 logical files).
* If an issue description needs *"and also..."* to describe a second feature, split it into two issues.
* **Make Issue #1 the foundation scaffold:** Set up the project layout, dependencies, strictest lint/typecheck config, sample fixture, and the working single `verify` command first—before any feature issues run.
* Keep open architecture questions **out** of the implementation queue (resolve them during planning, or create a `type:research` issue for interactive discussion—never tag an open-ended question `agent:ready`).

### B. Required Sections in Every Implementation Issue
Use the template in `.github/ISSUE_TEMPLATE/implementation.yml` (or mirror its exact sections when creating issues via `gh issue create`):
1. **Goal & why it matters** — 1–3 sentences of context.
2. **Description & scope** — Concrete behavior, inputs/outputs, CLI flags / API shapes / UI states, and target files/modules.
3. **Acceptance criteria** — Objective checkboxes that an independent reviewer can verify as pass/fail.
4. **Dependencies** — Write `Blocked by #<N>` **only** if this issue genuinely cannot be built or merged until `#<N>` lands on `develop`. Otherwise write `None`. (Keep the dependency graph as shallow and clean as possible.)
5. **Verification & proof of work** — Exact command(s) to pass (e.g., `mise run verify`) plus the specific test cases (happy path + edge/error cases) and runtime proof expected in the PR.
6. **Out of scope** — Explicitly state what NOT to build yet so the agent doesn't wander into future issues.

### C. Standard Labels to Apply
Create and use these labels consistently on GitHub so the autopilot runner works out of the box:
* `agent:ready` — Issue is clear, bounded, and ready for autonomous pickup (apply only to implementation/bug issues, never to epics or `type:research`).
* `agent:auto-merge` — Apply to straightforward, low-risk issues where you want automatic merge (regular merge commit into `develop`) once `verify` + `cidney-bot` review both pass. Leave off for foundational/high-risk issues you want to eyeball first.
* `agent:in-progress` — Reserved for the runner when claiming an issue.
* `needs-human` — Reserved for the runner when an issue hits its retry cap or needs a human decision.
* `type:feature`, `type:bug`, `type:chore`, `type:research` — Standard categorization.

---

## 4. What Is Already Set Up vs. What to Add After Planning

### Already seeded in this repo (stack-agnostic)
* [`AGENTS.md`](../../AGENTS.md) — Starter root rules (auto-loaded by Antigravity locally and in Remote Agents), with `[FILL IN DURING PLANNING]` placeholders ready to complete.
* [`.github/ISSUE_TEMPLATE/`](../../.github/ISSUE_TEMPLATE/) — Implementation, bug, and research/decision issue forms.
* [`.github/pull_request_template.md`](../../.github/pull_request_template.md) — Structured PR template with verification & acceptance evidence.
* [`.agents/skills/pr-review/`](../../.agents/skills/pr-review/) — Dual-mode (headless + interactive) PR review skill and JSON output schema for `cidney-bot` and local self-reviews.

### Complete these right after planning locks in the tech stack & architecture
1. **Update [`AGENTS.md`](../../AGENTS.md):** Fill in Project Context, Tech Stack, exact `verify` / install / run commands, and Architecture & module boundaries. Keep it concise—push strict rules into tooling rather than long prose.
2. **Add `.agents/environment.json`:** Put the project's real dependency install command inside (see `../agent-dev-kit/templates/agents/environment.example.json`) so Google Antigravity Remote Agents can bootstrap cleanly if used for UI or ad-hoc runs.
3. **Create `.agents/skills/verify/SKILL.md`:** Short skill explaining how an agent boots/runs `repo-explorer` against a fixture repo and verifies real behavior end-to-end.
4. **Add `.github/workflows/ci.yml`:** Runs the same single `verify` command on PRs and pushes to `develop` and `main`.
5. **Add `.agents/skills/pr-review/references/<stack>.md` *(optional, grow over time)*:** Only add project-specific invariants or real failure lessons that a linter doesn't catch and an LLM wouldn't infer on its own.
6. **Test the inner loop on Issues #1–#2** before turning on unattended overnight auto-merging—once 1–2 PRs come out clean, we'll hook up the general autopilot runner!
