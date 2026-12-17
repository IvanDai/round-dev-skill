<!-- RATCHET:START -->
## Managed Workflow: `ratchet` (`round-dev`)

This repository supports the `ratchet` round-based development workflow (`ratchet` and `round-dev` triggers are equivalent).

### Mandatory Rules (When `.ratchet/` Is Present)
1. **Read before acting:** If `.ratchet/` exists in this workspace, read these files before proposing changes or editing code:
   - `.ratchet/state.md`
   - `.ratchet/project-profile.md`
   - `.ratchet/rules/preferences.md`
   - `.ratchet/rules/lessons.md`
2. **Protected paths:** Never directly edit files listed under `Protected / Read-Only Paths` in `.ratchet/project-profile.md`.
3. **Hotspot caution:** For files listed under `Hotspot Files` in `.ratchet/project-profile.md`, make minimal, surgical edits only; never perform opportunistic refactors outside the approved round charter.
4. **Verification gate:** Always run the verification/build command(s) in `.ratchet/project-profile.md` after modifying source code and report the exact outcome.
5. **Domain boundaries:** When acting as a domain worker, obey the allowlist and constraints in `.ratchet/agents/worker-<domain>.md`.
<!-- RATCHET:END -->
