# Architecture Decision Records (ADRs)

An ADR captures **one significant decision**: the context that forced it, the
options you weighed, what you chose, and what it costs. They're short, immutable
once accepted, and superseded (never edited) when you change your mind.

**You write ADRs — the AI doesn't.** Owning your decisions is most of what makes
someone senior. The AI's role is to lay out honest options with trade-offs and a
recommendation _before_ you decide, and to **review** your written ADR after —
challenging weak reasoning, unfair option framing, and missing consequences. Run
the [`adr-review`](../playbooks/adr-review.md) playbook for that.

## How to add one

1. Copy [`_template.md`](_template.md) to `NNNN-short-slug.md` (e.g.
   `0001-pick-a-database.md`), zero-padded, next number up.
2. Fill it in. Status starts `Proposed`, becomes `Accepted` when you commit to it.
3. Add a row to the index below.
4. Ask the AI to review it.

When a later decision overrides an earlier one, write a **new** ADR and mark the
old one `Superseded by NNNN`. Don't rewrite history.

## Index

| ADR  | Title                | Status   | Date | Supersedes |
| ---- | -------------------- | -------- | ---- | ---------- |
| 0000 | _(example — delete)_ | —        | —    | —          |

> _No decisions recorded yet. Your first is often "what's the stack" — promote it
> from the design doc's decision queue when you're ready._
