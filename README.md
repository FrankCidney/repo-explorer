# repo-explorer

A Chromium-first Chrome Side Panel extension that uses AI to break down GitHub repositories right alongside the code—helping developers study architecture, design patterns, data flows, and open-source contribution workflows.

> **Status:** Architecture & planning complete; active development in progress. See [`docs/dev/IMPLEMENTATION_PLAN.md`](./docs/dev/IMPLEMENTATION_PLAN.md) for the full specification and roadmap.

---

## Why `repo-explorer`?

Evaluating or studying an unfamiliar repository on GitHub usually leaves you with two high-friction options: clicking through dozens of tabs trying to piece together entry points and data flows, or cloning the repo locally just to explore it in your editor or local AI tools. `repo-explorer` lets you scan and understand codebases **directly while browsing GitHub**—staying docked in your browser's **Side Panel** to turn any repo into an interactive architecture breakdown and study guide in seconds.

## Core Features

- **Structured Repo Breakdown (4 Focused Views):**
  - **Overview & Tech Stack** — What the project does, core frameworks/libraries, and why those choices fit.
  - **Architecture & Data Flow** — Component breakdown paired with interactive, syntax-validated **Mermaid** diagrams.
  - **Study Guide** — Notable coding & backend patterns plus an ordered *"Read These Files First"* path.
  - **Contributor Quickstart** — Local setup, test commands, `CONTRIBUTING.md` conventions, and good starting points.
- **Anti-Gimmick Grounding:** Every cited file link is verified against the repository's real GitHub file tree and jumps your active GitHub tab straight to that file/line—no hallucinated links.
- **1-Click Copy Packaged Repo Prompt:** Curates the repository's highest-signal files within a token budget and copies a ready-to-paste prompt (with presets) for external AI chats—works even with zero API keys.
- **Natural, Tab-Aware AI Chat:** Understands the file, branch, PR, or highlighted snippet currently open on GitHub, and uses bounded read-only tools (`read_file`, `list_dir`, `search_code`, optional `web_search`) to inspect real code on demand.
- **Local-First & Provider-Agnostic:**
  - Runs locally in IndexedDB with zero account required and instant offline search over your saved analyses and chat threads.
  - Bring Your Own Key (Gemini free tier, GitHub Models, Groq, OpenRouter, Ollama, OpenAI) or opt in to a rate-limited built-in free quota after signing in with GitHub.
- **Opt-In Zero-Knowledge E2EE Sync:** Optional multi-machine sync powered by browser-native Web Crypto (`PBKDF2` + `AES-256-GCM`) with a one-time passphrase per machine, so synced analyses and chats stay unreadable to the server.

## Tech Stack

- **Extension (`apps/extension`):** TypeScript, WXT (Manifest V3 Side Panel), React, Tailwind CSS, Dexie.js (IndexedDB), Mermaid.js, Web Crypto API
- **Shared Core (`packages/shared`):** Pure TypeScript, Zod, provider-agnostic `LLMProvider` & `SearchProvider` adapters, repo context & chat engines
- **Optional Cloud API (`apps/api`):** Hono, Drizzle ORM, Cloudflare Workers + D1 (SQLite), GitHub OAuth (`read:user` minimal scope)

## Contributing & License

Public development is tracked via small, focused **1-issue-1-PR** slices. Detailed architecture notes and engineering standards live in [`AGENTS.md`](./AGENTS.md) and [`docs/dev/IMPLEMENTATION_PLAN.md`](./docs/dev/IMPLEMENTATION_PLAN.md).
