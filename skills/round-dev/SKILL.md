---
name: round-dev
description: >
  Ratchet (round-dev) — universal round-based software development workflow manager for
  Antigravity, Codex, Claude Code, and compatible agents. Equivalent triggers: `round-dev`
  and `ratchet`. Use when initializing a structured AI development workflow in any
  repository (`init` / `re-init`), starting a new development round, discussing
  requirements before coding, executing scoped tasks via domain subagents, reporting
  changes, iterating on user review feedback, or closing a round to automatically
  distill lessons learned and user preferences.
---

# Ratchet (`round-dev`) — Universal Round-Based Development Workflow

Manage software iteration as a clean, stateful loop: **Discuss -> Charter -> Execute -> Report -> Review Loop -> Close & Distill**.
The user never has to hand-write spec documents; everything flows naturally through conversation while durable state, changelogs, and long-term rules live in `.ratchet/`.

- **Language adaptation:** This skill is authored in English for reliable instruction following. Communicate with the user and write human-facing summaries, charters, changelogs, and reports in whatever language the user is using.
- **Equivalent triggers:** `round-dev` and `ratchet` are completely equivalent aliases (`/round-dev`, `$round-dev`, `/ratchet`, `$ratchet`, or natural-language invocation across Google Antigravity, OpenAI Codex, Claude Code, and Cursor).

---

## 1. Mandatory Stage Indicator (Every Response)

Start **every** response under this skill with a single-line status banner on Line 1 so the user always knows the exact workflow stage:

- During initialization:
  `> **[ratchet] INIT | Workspace Setup** — _Next: confirm detected setup -> scaffold files_`
- During an active round:
  `> **[ratchet] Round XX | Stage N/6: <STAGE>** — _<short next-step hint>_`
- During review iterations (Iteration 2+):
  `> **[ratchet] Round XX | Stage 5/6: REVIEW (Iter K)** — _Reply with feedback to iterate, or confirm done -> CLOSE_`
- When idle between rounds:
  `> **[ratchet] IDLE | Last: Round XX** — _Describe your next goal to start Round YY_`

Valid stages: `1/6 DISCUSS` · `2/6 CHARTER` · `3/6 EXECUTE` · `4/6 REPORT` · `5/6 REVIEW` · `6/6 CLOSE`.

---

## 2. Entrypoint & State Routing

Whenever this skill is invoked (via `/ratchet`, `$ratchet`, `/round-dev`, `$round-dev`, or natural language):

1. Check whether `.ratchet/state.md` exists in the repository root.
   - **If missing** (or if the user explicitly asks to initialize / `init` / `re-init`): read `references/00-init-protocol.md` and run **INIT**.
2. **If `.ratchet/state.md` exists**, read it first, along with `.ratchet/project-profile.md`, `.ratchet/rules/preferences.md`, and `.ratchet/rules/lessons.md`.
3. Route by user intent and current state:
   - `init` / `re-init` -> Read `references/00-init-protocol.md`.
   - `status` -> Print the stage banner + a concise summary of `state.md` and current round progress.
   - `rules` -> Summarize active entries in `.ratchet/rules/preferences.md` and `lessons.md` (and apply any edits the user requests).
   - State is `IDLE` (or user starts a new goal) -> Increment round number, move state to `DISCUSS`, and read `references/01-discuss-and-charter.md`.
   - State is `DISCUSS`:
     - Still clarifying or revising scope -> Follow `references/01-discuss-and-charter.md`.
     - User confirms the plain-language summary -> Move to `CHARTER`, write `01-charter.md`, then immediately transition to `EXECUTE` (`references/02-execute-and-report.md`).
   - State is `CHARTER` or `EXECUTE` -> Read `references/02-execute-and-report.md` and complete pending tasks, then output `REPORT` and move to `REVIEW`.
   - State is `REVIEW`:
     - User reports issues, requests changes, or gives critique -> Follow the iteration loop in `references/03-review-and-close.md` (log feedback -> `EXECUTE` Iter K+1 -> `REPORT` -> `REVIEW`).
     - User approves ("OK", "looks good", "done", "satisfied", etc.) -> Move to `CLOSE` and follow `references/03-review-and-close.md`.

---

## 3. Hard Gates & Non-Negotiable Rules

1. **No code edits in `DISCUSS`:** Never edit source files while in `DISCUSS`. Only after the user explicitly confirms the plain-language summary may you write `01-charter.md` and enter `EXECUTE`.
2. **Respect protected paths:** Never edit generated build artifacts, vendored code, or reference demos listed under Protected Paths in `.ratchet/project-profile.md` or `AGENTS.md`.
3. **Keep the orchestrator clean:** Act as the orchestrator in the main conversation. Delegate source code reading/editing and verbose test debugging to domain subagents whenever the runtime supports subagents (see `references/02-execute-and-report.md`).
4. **Always verify before reporting:** Run the repository's configured verification/build commands from `project-profile.md` before presenting any `REPORT`. Never claim a check passed without running it.
5. **Direct write + transparent report on `CLOSE`:** When closing a round, write newly distilled rules directly into `.ratchet/rules/lessons.md` and `preferences.md` (strictly enforcing the **120-line cap** per file), then list every added/modified/pruned rule in the Closing Report. If the user disagrees with any entry, adjust it immediately.
6. **Persist state on every transition:** Update `.ratchet/state.md` immediately whenever the stage, iteration counter, or active round changes so a brand-new conversation can resume seamlessly.

---

## 4. Reference Map

Load only the reference file needed for the current phase:

- `references/00-init-protocol.md` — Repository profiling, `.gitignore` creation/update for `.ratchet/`, `AGENTS.md`/`CLAUDE.md`/`GEMINI.md` managed-block injection, dynamic subagent generation, `.ratchet/` scaffolding.
- `references/01-discuss-and-charter.md` — Requirement discovery, plain-language summary gate, writing `01-charter.md`.
- `references/02-execute-and-report.md` — Subagent delegation payload, parallelism safety, fallback when subagents are unavailable, verification, and `02-changelog.md` reporting.
- `references/03-review-and-close.md` — Review iteration loop, root-cause logging, automatic rule distillation, 120-line pruning, and closing report.
- `assets/` — Reusable templates for instruction files, subagent role files, and `.ratchet/` workspace files.
