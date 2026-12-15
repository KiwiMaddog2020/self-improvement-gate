# December 2026 model refresh: plan

Dated 2026-12-13, written before any model call.

## What the repo holds

- `protocol_gate.py` and `protocol_limits.py`: a pure, I/O-free promotion gate.
- `tests/test_protocol_gate.py`: the oracle (8 tests at the start of this round).
- `docs/`: the published write-up.

There are no experiments, benchmarks, pre-registrations, run scripts, run data
or results anywhere in the history (checked every file on `main` at 297d7fa).
No model was ever called by this repo, so there is no "then" row to compare
against and nothing stale to rerun.

## Decision

No model rerun. Running the four current Claude tiers on a task invented today
would be padding, not a refresh, so this round makes zero model calls.

Upkeep only. The one place the code names models is `_PRINCIPAL_ALIASES` in
`protocol_gate.py`, the closed registry that maps a harness-supplied identity to
a family for the cross-model independence check. It knows `opus`, `sonnet` and
`haiku` but not `fable`, and none of the current full model ids
(claude-haiku-5-5, claude-sonnet-5-5, claude-opus-5-5, claude-fable-5-2).
An unknown identity fails closed, so this was never a safety hole, but it is a
liveness gap: a correctly independent review by a current Claude tier, reported
by its full id, is rejected as unknown provenance.

## Change

1. Map `fable` and the four current ids to the `claude` family.
2. Add an oracle test that every current tier, by short name and full id, is
   Claude family: it passes against `codex` and `human` and never against any
   other Claude spelling. Also pin that the new aliases do not widen anything:
   a near-miss spelling still fails closed.
3. Update the test count in README, CLAUDE.md, and a dated note in the write-up.
   The original text is not edited.

## Spend

Model calls: 0 (haiku 0, sonnet 0, opus 0, fable 0).
