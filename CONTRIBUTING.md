# Contributing

Thanks for your interest in decision-ledger. Issues and PRs of any size are
welcome.

## Getting started

The project is currently a single Claude Code skill plus its docs — there is no
build step. To try your changes locally:

```bash
git clone https://github.com/L2zz/decision-ledger
mkdir -p ~/.claude/skills/decision-ledger
cp decision-ledger/SKILL.md ~/.claude/skills/decision-ledger/SKILL.md
```

Then, in a Claude Code session on a repo with an open PR (or at a final review
moment), trigger it: `"final review"` · `"let's open the PR"` · `"show me the
issues no one has decided yet"`.

## Flow

1. **Open an issue first** (required for non-trivial changes) — this repo's CI
   rejects PRs that don't reference one.
2. Branch: `feature/<issue-number>-<slug>`. Keep PRs focused.
3. Commits: `(#N) <type>: <subject>` (imperative, English; `N` = the issue) —
   e.g. `(#12) docs: clarify the reason-required rule`.
4. PR titles carry the same `(#N)` prefix. PRs are **squash-merged** — one
   commit per issue on `main` — so the squash title stays convention-formed
   however many commits the branch has.
5. Docs are bilingual: update `README.md` (English, canonical) and mirror the
   change in `README.ko.md`.

## Design invariants (read before proposing behavior changes)

Every behavior change is weighed against the [design
invariants](README.md#6-design-invariants) — most importantly: the gate asks
the premise (never a generic "are you sure?"), decisions happen at the
evidence, `accepted_risk`/`dismissed` require a reason, and the tool never
decides for the user or fabricates a reason. A change that makes accepting
*faster* but *less understood* will be declined.

By contributing you agree your work is licensed under the project's
[LICENSE](LICENSE) (MIT).
