<!-- Short, actionable instructions for AI coding agents working in this repo -->
# Copilot instructions — Playwright_project (minimal JS examples)

Summary
- Purpose: small learning/demo repo containing plain JavaScript example files under `Chapter_01_Basics`.
- Primary artifacts: `Chapter_01_Basics/02_js_Step_by_step.js` (console example) and an empty `01_basics.js/` folder.

Quick orientation for an AI coding agent
- This repo currently contains standalone example scripts (no `package.json`, no tests, no CI). Treat changes as lightweight edits to example files unless the user explicitly asks to add tooling (e.g., npm, Playwright).
- Don't add dependencies or scaffolding without asking the user first.

Big picture / architecture (what is discoverable)
- Flat learning repository: examples are grouped by chapter under `Chapter_01_Basics/`.
- Files are simple scripts (CommonJS-style console apps) — e.g., `Chapter_01_Basics/02_js_Step_by_step.js` uses `console.log("hello")`.

Developer workflows (discoverable)
- Run a single example with Node if desired:
  - `node Chapter_01_Basics/02_js_Step_by_step.js`
- There is no build/test config in the repo. If asked to add test/playwright support, propose a small incremental plan and get confirmation.

Project-specific conventions and patterns
- File grouping: by chapter directories (e.g., `Chapter_01_Basics/`). Keep edits within the appropriate chapter unless refactoring is requested.
- Minimal changes: prefer in-place edits to examples; avoid introducing project-wide changes (like linting, babel, or package manifests) without user approval.

Integration points & external dependencies
- None are present in the repository. If integrating Playwright or other tools, the agent should:
  1. Ask the user whether to create `package.json` and install packages.
  2. Propose exact commands (e.g., `npm init -y && npm install -D playwright`) before running them.

How to propose changes (agent behavior)
- When suggesting edits to example files, include a one-line rationale and a minimal code diff.
- If a change requires new files (tests, package.json), present a short plan and wait for approval.
- When asked to discover runtime commands, verify presence of `package.json` first. If absent, suggest ephemeral commands (`node <file>`) rather than assuming npm scripts.

Key files to inspect for context
- `Chapter_01_Basics/02_js_Step_by_step.js` — example console script.
- `Chapter_01_Basics/01_basics.js/` — currently empty; check with user before creating files there.

If something is unclear
- Ask the user: do they want this repo to remain as-is (learning examples) or be converted into a runnable Playwright/Node project? Provide both small-step options.

Contact the repo owner (quick next step)
- Request confirmation before adding package management, tests, or CI.

End of file
