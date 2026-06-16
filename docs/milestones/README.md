# Milestones — the build guides

A **milestone** is one build step turned into a self-contained guide you can
work through from start to finish, ending with something that runs. The AI
produces these via the [`milestone`](../playbooks/milestone.md) playbook; you
build from them.

- **Naming:** `<phase>.<n>-<slug>.md` — e.g. `0.1-project-skeleton.md`,
  `1.2-first-database-table.md`.
- **Size:** finishable in a session or two. If it's bigger, split it.
- **Template:** [`_template.md`](_template.md).

## The six-part structure

Every milestone has these sections, in order:

1. **Concept** — _Why before how._ The problem this step solves and how an
   experienced engineer thinks about it. Tied to _your_ project, not a textbook.
2. **ADR** — If this step forces a real decision, the options + trade-offs + a
   recommendation. You write the actual decision record; the AI doesn't.
3. **Guided build** — Small, annotated steps. Every code block names its target
   file. Comments explain the **why**, not the syntax. Never more than ~15
   minutes of work between runnable checkpoints.
4. **Challenges** — ~20–30% of the work, deliberately left for you, with
   **escalating hints** (concept → approach → pseudocode) and a verification step
   each. No inline solutions — you ask for those, after an attempt.
5. **Verify** — The exact commands to run and the output/behavior to expect, so
   you _know_ it works.
6. **Stretch** — Optional depth: benchmarks, alternatives, the rabbit holes worth
   chasing later.

## How the mode changes a milestone

- **`guided`** — the Guided build is annotated snippets; you type all the code.
- **`collab`** — the AI may create the boring files directly and keeps the
  interesting core in Challenges, stating clearly what it left for you.
- **`autopilot`** — the AI may implement the whole thing in code; the doc becomes
  the narrative + a review checklist, and skipped deep dives go to
  [`learning-debt.md`](../learning-debt.md).
