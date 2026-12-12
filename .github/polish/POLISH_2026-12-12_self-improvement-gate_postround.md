# Polish: self-improvement-gate, round 1 re-rate

*Generated 2026-12-12 by Claude via the Polish protocol (Endenza `plugins/endenza/skills/polish/`).*

Same subject, bar and 19 categories as the round 0 doc (`.github/polish/POLISH_2026-12-12_self-improvement-gate.md`). Every category was re-scored from evidence at the new head, not carried over. Round 1 touched text only: `README.md`, one sentence of `docs/index.md`, one line of `CLAUDE.md`. No code, test or result changed.

```
Polish complete: OVERALL 77.2/100 → 80.8/100 (Δ +3.5, from unrounded values)
  craft 75.2 → 78.6/100 · fit 79.2 → 82.9/100

Top 3 closed gaps:
1. docs.readme README first screen: 7.3 → 8.5 (usage example with checked output, requirements, status, fact keys, verdicts)
2. ops.packaging Dependencies and Python version: 5.5 → 7.0 (Python 3.11+ and pytest now stated)
3. docs.claims Claims match the code: 7.0 → 8.0 ("fully-tested" replaced by the measured coverage)

Top 3 still open:
1. tests.branch-coverage: at 6.0; 32 guard lines still never run, and adding tests changes the published "8 passed" (owner's call)
2. gate.path-match: at 7.0; a security item is held for the owner, and the fix is in the gate file itself
3. gate.limits: at 6.5; six of eight constants are unused and the 9.5 Tier-3 floor is unenforced (owner's call)

Reports:
- .github/polish/POLISH_2026-12-12_self-improvement-gate.md (audit + plan)
- .github/polish/POLISH_2026-12-12_self-improvement-gate_postround.md (re-rate)
```

Page wording changes in this round (one): `docs/index.md:75` "eight tests, zero outside dependencies, pinning all five rules and finishing in about a hundredth of a second" became "eight tests pinning all five rules and finishing in about a hundredth of a second, and a gate with no dependencies beyond the Python standard library". The old phrase was loose because the tests need pytest.

## 2. Per-theme tables

### Gate correctness and safety

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| GATE1 | Purity: no I/O | 9.0 | 9.5 | 5 | 9.3 | 1.0 | Unchanged at this head: imports are standard library only (protocol_gate.py:15-23), no open, write, subprocess or environment read in 257 lines, mypy --strict clean. The README now says so (README.md:44). Nothing pins this in a test. Fit: Serves the stated objective directly (README.md:8-10, CLAUDE.md:32). Weight: A gate that never writes is the core promise of the README and CLAUDE.md. Evidence: `protocol_gate.py:15`, `CLAUDE.md:33`, `README.md:44` |
| GATE2 | Stage order and verdicts | 8.5 | 9.0 | 5 | 8.8 | 1.5 | Code unchanged: evaluate() runs the six checks in order with distinct verdicts (protocol_gate.py:225-257). The README now lists every verdict in run order (README.md:115-124). Lines 254-255 and 257 still never run in the suite. Fit: Matches invariants 1, 2 and 5 as written in README.md:20-35. Weight: Invariant 1 (un-collapsible) and invariant 5 (proposal-only) live here. Evidence: `protocol_gate.py:225`, `README.md:115` |
| GATE3 | Fail-closed input handling | 7.5 | 8.0 | 4 | 7.8 | 2.5 | Code unchanged: junk input fails closed (protocol_gate.py:76-209); the ledger is still read twice (lines 232 and 235) and min_weeks=0, min_n=0 are accepted (line 188). The README now tells callers to pass a list (README.md:103), which documents the limit but does not remove it. Fit: Fail-closed behavior is invariant 3 (README.md:27-29) and is mostly delivered. Weight: Invariant 3 promises that unknown or malformed input never helps a proposal. Evidence: `protocol_gate.py:232`, `README.md:103` |
| GATE4 | Gate-file path matching | 7.0 | 7.0 | 5 | 7.0 | 3.0 | Code unchanged: normalization and traversal refusal (protocol_gate.py:87-98), matching at line 128. The security item held for the owner is still open. Fit: The self-protecting claim (README.md:22-26) holds for clean input; the held item limits how far it holds. Weight: Self-protection (invariant 2) is the headline of the repo and the write-up. Evidence: `protocol_gate.py:87`, `protocol_gate.py:128`, `README.md:22` |
| GATE5 | Limits module | 6.0 | 7.0 | 2 | 6.5 | 4.0 | Module unchanged: eight constants, two read by the gate (protocol_limits.py:10-19, protocol_gate.py:23); the 9.5 Tier-3 floor is still unenforced. The README now says which constants the gate reads (README.md:129-131). Fit: A reader no longer has to guess what is enforced; the unused constants remain. Weight: Small file, but a reader uses it to see what the gate enforces. Evidence: `protocol_limits.py:10`, `protocol_gate.py:23`, `README.md:129` |

### Test oracle

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| TESTS1 | Oracle covers the five invariants | 8.0 | 9.0 | 5 | 8.5 | 2.0 | Unchanged: 8 tests tied to named invariants (tests/test_protocol_gate.py:44-162); the 9.5 floor in the docstring (line 16) is untested and the comment at line 67 still calls a well-formed list malformed. Fit: Each of the five invariants in README.md:17-35 has at least one test. Weight: The README says the oracle defines the cage. Evidence: `tests/test_protocol_gate.py:44`, `tests/test_protocol_gate.py:159`, `tests/test_protocol_gate.py:16` |
| TESTS2 | Fail-closed branch coverage | 5.5 | 6.5 | 4 | 6.0 | 4.5 | Tests unchanged: under the trace module 32 lines of protocol_gate.py still never run (guards at lines 78-219, plus 255 and 257). The README now states this with its method and date (README.md:56-59) instead of fully-tested. Fit: The claim is now honest; the fail-closed guards are still the least tested part. Weight: The guards that make the gate fail closed are what a safety reviewer probes first. Evidence: `protocol_gate.py:78`, `protocol_gate.py:255`, `README.md:56` |
| TESTS3 | Local check script | 8.0 | 8.5 | 3 | 8.3 | 2.0 | Script unchanged (bin/check.sh:3-6); 8 passed in 0.01s at this head. The README now names it as the check and says there is no CI by design (README.md:51-54). No lint or type step. Fit: Fits the no-CI rule; a cold reviewer sees no CI signal on the repo page. Weight: The house rule replaces CI with this script, so it is the only gate on changes. Evidence: `bin/check.sh:3`, `README.md:54`, `CLAUDE.md:26` |

### Repo documentation

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| DOCS1 | README first screen | 8.5 | 8.5 | 5 | 8.5 | 1.5 | What and why (README.md:3-10), a status line (15-17), requirements (41-45), a runnable example whose printed output was checked at this head (61-96), fact keys (99-111), verdicts (115-124) and a files list (126-135). The example sits below the five invariants, so the first screen still has no code. Fit: A reviewer can now understand and try the gate from the README alone. Weight: The portfolio links here; the README is the first thing read. Evidence: `README.md:15`, `README.md:61`, `README.md:126` |
| DOCS2 | Claims match the code | 8.0 | 8.0 | 4 | 8.0 | 2.0 | README.md:4 now says tested, and the coverage gap is stated with its number (README.md:56-59). The oracle docstring (tests/test_protocol_gate.py:16) still says Tier-3 needs 9.5 while protocol_gate.py:214-215 escalates any tier3 change. Line count (257) and run time (0.01s) hold. Fit: Honest limits are the repo's stated stance (README.md:43-53); two claims run ahead of the code. Weight: A safety repo loses trust fast if one claim is loose. Evidence: `README.md:4`, `README.md:56`, `tests/test_protocol_gate.py:16` |
| DOCS3 | Docstrings and fact keys | 8.0 | 8.5 | 3 | 8.3 | 2.0 | All 14 fact keys evaluate() reads are listed with their meaning in README.md:99-111, checked against protocol_gate.py:227-254. The evaluate() docstring itself still lists none. Fit: The input side of the contract is now written down. Weight: A caller needs the fact keys to use evaluate(). Evidence: `README.md:99`, `protocol_gate.py:225` |
| DOCS4 | Agent guidance (CLAUDE.md) | 9.0 | 9.0 | 1 | 9.0 | 1.0 | CLAUDE.md:9-38 gives test command, layout, house rules and invariants, and now names .github/polish/ as the review folder (line 21). The '8 passed' line (13) will need an update when tests are added. Fit: Keeps agent work inside the house rules. Weight: Helps agents working on the repo; a reviewer rarely reads it. Evidence: `CLAUDE.md:21`, `CLAUDE.md:13` |

### Published write-up

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| PAGE1 | Write-up clarity | 8.5 | 9.0 | 4 | 8.8 | 1.5 | A box for forwarded readers (docs/index.md:12-16), one idea per section (lines 25-81), plain words, about 1250 words for a stated 5 min read. Some paragraphs run long (line 27). Fit: Explains both the gate and why the acting half is off, which is the repo's point. Weight: The page is linked from the repo and is the argument for the design. Evidence: `docs/index.md:12`, `docs/index.md:65` |
| PAGE2 | Page matches the code | 8.5 | 9.0 | 4 | 8.8 | 1.5 | Stage order on the page (docs/index.md:49-55) matches protocol_gate.py:227-245; 'eight tests' matches; the dependency sentence now says the gate has no dependencies beyond the standard library (line 75). The live page was not rebuilt or viewed here. Fit: Every checked claim on the page now matches the repo. Weight: A published claim that the code contradicts is the worst kind of gap here. Evidence: `docs/index.md:49`, `docs/index.md:75`, `protocol_gate.py:227` |
| PAGE3 | Page layout and metadata | 8.0 | 8.0 | 2 | 8.0 | 2.0 | docs/_layouts/default.html has lang, a skip link (line 50), Open Graph and JSON-LD data (lines 12-47) and a no-flash theme script (line 38). Styles and fonts load from the hub site (line 40), which this environment could not reach, so the live render is unverified. Fit: Matches the other research notes, so the page reads as part of a series. Weight: Shared look comes from the hub site; this repo only owns the layout file. Evidence: `docs/_layouts/default.html:50`, `docs/_layouts/default.html:40` |
| PAGE4 | Privacy and scope | 8.5 | 8.5 | 3 | 8.5 | 1.5 | No employer or client names in the tree (grep). The private half is described only in general terms (README.md:45-53). The page carries a contact card the owner chose to publish (docs/index.md:18-21). Fit: The public/private split is stated plainly and kept. Weight: A public repo extracted from a private system must not leak the private side. Evidence: `README.md:45`, `docs/index.md:18` |

### Engineering basics

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| OPS1 | Dependencies and Python version | 6.5 | 7.5 | 3 | 7.0 | 3.5 | The README now states Python 3.11+ (because of datetime.UTC, protocol_gate.py:20) and pytest (README.md:41-45). Nothing machine-readable declares them: no pyproject.toml or requirements file. Fit: A reviewer knows what to install before the first run. Weight: A reviewer who cannot run the tests on the first try stops reading. Evidence: `README.md:43`, `protocol_gate.py:20` |
| OPS2 | Lint and types | 7.0 | 7.0 | 2 | 7.0 | 3.0 | mypy --strict still clean. ruff check still reports FURB188 at protocol_gate.py:96; ruff format would change 3 files, the same 3 as at BASE (the README example was formatted). No lint config. Fit: Readable as is; a reviewer running ruff sees one finding. Weight: Signals care, but correctness is carried by the tests. Evidence: `protocol_gate.py:96` |
| OPS3 | Repo hygiene and metadata | 9.0 | 9.0 | 2 | 9.0 | 1.0 | .gitignore covers caches (lines 1-4); 11 tracked files outside the review folder, none stray; the README now lists every file and folder (README.md:126-135). Repo metadata unchanged. Fit: A tidy tree matches the small-and-finished framing. Weight: Small, but a stray file or empty description reads as neglect. Evidence: `.gitignore:1`, `README.md:126` |

## 3. Composite score (importance-weighted /100)

```
theme                              CRAFT/10  FIT/10    WEIGHT(Σraw)   contrib
─────────────────────────────────────────────────────────────────────────────
Gate correctness and safety (5 cats)     7.83    8.26      21 (31.8%)     25.71
Test oracle (3 cats)                   7.17    8.04      12 (18.2%)     13.85
Repo documentation (4 cats)            8.27    8.38      13 (19.7%)     16.42
Published write-up (4 cats)            8.42    8.73      13 (19.7%)     16.95
Engineering basics (3 cats)            7.36    7.79       7 (10.6%)      8.03
─────────────────────────────────────────────────────────────────────────────
Σraw weight = 66
Overall Craft /100 = 10 × Σ(wᵢ·craftᵢ) = 78.6
Overall Fit   /100 = 10 × Σ(wᵢ·fitᵢ)   = 82.9
OVERALL       /100 = (Craft + Fit) / 2 = 80.8
```

**OVERALL 80.8 / 100** (craft 78.6, fit 82.9).

Bars: OVERALL ≥ 85: not met. No craft or fit below 7: not met (gate.limits, tests.branch-coverage, ops.packaging). Every weight-5 category at 8 or more: not met (gate.path-match).

## 4. Top 10 highest-leverage gaps

| # | Gap | Category | Gap × weight | Estimated cost | Round target |
|---|---|---|---|---|---|
| 1 | Add tests for every guard branch (guards-tested) once the owner agrees to change the published test count. | tests.branch-coverage Fail-closed branch coverage | 18.0 | M | R2 |
| 2 | Owner decision on the held security item (held-item). | gate.path-match Gate-file path matching | 15.0 | S | R2 |
| 3 | Add a pyproject.toml if the owner wants one (declared). | ops.packaging Dependencies and Python version | 10.5 | S | R2 |
| 4 | Owner decision: read the ledger into a list once in evaluate (ledger-once). The gate file is itself gate-listed, so this is not a cleanup change. | gate.fail-closed Fail-closed input handling | 10.0 | S | R2 |
| 5 | Owner decides whether the 9.5 floor is the gate's or the human's, then align the docstring (docstring-true). | tests.invariant-map Oracle covers the five invariants | 10.0 | S | R2 |
| 6 | Owner decides whether the 9.5 floor is the gate's job (tier3-floor); then enforce it or remove it from the limits. | gate.limits Limits module | 8.0 | S | R2 |
| 7 | Align the Tier-3 sentence after the owner's call (tier3-docstring). | docs.claims Claims match the code | 8.0 | S | R2 |
| 8 | Pin the human_required and loop verdicts with tests (all-verdicts-tested), with the owner's consent. | gate.stage-order Stage order and verdicts | 7.5 | S | R2 |
| 9 | Move a two-line call example near the top (example-early). | docs.readme README first screen | 7.5 | S | R2 |
| 10 | Add optional ruff and mypy steps to bin/check.sh (lint-step) after the lint findings are settled. | tests.runner Local check script | 6.0 | S | R2 |

## Deltas against round 0

OVERALL 77.2 → 80.8 (Δ +3.5); craft 75.2 → 78.6; fit 79.2 → 82.9.

| Category | Before | After | Δ |
|---|---|---|---|
| gate.limits Limits module | 6.0 | 6.5 | +0.5 |
| tests.branch-coverage Fail-closed branch coverage | 5.8 | 6.0 | +0.2 |
| docs.readme README first screen | 7.3 | 8.5 | +1.2 |
| docs.claims Claims match the code | 7.0 | 8.0 | +1.0 |
| docs.api-docs Docstrings and fact keys | 7.3 | 8.3 | +1.0 |
| docs.agent-guide Agent guidance (CLAUDE.md) | 8.5 | 9.0 | +0.5 |
| page.consistency Page matches the code | 8.3 | 8.8 | +0.5 |
| ops.packaging Dependencies and Python version | 5.5 | 7.0 | +1.5 |
| ops.hygiene Repo hygiene and metadata | 8.5 | 9.0 | +0.5 |

## Stall guard

One round is done. Round 1 closed 3.5 of the 7.8 points between round 0 and the 85 target, about 45% of the remaining gap, so it was not a weak round. The loop is not parked, but every remaining item now needs an owner decision before it can move:

- Round 2 would add tests for the guard branches and the two untested verdicts, plus an I/O-ban test, and update "8 passed" in the README, CLAUDE.md and the page in one change. Estimated OVERALL gain: about 2 to 3 points.
- It would also act on the held security item and the Tier-3 floor, read the ledger once in `evaluate()`, fix the one ruff finding, and add a `pyproject.toml`. These all touch `protocol_gate.py` or the oracle, which the repo treats as gate files.
- Reaching 85 is likely with Round 2. Clearing the no-craft-below-7 bar needs the guard tests (tests.branch-coverage) and a decision on the unused constants (gate.limits).

## Open questions for human judgment

1. A security item in gate-file path matching is held for you (gate.path-match). Fix it in the gate, or state it as the caller's job?
2. Should the gate enforce the 9.5 Tier-3 floor, or should the oracle docstring say the human applies it?
3. May Round 2 add tests, changing "8 passed" in the README, CLAUDE.md and the page?
4. The house rule says no pull request unless asked (CLAUDE.md:24). This pass opened one because the review request asked for it. Confirm that is what you want.
5. The live page was not rebuilt or viewed in a browser here. Please check it after merge.
