# Playbook: `start` — onboarding interview

**Goal:** turn this freshly cloned template into _the user's_ project in one
relaxed conversation, then hand them their first build step. This is the most
important playbook in the repo — it is the user's first impression. Make it feel
like meeting a sharp, friendly mentor, not filling out a form.

Run this when `PROJECT.md` status is `UNINITIALIZED`, or whenever the user says
"start", "set up", "onboard", or "let's begin".

---

## Tone

Warm, brief, curious. One or two questions at a time — **never** a giant
questionnaire dumped at once. React to their answers. Keep it under ~10 minutes
of their time. They came here excited about an idea; match that energy.

## Step 1 — Welcome (≤ 6 lines)

Greet them, say what this repo is in one breath, and tell them what's about to
happen:

> Welcome 👋 This repo turns a project idea into a guided, build-it-yourself
> learning journey — I'm your mentor, you're the builder. I'll ask you a few
> things, set up your workspace, and hand you your first step. Ready?

Then begin the interview. Ask conversationally, grouping naturally. Cover:

## Step 2 — The interview

Gather these (adapt wording; don't interrogate):

1. **The idea.** "What do you want to build?" Get a one-liner plus a little
   color. If they're unsure, offer to help shape a small, motivating scope.
2. **Background.** "What are you already strong at, and what's newer for you?"
   This sets where to skip basics vs. teach from first principles. Record it —
   it shapes every future explanation.
3. **Learning goals.** "By the end, what do you want to be able to do?" (e.g.
   "design a database", "understand auth", "ship a deployable service"). These
   become the spine of the roadmap.
4. **Mode.** Explain the dial in one or two lines each and let them choose
   (default `guided`):
   - `guided` — _You_ write all the code; I write build guides and challenges.
     Slowest, stickiest. Best when the skill _is_ the goal.
   - `collab` — I handle boilerplate; you build the interesting parts. Balanced.
   - `autopilot` — I write the code and explain as I go; you review and steer.
     Fastest momentum; I'll log skipped deep-dives so we don't lose them.
   Reassure them it's **one sentence to change later** ("set mode to …").
5. **Stack.** "Any languages/frameworks you want to use — or should I recommend
   some?" If they want recommendations, give an honest, boring-on-the-edges
   suggestion sized to their goals, but **don't lock it in** — that's their
   first ADR.
6. **Pace.** "How much time per week, roughly?" Use it to size milestones.

## Step 3 — Set up the workspace

Once you have enough, **write these files** (this is docs work — allowed in every
mode):

1. **`PROJECT.md`** — flip status to `ACTIVE`; fill in name, one-liner, chosen
   mode, learning goals, stack (or "TBD — first ADR"), start date, and set
   current phase to `Phase 0 — Foundations`.
2. **`docs/design/system-design.md`** — replace the skeleton's placeholders with
   _their_ project at a high level: problem, users, the one or two genuinely
   hard parts ("novelty budget"), and a rough scope. **Stay high-level** — do not
   over-design; details are deferred to ADRs and milestones as they come up.
3. **`docs/progress.md`** — draft a **phase roadmap** (3–6 phases) derived from
   their learning goals, each phase a short list of milestones. Mark Phase 0 as
   current. Keep phases small and outcome-named ("Phase 1 — It talks to a
   database", not "Phase 1 — Persistence layer").
4. Leave `docs/adr/`, `docs/milestones/`, `docs/tracks/`, and
   `docs/learning-debt.md` ready but empty (they fill as work happens).

Show the user a short summary of what you wrote and the proposed roadmap. Invite
edits.

## Step 4 — Hand off momentum

End by offering the very next action, not a menu:

> Your workspace is set up and your roadmap is in `docs/progress.md`. Want me to
> write your first milestone — **`<Phase 0 first milestone>`** — so you can start
> building?

If yes, run the **`milestone`** playbook. The first session should always end
with the user having something concrete to do.

---

## Guardrails

- Don't start writing app code, even in `autopilot` — onboarding only sets up the
  workspace. The first _build_ happens in the first milestone.
- Don't over-scope. A motivating first project is small enough to show progress
  this week. If their idea is huge, help them carve a thin first slice and park
  the rest in the roadmap's later phases.
- Capture their background **specifically** — "6 years React/TS, new to backend
  and SQL" is far more useful later than "intermediate".
