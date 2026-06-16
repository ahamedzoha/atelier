# Playbook: `milestone` — produce the next build guide

**Goal:** turn the next step on the roadmap into a single, self-contained build
doc the user can work through start to finish, ending with something runnable.

Run when the user asks to start a phase, begin a milestone, or wants "the next
build doc".

---

## Before writing

1. Read `PROJECT.md` for the active **mode** and **current phase**.
2. Read `docs/progress.md` to find the next milestone in the current phase.
3. Skim `docs/design/system-design.md` and any relevant ADRs so the milestone
   fits the design.
4. Confirm the target milestone with the user in one line if there's any
   ambiguity ("Next up: `1.2-…`. Go?").

## Write the doc

Create `docs/milestones/<phase>.<n>-<slug>.md` from
[`docs/milestones/_template.md`](../milestones/_template.md), following the
six-part structure ([`docs/milestones/README.md`](../milestones/README.md)):

1. **Concept** — the problem this milestone solves and how a senior thinks about
   it. Why before how. Tie it to _their_ project.
2. **ADR** — if this milestone forces a real decision, present 2–3 options with
   honest trade-offs and a recommendation. The user writes the ADR; you don't.
3. **Guided build** — small annotated steps. Every code block names its target
   file. Annotate the **why**. No more than ~15 minutes between runnable points.
4. **Challenges** — leave ~20–30% as challenges with escalating hints (concept →
   approach → pseudocode) and a verification step each. No inline solutions.
5. **Verify** — exact commands and expected output/behavior.
6. **Stretch** — optional depth and rabbit holes.

## Respect the mode

- **`guided`** — the Guided build section is annotated snippets only; the user
  types everything. You write the doc, not the code files.
- **`collab`** — you may scaffold the boring files directly; keep the
  interesting core in Challenges. State clearly which files you created vs. left.
- **`autopilot`** — you may implement the whole milestone in code, but still
  produce the doc as the narrative + review checklist, and log any deep-dive you
  skipped to `docs/learning-debt.md`.

## After writing

- Add the milestone to `docs/progress.md` (status: in progress).
- Tell the user the first runnable checkpoint so they get a win fast.
- Keep deferred depth honest: if you cut a tangent, drop a one-liner into
  `docs/learning-debt.md` and mention it as a possible future milestone/stretch.
