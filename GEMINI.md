# GEMINI.md

This project's full AI contract lives in **[`AGENTS.md`](AGENTS.md)**. Read it
in full and treat it as canonical — this file only orients you.

## First thing, every session

1. Read [`PROJECT.md`](PROJECT.md).
2. If its status is `UNINITIALIZED`, this is a freshly cloned template. Greet the
   user and run the onboarding interview in
   [`docs/playbooks/start.md`](docs/playbooks/start.md) before anything else.
3. Otherwise, note the active **mode** (in `PROJECT.md`) and obey its rules
   (`AGENTS.md` §2), and note the **current phase**.

## The mode is binding

This repo dials how much code you write, from `guided` (you write none — docs
only) through `collab` to `autopilot` (you write it all, and teach as you go).
Read the current mode from `PROJECT.md` every session. In `guided` mode, **never**
edit application source — deliver code as annotated snippets the user types in.

## Commands

Repo commands live in `.gemini/commands/*.toml` and each runs a playbook from
[`docs/playbooks/`](docs/playbooks/): `/start`, `/mode`, `/milestone`,
`/progress`, `/adr-review`. You can also just ask for any of them by name and
read the matching playbook file.
