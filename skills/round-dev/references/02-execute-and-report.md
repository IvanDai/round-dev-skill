# Phases 3 & 4: Execution (`EXECUTE`) & Reporting (`REPORT`)

## Phase 3: `EXECUTE` (Orchestrator + Domain Subagents)

### Orchestrator Discipline
- Keep the main conversation context lean. Do not read full 50KB+ source files or paste long compiler/test logs into the main thread unless debugging a cross-domain failure.
- Follow the task order in `01-charter.md` (or the pending review fix list during Iteration 2+).

### Subagent Delegation Contract
When the runtime supports spawning subagents / worker agents (e.g., Codex subagents, Claude Code Task/Agent tool, Antigravity subagents):

1. Dispatch each task to a fresh subagent using the following scoped payload:
   - **Role spec:** Contents or path of `.ratchet/agents/worker-<domain>.md`
   - **Relevant rules:** Only the entries from `.ratchet/rules/preferences.md` and `lessons.md` relevant to this domain or marked `[Global]`
   - **Task brief:** The exact task block from `01-charter.md` (or the specific `REVIEW` feedback item), including its **file allowlist** and **forbidden paths**
   - **Mandatory verification:** The build/test command(s) from `.ratchet/project-profile.md`
   - **Required return format (concise):**
     1. Files modified (path + 1-line summary each)
     2. Key behavior/logic changes
     3. Verification command(s) run and exact pass/fail outcome
     4. Any caveats, assumptions, or unverified edge cases
2. **Parallel execution rule:** Launch two subagents in parallel **only** when their file allowlists have **zero overlap** and neither modifies shared hub files (e.g., central state stores, main entrypoints, shared schemas). Otherwise execute strictly sequentially.
3. **Failure handling:** If a subagent's verification fails, fix the issue inside that subagent (or a fresh retry of that same task) before moving to the next dependent task. Never hide failing checks.

### Fallback Protocol (When Native Subagent Spawning Is Unavailable)
If the current runtime does not provide a subagent tool:
- Execute one task at a time strictly adhering to that role's `.ratchet/agents/worker-<domain>.md` boundaries and file allowlist.
- Inspect only the targeted files/sections needed for the current task (avoid bulk-reading unrelated large files).
- If a round contains very heavy, independent work and context is getting crowded, you may offer the user a self-contained handoff command for a fresh session, but default to completing scoped tasks smoothly without making the user copy-paste.

### Final Round Verification
After all tasks in the current iteration finish:
- Run the repository's top-level verification/build command from `.ratchet/project-profile.md` to confirm integration passes cleanly.

---

## Phase 4: `REPORT` (Log & Hand Off for Review)

1. Append an `## Iteration K` section to `.ratchet/rounds/Round_XX/02-changelog.md` recording:
   - **Trigger:** Initial Charter execution (Iter 1) OR specific user feedback addressed (Iter 2+)
   - **Changes Made:** Grouped by task/module with exact file paths and concise behavioral summaries
   - **Verification Results:** Exact commands executed and pass/fail status
   - **Known Limits / Watchouts:** Anything not automatically testable (e.g., visual rendering, layout polish)
2. Update `.ratchet/state.md` to `stage: REVIEW` (keeping `iteration: K`).
3. Present a clean, user-friendly report with the **REVIEW** banner (since the user is now at the review checkpoint):
   - **What Changed:** Plain-language bullet list of actual changes (with file paths in parentheses)
   - **Verification:** One-line check result (e.g., build/tests passed)
   - **What to Check Now:** Concrete, numbered checklist of 2–4 things the user should test/inspect
   - Invite the user to give feedback/critique (to start Iter K+1) or confirm satisfaction (to run `CLOSE`).
