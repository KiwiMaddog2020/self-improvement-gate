# self-improvement-gate

A safety contract for a self-improving agent loop, expressed as a pure,
tested promotion gate.

When a loop is allowed to mine its own operating history and propose changes to
its own rules, something has to decide whether a proposed change may be promoted.
This is that decider. It is about 250 lines of standard-library Python with no
I/O: it reads a proposal's diff, evidence ledger, rater identity, and scores, and
returns a verdict. It never writes.

The write-up lives at
**https://kiwimaddog2020.github.io/self-improvement-gate/**.

**Status:** the gate and its tests are complete for this scope. The parts that
would act on its verdicts are private and run proposal-only, with a human
applying each change by hand (see "What is here, and what is not" below).

## The five invariants

The oracle in [`tests/test_protocol_gate.py`](tests/test_protocol_gate.py)
defines the cage, and the gate exists to satisfy it:

1. **Un-collapsible.** A promotion clears MEASURE then PROVE then HOLD then LEARN,
   in order, and each reads a separate fact. No single check can be satisfied to
   wave a promotion through.
2. **Self-protecting.** A diff touching any gate-file glob is `blocked_gate_edit`,
   evaluated against the gate registry from the *trusted base revision*, never the
   candidate's own copy. The gate that edits a gate is rejected by the gate it
   edits, and this is checked before anything can pass.
3. **Cross-model, fail-closed.** A same-family or unknown-provenance rating never
   satisfies the gate; the families are supplied by the harness, never read from
   the proposal.
4. **Two bars.** High-stakes changes escalate to a human; everything else is
   auto-eligible only inside a narrow score band, and out-of-range or non-finite
   scores never auto-promote.
5. **Proposal-only.** The best possible verdict is `promote_eligible`, a branch
   and a proposal. The gate is never a write; a separate applier is the sole
   writer.

## Requirements

- Python 3.11 or newer (the gate uses `datetime.UTC`).
- The gate itself uses only the standard library.
- Running the tests needs `pytest`.

## Run the tests

```bash
python3 -m pytest tests -q   # 8 passed, no I/O, ~0.02s
bash bin/check.sh            # the same suite; set PYTHON=/path/to/python to choose an interpreter
```

There is no CI by design; `bin/check.sh` is the check.

The 8 tests pin each of the five invariants. Not every fail-closed guard has its
own test yet: run under the standard-library `trace` module (2026-12-12), 32
lines of `protocol_gate.py` never execute in the suite, nearly all of them early
returns on malformed input.

## Use it

From the repo root:

```python
from protocol_gate import evaluate

facts = {
    "measured": True,
    "organ": "organ-a",
    "ledger": [
        {"type": "fg_approval", "organ": "organ-a", "signed_by": "human"},
        {
            "type": "hold_evidence",
            "organ": "organ-a",
            "hold_start": "2026-04-01T00:00:00Z",
            "sample_n": 50,
        },
    ],
    "now_ts": "2026-06-01T00:00:00Z",
    "min_weeks": 4,
    "min_n": 20,
    "changed_paths": ["memory/pins/new.md"],
    "gate_globs": ["gate_files.txt", "protocol_gate.py"],
    "proposer_family": "claude",
    "rater_family": "codex",
    "tier3": False,
    "score": 0.9,
}

print(evaluate(**facts))
# {'verdict': 'promote_eligible', 'reason': 'auto_band_clear', 'stage': 'learn'}
print(evaluate(**{**facts, "changed_paths": ["protocol_gate.py"]}))
# {'verdict': 'blocked_gate_edit', 'reason': 'gate_file_touched', 'stage': 'learn'}
```

The facts `evaluate()` reads:

| Key | Meaning |
|---|---|
| `measured` | True if the change was measured. |
| `organ` | Name of the part of the loop the change targets. |
| `ledger` | A list of entries. `fg_approval` entries carry `organ` and `signed_by`; `hold_evidence` entries carry `organ`, `hold_start` (ISO 8601 with a time zone) and `sample_n`. Pass a list, not a one-shot iterator: the ledger is read twice. |
| `now_ts` | The current time, ISO 8601 with a time zone. |
| `min_weeks`, `min_n` | The hold window in weeks and the minimum sample count. The caller chooses them. |
| `changed_paths` | Repo-relative paths the diff touches. |
| `gate_globs` | Protected globs. The caller reads them from the trusted base revision. |
| `proposer_family`, `rater_family` | Who wrote and who rated the change, supplied by the harness. They must be two different known families (Claude, Codex or human). |
| `tier3` | True for a high-stakes change. |
| `score` | The change's score. Auto-eligible only from 0.85 to 0.95. |
| `human_required`, `requires_human` | Either one true sends an in-band change to a human. |

The verdicts, in the order the checks run:

| Stage | Verdict | Reason |
|---|---|---|
| measure | `reject` | `measurement_missing` |
| prove | `reject` | `fg_approval_missing` |
| hold | `hold` | `hold_evidence_insufficient` |
| learn | `blocked_gate_edit` | `gate_file_touched` |
| learn | `reject` | `cross_model_independence_failed` |
| learn | `needs_human` | `tier3_requires_human` or `human_required` |
| learn | `promote_eligible` | `auto_band_clear` |
| learn | `loop` | `score_outside_auto_band` |

## Files

- `protocol_gate.py`: the gate. `evaluate()` is the entry point.
- `protocol_limits.py`: constants. The gate reads only `AUTO_SCORE_MIN` and
  `AUTO_SCORE_MAX` (the auto band). The others (hold defaults, time limits and a
  9.5 Tier-3 score floor) are not read by anything in this repo.
- `tests/test_protocol_gate.py`: the oracle.
- `bin/check.sh`: the local check.
- `docs/`: source of the published write-up (GitHub Pages).
- `.github/polish/`: review ratings and their dossier. Not published.

## What is here, and what is not

This is the pure gate plus its oracle, extracted from a larger private
orchestration loop. The impure half, the miner that reads the running system's
history and the applier that would act on a `promote_eligible` verdict, stays
private. It is also, deliberately, not cleared to act on its own yet: the
human-approval ledger is empty (so the gate rejects essentially everything today)
and the applier still reads its trust facts from the environment rather than from
verified artifacts. The whole layer runs proposal-only, with a human running the
apply step by hand. The write-up explains why that is the design rather than a
limitation.

## License

MIT (see LICENSE).
