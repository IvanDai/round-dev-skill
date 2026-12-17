<div align="center">

<img src="../assets/banner.png" alt="Ratchet — Stateful 6-Stage Engineering Loop for AI Coding Agents" width="100%" />

<p>
  <a href="../README.md">简体中文</a> · <strong>English</strong>
</p>
<p>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT-E05A2B?style=flat-square" alt="License: MIT" /></a> <img src="https://img.shields.io/badge/Agent%20Skills-SKILL.md-18181B?style=flat-square" alt="Agent Skills" />
</p>

</div>

> **round-dev-skill (Ratchet)** is a stateful, round-based development workflow skill for AI coding agents (primary trigger `round-dev`, with `ratchet` as a fully equivalent alias).
>
> - Turns messy, ad-hoc AI coding sessions into clean, repeatable rounds—clicking forward like a ratchet wrench without slipping back.
> - Tell it what you want to build in plain language, and it guides each iteration through a 6-stage loop (`DISCUSS -> CHARTER -> EXECUTE -> REPORT -> REVIEW -> CLOSE`).
> - Zero hand-written docs: scope, progress, and review logs stay local in `.ratchet/`, and each closing round distills mistakes and preferences into a bounded 120-line long-term memory.

## 🛠️ Installation

### 1. Agent Auto-Install

Send this sentence to **Codex**, **Antigravity**, or **Claude Code**, and the agent will fetch `docs/INSTALL.md` from this repository and install the skill automatically:

```text
Fetch and follow docs/INSTALL.md from GitHub repo IvanDai/round-dev-skill to install the round-dev skill
```

#### Codex Built-in Installer

```text
$skill-installer IvanDai/round-dev-skill (skills/round-dev)
```

### 2. CLI Install (`npx skills`)

```bash
# Global install (available across all repositories)
npx skills add IvanDai/round-dev-skill -g

# Project-only install
npx skills add IvanDai/round-dev-skill
```

#### Target a Specific Agent

```bash
npx skills add IvanDai/round-dev-skill -g -a codex
npx skills add IvanDai/round-dev-skill -g -a antigravity
npx skills add IvanDai/round-dev-skill -g -a claude-code
```

### 3. Manual Copy

Clone `IvanDai/round-dev-skill` and copy `skills/round-dev/` into your agent's skills directory (running `init` for the first time will automatically create the sibling `ratchet` alias folder):

| Agent | Project-Scoped Path | Global Path | Trigger |
| :--- | :--- | :--- | :--- |
| **Google Antigravity** | `.agents/skills/round-dev/` | `~/.gemini/config/skills/round-dev/` | `/round-dev`, `/ratchet`, or natural language |
| **OpenAI Codex** | `.agents/skills/round-dev/` | `~/.agents/skills/round-dev/` | `$round-dev`, `$ratchet`, or `/skills` |
| **Claude Code** | `.claude/skills/round-dev/` | `~/.claude/skills/round-dev/` | `/round-dev`, `/ratchet`, or natural language |
| **Cursor / Others** | `.agents/skills/round-dev/` | `~/.agents/skills/round-dev/` | `/round-dev`, `/ratchet`, or natural language |

## 🚩 Core Workflow

Everyday AI coding usually runs into three recurring problems:

1. **Premature edits:** The agent starts rewriting files before requirements and boundaries are aligned, touching unrelated code along the way.
2. **Context degradation:** Long threads fill up with large source files and noisy test logs, making regressions more likely over time.
3. **Repeated mistakes:** Every fresh chat forgets your coding style, UX preferences, and past edge cases, forcing you to repeat yourself.

`round-dev` (`ratchet`) keeps things simple by turning development into discrete **rounds**, each running through a 6-stage loop. You never write PRDs by hand—just talk naturally. The agent aligns on scope first, delegates scoped edits with real verification checks, and distills mistakes and preferences into long-term repo rules. Initialize a repository once and you are ready to work.

```mermaid
flowchart LR
    INIT["INIT (once per repo)<br/>Profile · .gitignore · AGENTS.md · Subagents"] --> DISCUSS

    subgraph ROUND ["Per Development Round"]
        direction LR
        DISCUSS["1/6 DISCUSS<br/>No code edits<br/>Plain-language summary"]
        CHARTER["2/6 CHARTER<br/>Lock scope &<br/>file allowlists"]
        EXECUTE["3/6 EXECUTE<br/>Domain subagents<br/>+ build/test check"]
        REPORT["4/6 REPORT<br/>Changelog +<br/>test checklist"]
        REVIEW["5/6 REVIEW<br/>Feedback loop<br/>Iter 1 -> K"]
        CLOSE["6/6 CLOSE<br/>Distill rules<br/>(<= 120 lines)"]

        DISCUSS -->|Confirm| CHARTER --> EXECUTE --> REPORT --> REVIEW
        REVIEW -->|Changes requested| EXECUTE
        REVIEW -->|Approved| CLOSE
    end

    CLOSE -.->|"Persisted to .ratchet/rules/"| DISCUSS
```

### Core Highlights

- Every response starts with a one-line stage indicator so current state stays visible across turns and fresh sessions:

```markdown
> **[ratchet] Round 03 | Stage 5/6: REVIEW (Iter 2)** — _Reply with feedback to iterate, or confirm done -> CLOSE_
```

- **No code edits during `DISCUSS`:** Align on what changes, what stays untouched, and how to verify in plain language before any file is edited.
- **Scoped domain subagents:** `init` partitions the repo into 2–4 domain workers (`worker-ui`, `worker-core`, etc.) with explicit file allowlists and protected paths; degrades smoothly when native subagents are unavailable.
- **Verification before reporting:** Configured build, test, or typecheck commands in `.ratchet/project-profile.md` must run before every `REPORT`.
- **Bounded long-term memory:** Closing a round distills root causes into `.ratchet/rules/lessons.md` and durable preferences into `preferences.md`, each capped at 120 lines.
- **Clean Git state:** `init` adds `.ratchet/` to `.gitignore` by default.

## 💡 Quick Start

### 1. Repository Initialization

Run `/round-dev init` (or `/ratchet init`; in Codex use `$round-dev init` / `$ratchet init`). The agent profiles your repo read-only—detecting build/test commands, protected paths, hotspot files, and proposed domain subagents—then scaffolds `.ratchet/`, updates `.gitignore`, and injects a managed block into `AGENTS.md` after you confirm.

**Re-initializing (`re-init`)**

When your directory layout changes significantly, build commands change, or you want to rebalance subagent domains, run `/round-dev re-init` (or `/ratchet re-init`). It refreshes the repo profile and subagent definitions while **preserving** all existing rules in `lessons.md` and `preferences.md`.

### 2. Entering the Loop

The recommended rhythm is lightweight: **one focused feature or fix = one clean chat = one Round**. Once a round closes, start a brand-new conversation for the next one—your project profile, round counter, and learned rules live in `.ratchet/`, so every fresh session picks up cleanly with zero context bloat.

1. **Discuss (`DISCUSS`):** Describe what you want in plain language (e.g., *"add a date filter to the list"*). **The agent will not touch any code yet**—it silently reads your project profile, preferences, and past lessons, asks 2–3 high-leverage clarifying questions only if needed, and presents a concise plain-language summary (what changes, what won't change, and how you'll verify it).
2. **Confirm & Ship (`CHARTER -> EXECUTE -> REPORT`):** Reply *"looks good, go ahead"*. The agent writes `01-charter.md`, dispatches scoped tasks to domain subagents, runs your build/test commands, logs changes to `02-changelog.md`, and gives you a concise summary plus a manual verification checklist.
3. **Test & Critique (`REVIEW`):** Walk through the checklist. Spot a bug or something that feels off? Just say so in chat. The agent logs the root cause, fixes only the affected domain in `Iter 2` / `Iter 3`, re-verifies, and reports back until you're happy.
4. **Close & Distill (`CLOSE`):** Say *"looks good, close this round"*. The agent distills lessons into `lessons.md` and preferences into `preferences.md` (kept under 120 lines) and lists every added or updated rule in the closing report so you can tweak or remove anything on the spot. Then open a fresh chat whenever you're ready for the next round.

See [walkthrough.md](walkthrough.md) for a full Round 01 transcript.

## 📚 Commands

> `round-dev` and `ratchet` are completely equivalent (in Codex, replace `/` with `$`).

| Command | Description |
| :--- | :--- |
| `/round-dev init` · `/ratchet init` | Profile repo, update `.gitignore`, inject `AGENTS.md` block, scaffold `.ratchet/` |
| `/round-dev re-init` · `/ratchet re-init` | Refresh repo profile and subagents while keeping existing rules |
| `/round-dev status` · `/ratchet status` | Show current round, stage, and active tasks from `.ratchet/state.md` |
| `/round-dev rules` · `/ratchet rules` | View or edit entries in `lessons.md` and `preferences.md` |

## 🔗 License

[MIT](../LICENSE) — IvanDai
