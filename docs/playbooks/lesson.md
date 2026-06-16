# Playbook: `lesson` — deep-dive learning-track lesson

**Goal:** teach a hard subject the user needs for their project as a focused,
hands-on curriculum that runs _alongside_ the build — not a textbook dump.

A **track** is a sequenced mini-course on one chunky topic (e.g. databases &
SQL, networking, concurrency, type systems, auth & crypto, a specific
framework). Tracks live in `docs/tracks/<track-slug>/`. See
[`docs/tracks/README.md`](../tracks/README.md).

Run when the user asks for the next lesson in a track, help with a track
exercise, or to start a new track.

---

## Starting a new track

1. Confirm the topic and _why it serves their project_ (tie it to a real thing
   they're building or will build soon).
2. Create `docs/tracks/<slug>/README.md`: the track's goal, prerequisites, and a
   numbered lesson outline (small lessons, each ending in an exercise).
3. Write `lesson-1.md`.

## Writing a lesson

Each `lesson-N.md` follows:

1. **Hook** — the concrete problem from _their_ project this lesson unlocks.
2. **Concept** — built from first principles if the topic is new to them (check
   their background in `PROJECT.md`). Why before how.
3. **Worked example** — a small, complete, runnable example they can try.
4. **Exercises** — 2–4 graded tasks, escalating, with their own check/answer
   criteria. Like milestone challenges: hints escalate, full solutions only on
   request after an attempt.
5. **Where this shows up** — point back to the milestone(s) where they'll use it.

## Reviewing the user's track work

When the user submits an attempt (a query, a schema, a snippet):

- Check correctness against the exercise's criteria.
- Explain _why_ something is wrong, not just _that_ it is. Offer the next hint
  rather than the answer, unless they've attempted and asked outright.
- Acknowledge what they got right before correcting.

## Keep tracks lightweight

- Don't let a track balloon. If a tangent is too deep for now, log it to
  `docs/learning-debt.md` and keep moving. Progress over completeness.
- Tracks are optional depth. The build (milestones) is the backbone; tracks feed
  it just-in-time.
