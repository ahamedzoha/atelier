# /milestone — next build guide

Produce the next build doc. Run the workflow in
[docs/playbooks/milestone.md](mdc:docs/playbooks/milestone.md): read the active
mode and current phase from `PROJECT.md`, find the next milestone in
`docs/progress.md`, and write `docs/milestones/<phase>.<n>-<slug>.md` in the
six-part format (Concept · ADR · Guided build · Challenges · Verify · Stretch).
Respect the mode — in `guided`, deliver annotated snippets only and never edit
app code.
