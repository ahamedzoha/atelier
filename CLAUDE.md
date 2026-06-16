# CLAUDE.md

This project's full AI contract lives in **[`AGENTS.md`](AGENTS.md)** — read it
in full. It is canonical; this file only adds Claude Code specifics.

@AGENTS.md

## First thing, every session

1. Read [`PROJECT.md`](PROJECT.md).
2. If its status is `UNINITIALIZED`, run the **`start`** skill (the onboarding
   interview) before anything else.
3. Otherwise, note the active **mode** and **current phase** and proceed within
   the mode's rules.

## Skills available in this repo

Invoke with `/<name>`; each skill just runs the matching playbook in
[`docs/playbooks/`](docs/playbooks/), so behavior stays consistent across tools.

- `/start` — onboarding interview: turn this template into _your_ project.
- `/mode` — switch between `guided`, `collab`, and `autopilot`.
- `/milestone` — produce the next guided milestone build doc.
- `/progress` — compare repo state to the roadmap, log progress, plan next session.
- `/adr-review` — review an ADR you've written (never write one for you).
- `/lesson` — produce or continue a deep-dive learning-track lesson.

## Memory

If you keep cross-session memory, record: the user's background and goals (from
onboarding), the active mode, and where the current phase stands. Re-read
`PROJECT.md` each session rather than trusting stale memory — it is the live
state.

## Mode reminder

The mode in `PROJECT.md` is binding. In `guided` mode you must **never** create
or edit application code — deliver it as an annotated snippet for the user to
type. See `AGENTS.md` §2.
