# Playbook: `mode` — switch how much code the AI writes

**Goal:** change the active mode safely and make sure the user understands what
just changed.

Run when the user says things like "set mode to collab", "switch to autopilot",
"let me write the code myself", "just build it for me", or asks what the modes
are.

---

## Steps

1. **Read** the current mode from `PROJECT.md`.
2. If the user named a target mode, **confirm the trade-off in one line** so the
   change is intentional:
   - → `guided`: "You'll write all the app code from now on; I'll write build
     guides and challenges. Stickiest, slowest."
   - → `collab`: "I'll handle boilerplate and config; you build the interesting
     core. Balanced."
   - → `autopilot`: "I'll write the code and explain as I go; you review and
     steer. Fastest — I'll log any deep-dives I skip to `docs/learning-debt.md`."
3. **Update `PROJECT.md`** — change the `Mode` field in the at-a-glance table and
   the `**Current mode:**` line. Nothing else stores the mode; this file is the
   single source.
4. **Confirm** the new rules in one or two lines, and note that mid-milestone the
   change applies from here forward (don't retroactively rewrite finished work).

## Notes

- Mode can change as often as the user likes — even per milestone. A common,
  healthy pattern: `autopilot` for boring infra, `guided` for the parts they
  actually want to learn.
- Full mode definitions and philosophy: [`docs/MODES.md`](../MODES.md).
- If the user is unsure, recommend `guided` for anything that's a stated learning
  goal, and `collab`/`autopilot` for plumbing they don't care to master.
