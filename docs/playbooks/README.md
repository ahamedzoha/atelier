# Playbooks

These files are the **single source of truth** for what each AI command does.
Every tool wrapper — Claude Code skills (`.claude/skills/`), Cursor commands
(`.cursor/commands/`), Gemini commands (`.gemini/commands/`) — is a thin pointer
that says "run the matching playbook here." Edit the playbook, not the wrapper,
so behavior stays identical across every tool.

If your AI tool has no command system, you don't need one: just say _"run the
milestone playbook"_ (or any name below) and point the agent at the file.

| Playbook                          | Command        | What it does                                              |
| --------------------------------- | -------------- | --------------------------------------------------------- |
| [`start.md`](start.md)            | `/start`       | Onboarding interview — turn this template into your project |
| [`mode.md`](mode.md)              | `/mode`        | Switch between `guided` / `collab` / `autopilot`          |
| [`milestone.md`](milestone.md)    | `/milestone`   | Produce the next six-part build guide                     |
| [`progress.md`](progress.md)      | `/progress`    | Locate yourself, log the session, plan what's next        |
| [`adr-review.md`](adr-review.md)  | `/adr-review`  | Review a decision record you wrote (never write it for you) |
| [`lesson.md`](lesson.md)          | `/lesson`      | Produce or continue a deep-dive learning-track lesson     |

## Adding your own playbook

1. Write `docs/playbooks/<name>.md` describing the workflow.
2. (Optional) Add a wrapper in each tool dir you use, pointing back here.
3. Add a row to the table above.
