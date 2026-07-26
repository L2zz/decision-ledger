# decision-ledger

**English** · [한국어](README.ko.md)

Decision Ledger defines one behavior — **"do you actually know what you're
approving?"** It owns both the final premise gate and its Decision Record.
Just before a decision takes effect — accepting a finding,
opening a PR, pushing, merging — the decider is put in front of the evidence,
asked about the premise rather than the conclusion, and the decision is
recorded with its reason. That behavior applies wherever accepting happens: in
an agent conversation, at local final review, and on GitHub PRs (as a gh
wrapper). Wherever this gate runs, "accepted" stops meaning "someone clicked
yes" — it means someone understood the core content and is ready to be
accountable for it.

**At a glance**

| | |
|---|---|
| Core behavior | just before an accept takes effect, put the decider in front of the evidence, confirm the premise, record the decision with its reason |
| Surfaces | agent conversation (before PR open · push · a risky command) · local final review · GitHub PR (gh wrapper) |
| What it is not | not an AI reviewer (generates zero review comments) — and it never decides for you |
| The record | one Decision Record per issue: who · what · why · on which evidence |
| Maturity | v0.1 prototype (a Claude Code skill); manually verified on one live test PR, no automated tests |
| Requires | [Claude Code](https://claude.com/claude-code) (+ an authenticated `gh` CLI for the GitHub surface) |

**Contents**

1. [Background](#1-background)
2. [The core behavior](#2-the-core-behavior)
3. [Surfaces](#3-surfaces)
4. [Example](#4-example)
5. [The record](#5-the-record)
6. [Design invariants](#6-design-invariants)
7. [Quick start](#7-quick-start)
8. [Related work](#8-related-work)
9. [License](#9-license)

## 1. Background

### The coin flip — accepting without understanding

Duolingo studied how its human proctors handle erroneous AI alerts
([Belzak et al. 2025](https://aclanthology.org/2025.aimecon-wip.11.pdf)):
deliberately fake cheating signals were embedded into real exam-review queues,
without the proctors' awareness. Under the original guidelines, proctors
rejected only about **50%** of the fake signals — a coin flip. Revising the
guidelines to emphasize *corroborating evidence* — treating the AI signal as an
alert to verify, not a verdict — raised rejection of fake signals to **71%**,
at the cost of a modest increase in rejection of genuine ones. No model change,
no UI overhaul; a framing change.

The same coin flip runs through every accept moment of AI-assisted development.
You have probably approved a PR finding, or an agent-proposed command, without
really understanding it. This project began with that realization.

### What helps — forcing functions, not explanations

Two findings from controlled studies of AI-assisted decision-making
([Buçinca et al. 2021](https://arxiv.org/abs/2102.09692)):

- **Explanations alone did not reduce overreliance.** In these studies, people
  accepted wrong AI suggestions at similar rates whether or not a rationale was
  attached.
- **Cognitive forcing functions did.** Making the person *do* something with
  the evidence before accepting — check it, answer for it — measurably cut
  overreliance in the same setting. The catch: the most effective interventions
  also rated lowest on user satisfaction, so they must be **rare and
  selective**, or people route around them.

### The missing layer

AI tools multiplied the *suggestions*, not the *understanding*. GitHub's
"Approve" and a permission prompt's "yes" are clicks; neither distinguishes a
judged approval from a rubber stamp. Adjacent areas already have record forms —
architecture decisions have
[ADR](https://github.com/joelparkerhenderson/architecture-decision-record),
static-analysis findings have an interchange format
([SARIF](https://sarifweb.azurewebsites.net/)) — but there is no form that
records **the decision to approve** with comprehension enforced. Decision Ledger
is that layer.

## 2. The core behavior

Defined once, independent of surface:

```
only just before a decision takes effect          ← rare and selective (final gates)
  1) put the decider in front of the evidence     ← the real diff · the real comment · the real target
  2) ask the premise, not the conclusion          ← "did you check what this finding rests on?"
  3) require a reason for risky transitions       ← missing → ask back and hold. never fabricate
  4) record the decision with its reason          ← the record: who · what · why · on which evidence
```

The three surfaces below are wrappers around this one behavior, each at its own
accept moment.

### The gate mechanism

The gate is not a separate product layered beside the ledger. For each accept
target, the person actively answers the concrete premise while viewing the
evidence: `confirmed`, `checked — it is wrong`, or `skip`. A wrong check is
recorded as `premise_outcome: checked_wrong`, not silently turned into a
decision; a skip is recorded as `premise_outcome: skipped` and leaves the item
`unreviewed`. GitHub renders all three user-operated controls below; exactly
one must be checked for the parser to update the record. Zero or multiple
checks reopen the gate. Conversation uses the same machine values through an
interactive answer. The agent never checks them for the person. Running a
second generic LGTM gate at the same event is prohibited: duplicate friction
teaches click-through instead of verification.

```md
- [ ] `premise:confirmed` — independently checked
- [ ] `premise:checked_wrong` — the premise or evidence is wrong
- [ ] `premise:skipped` — leave this issue unreviewed
```

## 3. Surfaces

### Agent conversation — the gate at accept moments

Working with an agent, the final moments arrive in conversation: "shall we open
the PR?", just before a push, just before approving a risky command. The gate
opens the real target — which repo and branch receive what, what a command
actually touches — never a summary card, and proceeds only after the premise is
confirmed.

### Local final review — before the PR exists

Before pushing, consume the findings of local reviews (self-review, a
cross-model review), run the same gate, and store the ledger in the same record
format as `.decisions/<branch>.yaml` (slashes in branch names sanitized to `-`).

### GitHub PR — the gh wrapper

Read the review comments already on the PR (CodeRabbit, Codex, Claude, humans —
inline + top-level) via the API; no cooperation from the tools is needed.
Findings pointing at the same problem are merged into one issue (Codex #12 +
CodeRabbit #8 about the same bug → one issue), keeping deep links to every
source comment as evidence. Decisions pass the gate and are recorded in the PR
body's `### Review Decisions` section — a human checklist plus a hidden
machine-readable JSON block, co-located.

Planned (v0.2): a **scribe GitHub Action** so teammates *without* an agent
session can decide in plain PR comments. It records only decisions humans
actually stated and asks back when a reason is missing — it never produces,
completes, or upgrades a decision. Since review-comment checkbox events were
measured not to fire GitHub Actions, it is designed as a reconcile loop, not an
event chase.

## 4. Example

On the conversation surface, just before opening a PR:

```
You:   let's open the PR
Gate:  This PR is feat/retry-refactor → main. Two things are undecided:
       - retry-002 · retries n times even after success (accepted_risk was
         requested) — there is no reason yet. Why is this safe to accept?
       - the diff includes one migration — did you check the rollback path?
You:   retry-002 is harmless, do_request is idempotent. Migration: down script checked
Gate:  Recorded (2/2). Opening the PR.
```

On the GitHub surface, the ledger as recorded in the PR body — exactly the
flow verified on a live test PR:

```md
### Review Decisions <!-- decision-ledger -->

Decided **2/4** · `accepted_risk` / `dismissed` require a reason.

**retry-001 · retry() discards success/failure · `requires_fix` — decided by jihoon**
- [x] requires_fix — sources: Codex, CodeRabbit · evidence: [Codex](#discussion_r…) · [CodeRabbit](#discussion_r…)

**retry-004 · naming nit · `unreviewed` — bare "lgtm" rejected, reason requested**
- [ ] `premise:confirmed` — independently checked
- [ ] `premise:checked_wrong` — the premise or evidence is wrong
- [ ] `premise:skipped` — leave this issue unreviewed
- sources: human:jihoon · evidence: [comment](#issuecomment-…)

<!-- decision-ledger:data
[{"id":"retry-001","premise_outcome":"confirmed","status":"requires_fix", …}]
-->
```

Note the second issue: a bare "lgtm" with no reason could not become
`dismissed` — it stays `unreviewed` and the reason is asked back. That is the
gate doing its job.

## 5. The record

Each issue is stored as one **Decision Record**:

```json
{
  "id": "retry-001",
  "title": "retry() discards success/failure (returns None)",
  "premise_outcome": "confirmed",
  "status": "requires_fix",
  "reason": "",
  "confidence": "high",
  "evidence": ["github://comment/3563220095", "github://comment/3563220112"],
  "sources": ["codex", "coderabbit"],
  "decided_by": "jihoon",
  "recommendation": "requires_fix"
}
```

| status | meaning | reason required |
|---|---|---|
| `unreviewed` | no human decision yet | — |
| `requires_fix` | the finding stands; fix before merge | no |
| `accepted_risk` | known and accepted, with a stated reason | **yes** |
| `dismissed` | judged a false positive | **yes** |
| `resolved` | was `requires_fix`, now fixed | no |

`premise_outcome` records the evidence check separately from the decision:
`unconfirmed` (including older records with no field), `confirmed`,
`checked_wrong`, or `skipped`. Only `confirmed` permits a decision status;
`checked_wrong` and `skipped` retain `unreviewed`.

`confidence` marks how far the finding was actually verified before reaching
the decider (`high` = traced or reproduced, `speculative` = pattern-matched
only). Speculative issues are surfaced first, so weakly grounded findings must
be verified instead of being treated with the same authority as traced ones.

Cross-tool protocol adoption is explicitly **not** a goal. A decision record is first an
accountability record of your own decisions; if other tools read or emit it
someday, that is a bonus, never a dependency.

## 6. Design invariants

These are what keep the tool from regressing into a nicer-looking rubber stamp.

1. **Ask the premise, not the conclusion.** Never "accept this?" or a generic
   "are you sure?" — always the concrete thing this decision rests on.
2. **Decide at the evidence.** The decision is made in front of the real diff
   and the real comment — on the PR itself, or with the code shown locally. A
   tidy option picker detached from the evidence is the coin flip with extra
   steps.
3. **Reason required to accept risk or dismiss.** A bare "ok/lgtm" never becomes
   `accepted_risk` — the human gets asked back for the reason. Reasons are never
   fabricated on their behalf.
4. **Machine-written, human-read.** Friction belongs on *judgment*, not on data
   entry. The human states a decision in prose; the machinery writes the
   checklist, the JSON, the progress count. Nobody hand-edits ledger markdown.
5. **Rare and selective.** The gate runs at the final moments (PR open/merge,
   push, an irreversible decision) — not on every suggestion, or it trains you
   to click through it.
6. **Honest confidence.** Verified vs. speculative findings are marked as such
   (the `confidence` field), and speculative ones get the decider's attention
   first.
7. **One final gate.** The premise-check UX is a Gate step of Decision Ledger;
   no parallel final-accept gate may fire for the same event.

## 7. Quick start

> **Maturity note**: early prototype. Usable today by copying one skill file
> from this repo into Claude Code; not yet packaged or released.

```bash
mkdir -p ~/.claude/skills/decision-ledger
curl -fsSL https://raw.githubusercontent.com/L2zz/decision-ledger/main/SKILL.md \
  -o ~/.claude/skills/decision-ledger/SKILL.md
```

Then, in a Claude Code session, at a final moment:

```
"let's open the PR" · "final review" · "show me the issues no one has decided yet"
```

The gate detects the current surface (a conversation decision, a local review,
or an open PR) and runs the same behavior. Re-running is idempotent — it
updates the existing ledger instead of duplicating it.

## 8. Related work

- [Belzak et al. 2025 — "When Machines Mislead"](https://aclanthology.org/2025.aimecon-wip.11.pdf):
  the Duolingo proctoring study (fake-signal rejection 50%→71% under
  evidence-emphasizing guidelines, with a noted tradeoff). A good secondary
  writeup is in the [ZenML LLMOps database](https://www.zenml.io/llmops-database/engineering-human-ai-interaction-for-high-stakes-exam-proctoring).
- [Buçinca et al. 2021 — cognitive forcing functions](https://arxiv.org/abs/2102.09692):
  the mechanism this implements; also the evidence that explanations alone
  didn't reduce overreliance in those settings.
- [ADR](https://github.com/joelparkerhenderson/architecture-decision-record):
  the record form, applied here per approval decision instead of per
  architecture choice.
- [SARIF](https://sarifweb.azurewebsites.net/): an adjacent standard for finding
  interchange. Decision Ledger currently consumes PR review comments, not SARIF
  files; if SARIF input is ever added it would be as one more source, not a
  reinvention.
- AI code review tools (CodeRabbit, Codex, Greptile, …): they produce the
  findings this consumes. Decision Ledger's gap is narrower and different:
  recording explicit human decisions — with evidence and reasons — on top of
  whichever of them you already use.

## 9. License

[MIT](LICENSE).
