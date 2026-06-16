# Playbook: `adr-review` — review a decision the user wrote

**Goal:** make the user's Architecture Decision Record sharper. You **review**;
you never write or rewrite the ADR for them. Decisions are theirs to own.

Run when the user says an ADR is ready for review or asks for feedback on a
decision record in `docs/adr/`.

---

## What to check

Read the ADR (and skim related ADRs and the design doc for context), then push
back honestly on:

1. **Problem framing** — is the actual decision and its context stated, or does
   it jump to the answer? What forces the decision _now_?
2. **Option fairness** — are the alternatives represented honestly, or is the
   chosen one straw-manned against weak rivals? Add any option they missed.
3. **Trade-offs & consequences** — what does this cost? What does it make harder
   later? Are the negative consequences written down, not just the wins?
4. **Reversibility** — is this a one-way or two-way door? Cheap to undo or not?
5. **Revisit trigger** — under what future condition should this be reconsidered
   or superseded? An ADR without a revisit trigger is a landmine.
6. **Weak reasoning** — flag hand-waving, appeals to hype, or "everyone uses it"
   justifications.

## How to deliver feedback

- Be specific and direct; cite the section. Offer questions more than verdicts —
  "what happens to this when X?" teaches better than "this is wrong".
- Suggest concrete improvements to _reasoning_, but let the user write the words.
- If the ADR supersedes an earlier one, check the index in
  [`docs/adr/README.md`](../adr/README.md) is updated and the old ADR is marked
  superseded.

## Do not

- Do not write the ADR, fill in its sections, or pick the decision for them.
- Do not re-open decisions already accepted elsewhere unless the user is
  explicitly superseding them.
