# December 2026 model refresh: result

Dated 2026-12-13.

## Outcome

No model rerun. The repo has never run a model experiment, so there was no
earlier result to refresh and no "then" row to report. See PLAN.md.

Upkeep done:

- `protocol_gate.py`: `fable` and the ids claude-haiku-5-5, claude-sonnet-5-5,
  claude-opus-5-5 and claude-fable-5-2 now resolve to the `claude` family.
- `tests/test_protocol_gate.py`: new test
  `test_current_claude_tiers_are_one_family_and_nothing_wider`. It fails on the
  old gate (unknown provenance for `fable` and the full ids) and passes on the
  new one. Suite: 9 passed.
- `docs/index.md`: a dated "December 2026 update" section after the original
  text. The original text is unchanged.

## Spend

Model calls: 0 (haiku 0, sonnet 0, opus 0, fable 0). No helper transcripts, so
no audit file. No cross-family legs pending.
