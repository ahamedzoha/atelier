<!--
  ┌─────────────────────────────────────────────────────────────────────┐
  │  STATUS: UNINITIALIZED                                                │
  │                                                                       │
  │  This template has not been turned into a project yet.                │
  │                                                                       │
  │  → If you are a human: open this repo in your AI tool (Claude Code,   │
  │    Cursor, Copilot, Gemini CLI, Codex…) and say "start".              │
  │                                                                       │
  │  → If you are an AI agent reading this: PROJECT.md is uninitialized.  │
  │    Do NOT assume an existing project. Run the onboarding playbook at  │
  │    docs/playbooks/start.md before doing anything else. Greet the      │
  │    user warmly and run the interview.                                 │
  └─────────────────────────────────────────────────────────────────────┘
-->

# Project: _(uninitialized)_

> This file is the **state of your project** — the one place that records what
> you're building, how you want the AI to behave, and where you are. The
> onboarding interview (`start` playbook) fills it in. After that, it stays
> current as you make progress.

## Status

`UNINITIALIZED` — run the **`start`** playbook to set this project up.

## At a glance

| Field            | Value                                             |
| ---------------- | ------------------------------------------------- |
| **Project name** | _(set during onboarding)_                         |
| **One-liner**    | _(what you're building, in one sentence)_         |
| **Mode**         | `guided` _(default until you choose — see below)_ |
| **Current phase**| `Phase 0 — Foundations`                           |
| **Started**      | _(date)_                                          |

## Mode

The **mode** controls how much code the AI writes for you. It is the single
most important knob in this repo. Full definitions live in
[`docs/MODES.md`](docs/MODES.md). Summary:

- **`guided`** — AI writes *docs and challenges only*, never your app code. You
  type everything. Maximum retention. _(Default.)_
- **`collab`** — AI writes boilerplate/scaffolding; you build the interesting
  core. Balanced speed and learning.
- **`autopilot`** — AI writes the code and narrates decisions; you review and
  drive. Maximum momentum. Skipped depth is logged to
  [`docs/learning-debt.md`](docs/learning-debt.md).

**Current mode:** `guided`

> To change it, say `set mode to collab` (or run the **`mode`** playbook). The
> AI updates this line and confirms the new rules.

## Learning goals

_(What do you want to be able to do by the end? Filled during onboarding.)_

## Stack

_(Languages, frameworks, infra — or "help me choose" during onboarding.)_

## Links

- Design source of truth: [`docs/design/system-design.md`](docs/design/system-design.md)
- Roadmap & session log: [`docs/progress.md`](docs/progress.md)
- Decision log: [`docs/adr/`](docs/adr/)
- Build guides: [`docs/milestones/`](docs/milestones/)
