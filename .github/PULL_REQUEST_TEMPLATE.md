<!-- Thanks! Filling this in speeds up review. -->

## Related issue (required)

Closes #<!-- number -->

<!-- Every PR must reference an issue (see CONTRIBUTING). Open one first if none exists.
     CI checks for a `Closes/Fixes/Resolves #number` reference. -->

## What & why

<!-- What changed and why, in a paragraph or two. -->

## How verified

- [ ] Copied the changed SKILL.md into a Claude Code session and exercised the affected surface (conversation / local / GitHub PR)
- [ ] (docs change) README.md and README.ko.md say the same thing

## Scope check — the invariants still hold

- [ ] The gate still asks the premise at the evidence (no generic "are you sure?", no detached option pickers)
- [ ] `accepted_risk` / `dismissed` still require a human-stated reason (never fabricated)
- [ ] The tool still generates zero review comments and never decides for the user
- [ ] The gate still fires only at final moments (no per-suggestion nagging)
