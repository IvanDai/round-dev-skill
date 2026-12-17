# Installing Ratchet (`round-dev`) — Agent Instructions

Follow these steps to install the `round-dev` skill from `IvanDai/round-dev-skill` and register its equivalent `ratchet` alias.

## 1. Detect Target Agent & Skills Directory

Determine which coding agent you are running in and choose the global skills directory (or the project-scoped directory if the user requested a local install):

| Agent | Global `<SKILLS_DIR>` | Project-Scoped `<SKILLS_DIR>` |
| :--- | :--- | :--- |
| **OpenAI Codex** | `~/.agents/skills` | `.agents/skills` |
| **Google Antigravity** | `~/.gemini/config/skills` (fallback: `~/.agents/skills`) | `.agents/skills` |
| **Claude Code** | `~/.claude/skills` | `.claude/skills` |
| **Cursor / Other `SKILL.md` Agents** | `~/.agents/skills` | `.agents/skills` |

## 2. Install `round-dev` via CLI (Preferred) or Git

### Option A: `npx skills` (if Node.js / `npx` is available)

```bash
npx skills add IvanDai/round-dev-skill -g
```

### Option B: Direct Git Clone + Copy (fallback if `npx` is unavailable)

```bash
TMP_DIR="$(mktemp -d)"
gh repo clone IvanDai/round-dev-skill "$TMP_DIR/round-dev-skill" -- --depth 1 || git clone --depth 1 git@github.com:IvanDai/round-dev-skill.git "$TMP_DIR/round-dev-skill"
mkdir -p "<SKILLS_DIR>"
rm -rf "<SKILLS_DIR>/round-dev"
cp -R "$TMP_DIR/round-dev-skill/skills/round-dev" "<SKILLS_DIR>/round-dev"
rm -rf "$TMP_DIR"
```

Replace `<SKILLS_DIR>` with the path from Step 1 (for example, `~/.agents/skills`).

## 3. Create Equivalent `ratchet` Alias Folder

Create `<SKILLS_DIR>/ratchet/SKILL.md` right next to `<SKILLS_DIR>/round-dev/` so `/ratchet` (and `$ratchet`) is completely equivalent to `/round-dev` (and `$round-dev`):

```bash
mkdir -p "<SKILLS_DIR>/ratchet"
cat << 'EOF' > "<SKILLS_DIR>/ratchet/SKILL.md"
---
name: ratchet
description: >
  Alias for `round-dev` (Ratchet) — universal round-based software development workflow
  manager. Completely equivalent to `/round-dev` or `$round-dev`.
---

# ratchet (Alias for `round-dev`)

This skill is a 100% equivalent alias for `round-dev`. Immediately load and follow
`../round-dev/SKILL.md` verbatim for the user's request.
EOF
```

## 4. Verify Installation

Confirm both `SKILL.md` files exist and are readable:

```bash
ls -la "<SKILLS_DIR>/round-dev/SKILL.md" "<SKILLS_DIR>/ratchet/SKILL.md"
```

## 5. Report to User

Tell the user:
1. Where `round-dev` and its equivalent `ratchet` alias were installed.
2. To reload skills or start a new session if the skill does not appear immediately.
3. How to initialize any repository: `/round-dev init` or `/ratchet init` (Antigravity / Claude Code), or `$round-dev init` / `$ratchet init` (Codex).
