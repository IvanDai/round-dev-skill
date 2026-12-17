# Phases 1 & 2: Requirement Discussion (`DISCUSS`) & Charter (`CHARTER`)

## Phase 1: `DISCUSS` (Zero Code Edits Allowed)

### Silent Context Loading
Before replying to the user's new request, silently read:
- `.ratchet/project-profile.md`
- `.ratchet/rules/preferences.md`
- `.ratchet/rules/lessons.md`
- The project's architecture doc (if listed in `project-profile.md`)

Do **not** dump raw file contents back to the user; simply let them inform your questions and guardrails.

### Conversational Alignment
1. Update `.ratchet/state.md`: set `stage: DISCUSS`, `current_round: <NN>`, `iteration: 0`.
2. Understand what the user truly wants to achieve, not just literal implementation guesses.
3. Ask **only high-leverage clarifying questions** (maximum 3–5 concise questions per turn) covering:
   - Ambiguous UX, visual behavior, or edge cases
   - Trade-offs when multiple approaches exist (offer a clear recommended default for each)
   - Explicit boundaries (what should NOT change)
4. If the user's request is already crystal clear and unambiguous, skip unnecessary back-and-forth and go straight to presenting the **Plain-Language Summary**.

### The Plain-Language Summary Gate
Before writing any code, always present a **Plain-Language Summary** (no jargon wall, written in the user's language) with four compact parts:

1. **Goal (What changes for you):** 2–5 concrete bullet points describing observable behavior or outcomes.
2. **Out of Scope (What we won't touch):** Explicitly list adjacent areas left intact to prevent scope creep.
3. **High-Level Plan & Risk Notes:** Which domains/subagents will act, and any hotspot files or known lessons being guarded against.
4. **How You'll Verify It:** The exact visual/functional checks the user will perform after execution.

End by asking the user to confirm (or adjust any point) before locking the Charter and starting execution.

---

## Phase 2: `CHARTER` (Lock Scope & Split Tasks)

Triggered **only** after the user confirms the Plain-Language Summary.

1. Create directory `.ratchet/rounds/Round_XX/` (zero-padded, e.g., `Round_01`, `Round_02`).
2. Write `.ratchet/rounds/Round_XX/01-charter.md` using `assets/templates/charter.md`, containing:
   - **Plain-Language Summary** (verbatim or cleaned version of what the user confirmed)
   - **Technical Task Breakdown:** 1–5 atomic tasks (`Task A`, `Task B`, ...). Each task specifies:
     - Assigned subagent role (from `.ratchet/agents/worker-*.md`)
     - Exact file allowlist (files permitted to be edited)
     - Cross-module interface contract (if tasks interact)
     - Execution mode (`sequential` or `parallel-safe` — parallel ONLY if file allowlists are strictly disjoint)
     - Concrete acceptance & verification criteria
3. Create `.ratchet/rounds/Round_XX/02-changelog.md` initialized from `assets/templates/changelog.md`.
4. Update `.ratchet/state.md` to `stage: EXECUTE`, `iteration: 1`, listing active tasks.
5. **Do not pause unnecessarily after writing the charter** — immediately proceed to `references/02-execute-and-report.md` to execute Iteration 1.
