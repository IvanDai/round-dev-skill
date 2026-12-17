# Phase 0: Repository Initialization (`INIT`)

Run this protocol when `.ratchet/` does not exist yet or when the user invokes `ratchet init` / `re-init`.

## Step 1: Profile the Repository (Read-Only)

Inspect the repository structure without modifying any files:

1. **Directory layout:** List top-level folders and source directories (`src/`, `app/`, `lib/`, `packages/`, `scripts/`, `docs/`, `tests/`, etc.).
2. **Tech stack & verification commands:** Inspect `package.json`, `pyproject.toml`, `Cargo.toml`, `Makefile`, `go.mod`, CI configs, or build scripts to identify:
   - Build command (e.g., `npm run build`, `node scripts/build.mjs`, `cargo build`)
   - Test / lint / typecheck command (if any; note if missing so you can recommend adding one)
3. **Protected / read-only paths:** Identify build output directories (`dist/`, `build/`, `out/`, `.next/`), reference demos (`demo/`, `examples/` if treated as snapshots), lockfiles, or vendor folders that agents must never edit directly.
4. **Hotspot files:** Flag source files larger than ~30 KB or ~800 lines that require extra caution (targeted edits only, no opportunistic refactors).
5. **Existing docs & agent configs:** Check for existing `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, architecture docs, changelogs/dev records, and `.gitignore`.

## Step 2: Design Domain Subagents (2–4 Roles)

Partition the repository's editable source code into **2 to 4 cohesive, minimally overlapping domains** based on actual directory boundaries.

- Examples:
  - Web/Game app: `worker-core` (engine/systems), `worker-assets` (data/assets/modes), `worker-ui` (UI/entry/build)
  - Full-stack app: `worker-backend`, `worker-frontend`, `worker-infra-qa`
  - Python ML/DSP project: `worker-core-algo`, `worker-data-eval`, `worker-tooling`
- Small repositories (< 8 source files) may use just 2 roles (`worker-impl` and `worker-qa`) rather than artificial splits.
- Every role must define:
  - **Allowed paths** (explicit directories/files)
  - **Forbidden paths** (protected dirs + other domains' core files unless explicitly authorized by a charter)
  - **Domain checklist** (specific invariants to verify)
  - **Verification command(s)**

## Step 3: Propose & Confirm Setup (Single Concise Turn)

Before writing files, present the `INIT` banner and a compact summary for user confirmation:

1. Detected tech stack, build/check commands, protected paths, and hotspot files.
2. Proposed subagent roles (table: Role Name | Scope | Key Responsibility).
3. Files that will be created/updated:
   - `.gitignore`: **Create if missing** and add `.ratchet/` by default so local workflow records stay out of Git commits (note that the user can opt out if they prefer tracking `.ratchet/` in Git).
   - `AGENTS.md`: Create new OR update managed block `<!-- RATCHET:START --> ... <!-- RATCHET:END -->` without touching existing content.
   - `CLAUDE.md` / `GEMINI.md` (if present, or if running inside Claude Code / Antigravity without an existing `CLAUDE.md`): Add a lightweight managed pointer block referencing `AGENTS.md` and `.ratchet/` so rules stay single-sourced.
   - `.ratchet/` (`state.md`, `project-profile.md`, `rules/preferences.md`, `rules/lessons.md`, `agents/worker-*.md`, `rounds/`).

*(If the user explicitly passed `--yes` or said "just initialize it directly", skip waiting and apply the default setup — including ignoring `.ratchet/` in `.gitignore` — then report everything created.)*

## Step 4: Scaffold Workspace

Once confirmed:

1. **Git ignore setup (Default ON unless user explicitly opted out):**
   - Check if `.gitignore` exists at the repository root.
   - If `.gitignore` does **not** exist, create `.gitignore`.
   - If `.ratchet/` (or `.ratchet`) is not already present in `.gitignore`, append:
     ```gitignore
     # ratchet local workflow workspace
     .ratchet/
     ```
2. Create `.ratchet/project-profile.md` from `assets/templates/project-profile.md`, filled with the real profiled data.
3. Create `.ratchet/state.md` from `assets/templates/state.md` (set `status: IDLE`, `current_round: 00`, `next_round: 01`).
4. Create `.ratchet/rules/preferences.md` and `.ratchet/rules/lessons.md` from `assets/templates/` (preserve existing content on `re-init`).
5. Generate each `.ratchet/agents/worker-<domain>.md` using `assets/subagent-template.md`.
6. Create `.ratchet/rounds/` directory.
7. Update root `AGENTS.md`:
   - If `AGENTS.md` does not exist: write a clean `AGENTS.md` containing a brief repository overview plus the managed block from `assets/agents-md-block.md`.
   - If `AGENTS.md` exists and already contains `<!-- RATCHET:START -->`: replace only the text between the `START` and `END` markers.
   - If `AGENTS.md` exists without markers: append the managed block at the end without altering existing lines.
8. Cross-agent instruction bridge (`CLAUDE.md` / `GEMINI.md`):
   - If `CLAUDE.md` exists (or if the user is running Claude Code and confirmed creating it), inject/update the lightweight managed pointer from `assets/instruction-pointer.md` without duplicating the full rules.
   - If `GEMINI.md` exists, inject/update the same managed pointer from `assets/instruction-pointer.md`.
9. Ensure equivalent `ratchet` skill alias exists in the local skills directory:
   - Locate the parent skills directory where `round-dev/` is installed (e.g., `~/.agents/skills/`, `~/.gemini/config/skills/`, `~/.claude/skills/`, `.agents/skills/`, or `.claude/skills/`).
   - If a sibling `ratchet/SKILL.md` does not yet exist there (and the directory is writable), create `ratchet/SKILL.md`:
     ```markdown
     ---
     name: ratchet
     description: >
       Alias for `round-dev` (Ratchet) — universal round-based software development workflow
       manager. Completely equivalent to `/round-dev` or `$round-dev`.
     ---

     # ratchet (Alias for `round-dev`)

     This skill is a 100% equivalent alias for `round-dev`. Immediately load and follow
     `../round-dev/SKILL.md` verbatim for the user's request.
     ```
   - Skip silently if the skills directory is read-only or outside workspace permissions.
10. Report completion with the `IDLE` banner and invite the user to describe their goal for **Round 01**.
