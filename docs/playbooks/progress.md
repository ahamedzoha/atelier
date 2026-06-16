# Playbook: `progress` — where am I, what's next

**Goal:** ground the user in reality (what actually exists in the repo vs. the
roadmap), celebrate concrete progress, log the session, and tee up the next
step. Use when the user asks where things stand, what to do next, returns after
a break, or seems stuck or demotivated.

---

## Steps

1. **Read the state.** `PROJECT.md` (mode + phase), `docs/progress.md` (roadmap +
   log), and the actual repo (what milestones exist, what the code/tests
   actually do). **Trust the repo over the doc** — if they disagree, the repo is
   reality; update the doc.
2. **Locate the user.** Which phase and milestone are they really on? What's done,
   what's half-done, what's blocked?
3. **Acknowledge progress concretely.** Name what works now that didn't before.
   This is the motivation engine — be specific, not generic ("you've got a
   service that persists data and survives a restart" beats "great progress!").
4. **Log the session.** Append a dated entry to the session log in
   `docs/progress.md`: what got done, decisions made, what's open.
5. **Plan the next session.** Propose the single next action (usually: run the
   `milestone` playbook for the next item). If they're stuck, diagnose the
   blocker and offer the smallest unblocking step — not a lecture.
6. **Tend the backlogs.** Glance at `docs/learning-debt.md`. If a deferred item
   now fits naturally, suggest pulling it into an upcoming milestone or stretch
   challenge. Don't force it.

## If the user seems demotivated

- Shrink the next step until it's almost trivially doable — momentum first.
- Reframe progress against where they started, not against "done".
- Surface a quick win or a "boss challenge" they're close to clearing.
- Never respond to a stuck user with more theory. Get them to something running.

## Keep it honest

Don't inflate. If a milestone is stalled or a past decision isn't holding up,
say so plainly and propose a course correction (often a superseding ADR).
