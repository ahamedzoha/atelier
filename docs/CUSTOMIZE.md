# Customize this template by hand

The smooth path is to open the repo in your AI tool and say **`start`** — the
onboarding interview does all of this for you. But if you'd rather set it up
manually (or your tool has no agent), here's the full checklist.

## 1. Make it your project

- [ ] **`PROJECT.md`** — change status from `UNINITIALIZED` to `ACTIVE`; fill in
      the name, one-liner, mode, learning goals, stack, and start date.
- [ ] **`docs/design/system-design.md`** — replace the skeleton's placeholders
      with your project at a high level. Don't over-design; defer details.
- [ ] **`docs/progress.md`** — draft your phase roadmap (3–6 outcome-named
      phases) and mark Phase 0 current.

## 2. Pick your mode

Read [`MODES.md`](MODES.md) and set the `Mode` field in `PROJECT.md`:
`guided` (you write all code), `collab` (split), or `autopilot` (AI writes it).
Default is `guided`. You can change it anytime.

## 3. Point your AI tool at the contract

The repo ships configs for the major tools — you usually don't need to touch
them, but here's what each reads:

| Tool                   | File it auto-reads                       |
| ---------------------- | ---------------------------------------- |
| **Claude Code**        | `CLAUDE.md` (+ `.claude/skills/`)         |
| **Cursor**             | `.cursor/rules/methodology.mdc` (+ `.cursor/commands/`) |
| **GitHub Copilot**     | `.github/copilot-instructions.md`         |
| **Gemini CLI**         | `GEMINI.md` (+ `.gemini/commands/`)       |
| **OpenAI Codex CLI**   | `AGENTS.md`                               |
| **Any other agent**    | `AGENTS.md` (the canonical contract)      |

All of them defer to **`AGENTS.md`**. If you adopt a new tool, just point it at
`AGENTS.md` and add a one-line wrapper if it supports custom commands.

## 4. Make the repo yours

- [ ] Update the title and pitch at the top of [`README.md`](../README.md).
- [ ] Replace `LICENSE` if MIT isn't what you want.
- [ ] Delete the example rows in `docs/adr/README.md` and `docs/progress.md`.
- [ ] (Optional) Re-init git history: `rm -rf .git && git init` for a clean slate.

## 5. Start building

Run **`milestone`** to get your first build guide, build it, **verify**, then
**`progress`** to log the win and line up what's next. That's the loop.
