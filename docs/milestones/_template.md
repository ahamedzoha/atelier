# Milestone <phase>.<n> — <title>

> **Phase:** <phase name> · **Mode when written:** <guided/collab/autopilot>
> **You'll finish with:** <the concrete, runnable thing that exists at the end>

## 1. Concept

_Why before how._ What problem does this step solve, and how does an experienced
engineer think about it? Connect it to this project specifically. Build any
unfamiliar idea from first principles; skip what the builder already knows.

## 2. ADR (if a decision is needed)

Does this step force a real choice? If so, lay out 2–3 options with honest
trade-offs and a recommendation here — then the builder writes the actual
[ADR](../adr/README.md). If no decision is needed, say so and move on.

## 3. Guided build

Small steps. Every code block names its **target file** and explains the **why**.
Stop for a runnable checkpoint at least every ~15 minutes.

### Step 1 — <what and why>

`path/to/target/file`

```text
// annotated code or snippet
// comments explain the decision, not the syntax
```

**Checkpoint:** <what you can run/observe now>.

### Step 2 — …

…

## 4. Challenges

The ~20–30% left for the builder. Each has a goal, escalating hints, and its own
verification. No inline solutions.

### Challenge A — <goal>

- **Goal:** <observable outcome>
- **Hint 1 (concept):** …
- **Hint 2 (approach):** …
- **Hint 3 (pseudocode):** …
- **Verify:** <how to know it works>

## 5. Verify

The exact commands and expected output/behavior for the whole milestone.

```bash
# command
# → expected output
```

## 6. Stretch (optional)

Deeper cuts, benchmarks, alternatives. Anything you defer here that's worth not
forgetting → drop a line in [`learning-debt.md`](../learning-debt.md).
