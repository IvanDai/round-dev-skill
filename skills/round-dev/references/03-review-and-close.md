# Phases 5 & 6: Review Loop (`REVIEW`) & Round Closure (`CLOSE`)

## Phase 5: `REVIEW` (Iterative Feedback Loop)

When the user responds during `REVIEW`:

### Case A: User Requests Fixes, Tweaks, or Reports Bugs
1. **Log feedback before coding:** Append a `### Feedback on Iteration K` block to `.ratchet/rounds/Round_XX/02-changelog.md` containing:
   - **User Feedback:** Concise summary of what the user disliked or found broken
   - **Root Cause Category:** Classify briefly (e.g., `misunderstood requirement`, `missed edge case`, `broke existing behavior`, `style/UX preference`, `hotspot file regression`) — this fuels automatic lesson distillation in `CLOSE`.
2. **Increment iteration:** Update `.ratchet/state.md` to `stage: EXECUTE`, `iteration: K+1`.
3. **Scoped fix:** Dispatch only the affected domain subagent(s) with the exact feedback and updated constraints, run verification, append `## Iteration K+1` to `02-changelog.md`, set `stage: REVIEW`, and present the updated `REPORT`.
4. **Scope-creep guard:** If the user introduces a completely unrelated major feature mid-review, briefly flag it and ask whether to fold it into the current round or queue it for the next round.

### Case B: User Approves the Round
Recognize natural approval signals ("OK", "looks good", "done", "satisfied", "ship it", "可以了", "满意", "结束这轮", etc.) and immediately run Phase 6 (`CLOSE`).

---

## Phase 6: `CLOSE` (Retrospective, Auto-Distillation & Handoff)

Execute all steps directly without making the user fill out forms:

### Step 1: Finalize Round Records
1. Append a concise `## Round Summary` to `.ratchet/rounds/Round_XX/02-changelog.md`:
   - Final delivered outcomes
   - Total iterations taken
   - Files touched overall
2. If `.ratchet/project-profile.md` specifies a top-level milestone log (e.g., `docs/DevRecords.md`), append a **3–5 line** round summary there (do not dump raw diffs).
3. If the round changed module boundaries, data flows, build pipeline, or added/removed major files:
   - Update the project's architecture doc (if configured in `project-profile.md`).
   - Update `.ratchet/project-profile.md` (and affected `.ratchet/agents/worker-*.md` allowlists if new folders were introduced).

### Step 2: Distill & Directly Write Long-Term Rules
Review the entire round (`01-charter.md`, all `Feedback on Iteration K` blocks, and user remarks from `DISCUSS`/`REVIEW`):

1. **Extract Mistakes -> `.ratchet/rules/lessons.md`**
   - Only record **reusable, preventative lessons** (skip one-off typos or trivial fixes).
   - Every entry MUST follow the strict atomic format:
     ```markdown
     - **[<Domain or Global> | YYYY-MM-DD | Round_XX]** <What went wrong and why.>
       - **Rule:** <Concrete preventative action for future rounds.>
     ```
2. **Extract Preferences -> `.ratchet/rules/preferences.md`**
   - Record durable user preferences surfaced during the round (UX taste, code style, architectural bias, communication style, non-negotiable constraints).
   - Format:
     ```markdown
     - **[<Domain or Global>]** <Clear, actionable preference statement.>
     ```
3. **Enforce the 120-Line Hard Cap (Mandatory)**
   - Check the line count of both `lessons.md` and `preferences.md` after drafting updates.
   - If either file exceeds **120 lines**:
     - Merge overlapping or similar rules into a single sharper rule.
     - Remove rules that are now permanently enforced by automated checks or code refactors.
     - Keep both files strictly `<= 120` lines.
4. **Write directly** to `.ratchet/rules/lessons.md` and `.ratchet/rules/preferences.md`.

### Step 3: Reset State & Present Closing Report
1. Update `.ratchet/state.md`:
   - `stage: IDLE`
   - `last_completed_round: Round_XX`
   - `next_round: Round_YY`
   - `iteration: 0`
   - Clear active task list.
2. Output the **Closing Report** starting with the `6/6 CLOSE` banner:
   - **Round Completed:** 2–4 bullet summary of what shipped + total iterations.
   - **Docs Updated:** List of updated logs/architecture/profile files.
   - **Auto-Recorded Rules (Written to `.ratchet/rules/`):**
     - Clearly list every entry **added**, **updated**, or **pruned** in `lessons.md` and `preferences.md` (or state "None this round" if nothing new warranted recording).
     - Explicitly note: *"These have been saved directly. Tell me if you want any rule reworded or removed."*
   - **Optional Git Suggestion:** Suggest a clean commit/tag message (only execute git commit/tag if the user asks).
   - **Next Step:** Invite the user to describe their idea whenever ready for `Round_YY`.
