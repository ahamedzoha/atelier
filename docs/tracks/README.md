# Tracks — deep-dive mini-courses

A **track** is a focused, hands-on curriculum on one chunky subject your project
needs — databases & SQL, networking, concurrency, type systems, auth & crypto, a
specific framework, whatever. Tracks run _alongside_ the build and feed it
just-in-time, so theory always has a place to land.

Milestones are the backbone (you're always building something). Tracks are
**optional depth** you pull in when you want to truly understand a piece — often
by paying down an item from [`learning-debt.md`](../learning-debt.md).

## Structure

```
docs/tracks/
  <track-slug>/
    README.md      ← goal, prerequisites, numbered lesson outline
    lesson-1.md
    lesson-2.md
    …
```

Each lesson (see the [`lesson`](../playbooks/lesson.md) playbook) has:

1. **Hook** — the concrete problem in _your_ project this unlocks.
2. **Concept** — from first principles if it's new to you.
3. **Worked example** — small, complete, runnable.
4. **Exercises** — graded, escalating, with their own check criteria; hints
   escalate and full solutions come only after an attempt.
5. **Where this shows up** — the milestone(s) where you'll use it.

## Starting a track

Ask your AI mentor: _"start a track on <topic>"_ (or run the `lesson` playbook).
It'll confirm why the topic serves your project, scaffold the track's README and
outline, and write lesson 1.

> Keep tracks lightweight — if a lesson balloons, defer the extra depth to
> `learning-debt.md` and keep moving. Progress over completeness.

_No tracks yet. They appear here as you create them._
