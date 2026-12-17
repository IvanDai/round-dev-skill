# Walkthrough: A Complete Round with Ratchet

This walkthrough shows how a real feature iteration flows from start to finish — **without writing a single spec doc by hand**.

---

## Step 0: One-Time `INIT`

> **You:** `/ratchet init`

> **[ratchet] INIT | Workspace Setup** — _Next: confirm detected setup -> scaffold files_
>
> I profiled this repository (read-only). Here is the proposed setup:
> - **Stack:** Next.js 15 + TypeScript + Tailwind CSS
> - **Verification:** `npm run build` · `npm test` · `npx tsc --noEmit`
> - **Protected Paths:** `.next/`, `dist/`, `package-lock.json`
> - **Hotspot Files:** `src/lib/editor-engine.ts` (44 KB — surgical edits only)
> - **Proposed Domain Subagents:**
>   | Role | Scope | Responsibility |
>   | :--- | :--- | :--- |
>   | `worker-ui` | `src/components/`, `src/app/` | Pages, layouts, interactive components |
>   | `worker-core` | `src/lib/`, `src/hooks/` | State, editor engine, business logic |
>   | `worker-api` | `src/app/api/`, `src/db/` | Route handlers, schemas, migrations |
>
> Confirm to create `.ratchet/`, add `.ratchet/` to `.gitignore`, and inject the managed block into `AGENTS.md` & `CLAUDE.md`?

> **You:** Looks good, go ahead.

---

## Step 1: `DISCUSS` (Zero Code Edits)

> **You:** Add keyboard shortcut `Cmd+K` to open a quick command palette for switching projects and toggling dark mode.

> **[ratchet] Round 01 | Stage 1/6: DISCUSS** — _Confirm the plain-language summary to lock Charter & start coding_
>
> **Plain-Language Summary**
> - **Goal (What changes for you):**
>   - Pressing `Cmd+K` (or `Ctrl+K` on Windows/Linux) opens a centered command palette overlay from any page.
>   - Typing filters projects in real time; pressing `Enter` navigates immediately.
>   - Includes a one-click "Toggle Theme (Light / Dark)" action.
>   - Pressing `Esc` or clicking outside closes the palette cleanly.
> - **Out of Scope (What we won't touch):**
>   - Existing sidebar navigation and user settings page remain untouched.
>   - No backend API or database schema changes.
> - **Plan & Guardrails:**
>   - `worker-ui` will build `CommandPalette.tsx` and mount it in `RootLayout`.
>   - Guarding against `Cmd+K` firing while typing inside rich-text inputs (`editor-engine.ts` stays untouched).
> - **How You'll Verify It:**
>   1. Press `Cmd+K` on the dashboard and filter a project name.
>   2. Trigger dark mode toggle and reload to confirm persistence.
>   3. Press `Cmd+K` inside a text input to confirm no accidental conflict.
>
> Ready to lock this Charter and execute?

> **You:** Confirmed, ship it.

---

## Step 2–4: `CHARTER` -> `EXECUTE` -> `REPORT`

Ratchet writes `.ratchet/rounds/Round_01/01-charter.md`, dispatches `worker-ui` with a strict file allowlist, runs `npx tsc --noEmit && npm run build`, logs `02-changelog.md`, and hands off for review:

> **[ratchet] Round 01 | Stage 5/6: REVIEW (Iter 1)** — _Reply with feedback to iterate, or confirm done -> CLOSE_
>
> **What Changed**
> - Added global command palette modal with keyboard navigation (`src/components/CommandPalette.tsx`).
> - Registered `Cmd/Ctrl+K` listener with input-focus guard (`src/hooks/useCommandPalette.ts`).
> - Mounted palette in app shell (`src/app/layout.tsx`).
>
> **Verification**
> - `npx tsc --noEmit` -> PASS · `npm run build` -> PASS
>
> **What to Check Now**
> 1. Press `Cmd+K` from any page and test arrow keys + `Enter`.
> 2. Toggle Light/Dark mode and verify theme persists on refresh.
> 3. Confirm `Esc` closes the palette cleanly.

---

## Step 5: `REVIEW` (Natural Critique -> Iter 2)

> **You:** Nice, but pressing `Cmd+K` doesn't auto-focus the search input on Safari, and the backdrop blur feels too heavy. Make it snappier.

Ratchet logs the feedback + root cause (`missed edge case` + `style/UX preference`) to `02-changelog.md`, runs `Iter 2` scoped strictly to `CommandPalette.tsx`, re-verifies, and reports back.

> **You:** Perfect now. Close this round.

---

## Step 6: `CLOSE` (The Ratchet Effect — Auto-Distilled Memory)

> **[ratchet] Round 01 | Stage 6/6: CLOSE** — _Round 01 complete. Describe your next goal to start Round 02._
>
> **Round Completed**
> - Shipped global `Cmd+K` command palette with project switcher and theme toggle (2 iterations).
>
> **Auto-Recorded Rules (Written to `.ratchet/rules/`)**
> - **Added to `lessons.md` (14 / 120 lines):**
>   - `[UI | 2026-12-17 | Round_01]` Relying solely on HTML `autoFocus` failed to focus modal inputs reliably in Safari.
>     - **Rule:** Explicitly call `inputRef.current?.focus()` inside a `requestAnimationFrame` when opening interactive modals.
> - **Added to `preferences.md` (11 / 120 lines):**
>   - `[UI]` Prefer crisp, lightweight modal backdrops (`backdrop-blur-sm` + snappy transitions) over heavy blur effects.
>
> _These have been saved directly. Tell me if you want any rule reworded or removed._
>
> **Suggested Commit:** `feat(ui): add Cmd+K command palette with project switch and theme toggle`
