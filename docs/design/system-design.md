# System design — _(your project)_

> **Living document.** This is the high-level source of truth for what you're
> building and why. The onboarding interview fills in the first pass; you grow it
> as you learn. Keep it honest — when the design and reality disagree, **reality
> wins** and this doc gets updated.
>
> Don't over-design up front. Sketch enough to orient; defer details to ADRs and
> milestones as the need actually arises. Delete these quote blocks as you fill
> each section.

## 1. What & why

> One paragraph: what this is, who it's for, and the problem it solves. The
> elevator pitch.

## 2. Users & core scenarios

> Who uses it and the handful of things they need to do. List the 3–5 core user
> scenarios that define "this works".

## 3. Scope

> **In scope (now):** the thin first slice you're actually building.
> **Out of scope (for now):** what you're deliberately not doing yet — parked in
> the roadmap's later phases.

## 4. The interesting parts ("novelty budget")

> Every project has one or two genuinely hard or instructive bits — the reason
> this is worth building to learn from. Name them. Spend your effort (and your
> `guided` mode) here; keep everything else boring.

## 5. Shape of the system

> A rough sketch — components and how they talk. A diagram or a bullet list is
> fine. This will be wrong at first; that's expected. Update as you build.

```
(diagram or component list goes here)
```

## 6. Stack

> Languages, frameworks, datastores, infra. If you haven't decided, write "TBD —
> see ADR-000X" and make it your first decision. Prefer boring, well-understood
> tools except where the novelty budget justifies something interesting.

## 7. Constraints & non-negotiables

> Hard constraints that shape everything: performance targets sized to _your_
> real scale (not hypothetical scale), platforms, languages, data residency,
> accessibility, i18n, budget. Be honest about real numbers.

## 8. Evolution strategy

> How this grows. What's deliberately simple now, and the **named pain** that
> would trigger each next bit of complexity. Write exit criteria in advance so
> you add complexity because something hurts, not because it's fashionable.

## 9. Open questions & decision queue

> Decisions you've deliberately deferred, each tagged with its "last responsible
> moment" — the point by which you must decide. Promote these to ADRs when the
> moment arrives; don't pull them forward early.

- …
