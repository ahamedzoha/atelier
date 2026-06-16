# docs/ — how this workspace is organized

This folder _is_ the project's brain. Here's what lives where.

| Path                                   | What it is                                                          |
| -------------------------------------- | ------------------------------------------------------------------- |
| [`methodology.md`](methodology.md)     | The why behind everything. Read once.                               |
| [`MODES.md`](MODES.md)                 | The code-generation dial (`guided` / `collab` / `autopilot`).       |
| [`CUSTOMIZE.md`](CUSTOMIZE.md)         | Set the template up by hand (the no-AI path).                       |
| [`progress.md`](progress.md)           | Your roadmap (phases → milestones) and dated session log.           |
| [`learning-debt.md`](learning-debt.md) | Deferred deep dives — depth you chose to schedule for later.        |
| [`design/system-design.md`](design/system-design.md) | Living source of truth for what you're building.      |
| [`adr/`](adr/README.md)                | Decision log — one ADR per significant choice. You write these.     |
| [`milestones/`](milestones/README.md)  | Build guides, one per step, in the six-part format.                 |
| [`tracks/`](tracks/README.md)          | Optional deep-dive mini-courses on hard subjects.                   |
| [`playbooks/`](playbooks/README.md)    | The reusable workflows your AI mentor runs (`start`, `milestone`…). |

## The loop you'll repeat

1. **`/start`** once, to turn this template into your project.
2. **`/milestone`** to get the next build guide → build it → **verify** it.
3. **`/progress`** to log the win and line up what's next.
4. Write an **ADR** whenever you make a real decision; **`/adr-review`** it.
5. Pull from **`learning-debt.md`** / spin up a **track** when you want to go deep.
6. Change **mode** anytime the work calls for more or less hand-building.

Everything here is plain Markdown — readable by you and by any AI tool, with no
lock-in.
