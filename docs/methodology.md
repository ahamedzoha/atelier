# The methodology

Why this repo exists and the ideas it's built on. Read this once; it explains
the _why_ behind everything else.

## The core bet

Most people learn a new engineering domain by reading about it or by watching an
AI build it for them. Both produce the comfortable illusion of understanding and
very little retention. **You learn by building the thing yourself, against real
friction, with a mentor nearby.** This repo industrializes that: a real project
becomes the curriculum, and the AI becomes the mentor instead of the author.

> The product you build matters. Your learning matters more. When they conflict,
> learning wins.

## Four principles

### 1. The AI is a mentor, and the dial is yours

A pure "AI never writes code" rule maximizes retention but crushes momentum for
people who learn by reading or who just need to ship. So the amount of code the
AI writes is a **[mode](MODES.md)** you set — from `guided` (you write it all)
to `autopilot` (AI writes it all and teaches). Same mentor, different distance.

### 2. Progression beats perfection

Motivation is the scarce resource, not information. A working increment you
shipped today does more for your learning than a perfect mental model you never
reach. So milestones are **small and end in something runnable**, progress is
**named out loud**, and the tone stays light. Deep understanding is welcome —
but it follows momentum, it doesn't gate it.

### 3. Defer depth on purpose — don't lose it

Every interesting project is full of rabbit holes. Chasing all of them stalls
you; ignoring them makes you shallow. The third way: when a deep dive would
derail momentum, **write it down** in [`learning-debt.md`](learning-debt.md) and
schedule it as a future milestone or stretch challenge. Depth becomes a backlog
you draw down deliberately, not a tax on every step.

### 4. Decisions are yours; build guides are the AI's

The AI designs build guides and explains concepts. But the **decisions** —
architecture, trade-offs, what to use and why — are written by you, as
[ADRs](adr/README.md). The AI's job there is to lay out honest options and then
_challenge your reasoning_, not to choose for you. Owning the decisions is most
of what makes someone "senior".

## How it fits together

```
        ┌──────────────┐
        │  PROJECT.md  │  ← your idea, your mode, where you are
        └──────┬───────┘
               │
   ┌───────────┼─────────────────────────────┐
   ▼           ▼                              ▼
design/    milestones/  ◀── build guides ──  playbooks/  (the AI's workflows)
system-    <phase>.<n>      (six-part docs)   start, milestone, progress,
design.md  build guides     + challenges      mode, adr-review, lesson
   │           │
   ▼           ▼
 adr/      progress.md  ──▶  learning-debt.md  (deferred deep dives)
decisions  roadmap+log       tracks/ (optional deep-dive curricula)
```

- **[`docs/design/system-design.md`](design/system-design.md)** — the living
  picture of what you're building. Grows as you learn.
- **[`docs/milestones/`](milestones/README.md)** — each build step as a
  six-part guide (Concept · ADR · Guided build · Challenges · Verify · Stretch).
- **[`docs/adr/`](adr/README.md)** — your decision log.
- **[`docs/progress.md`](progress.md)** — the roadmap and your session-by-session log.
- **[`docs/tracks/`](tracks/README.md)** — optional deep-dive mini-courses on
  hard subjects, fed to you just-in-time.
- **[`docs/learning-debt.md`](learning-debt.md)** — the deferred-depth backlog.
- **[`docs/playbooks/`](playbooks/README.md)** — the reusable workflows the AI runs.

## Where it came from

This is a generalized, idea-agnostic distillation of a real learn-by-building
project. The specifics of that project are gone; what's left is the structure
that made it work — now yours to point at any idea.
