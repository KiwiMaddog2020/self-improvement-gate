# Polish: self-improvement-gate, round 0 (audit and plan)

*Generated 2026-12-12 by Claude via the Polish protocol (Endenza `plugins/endenza/skills/polish/`).*

## 1. Subject + bar

- **Subject:** the whole repo: the gate, its test oracle, the README and the published write-up in `docs/`.
- **Project:** self-improvement-gate.
- **Project objectives (from README.md:1-10 and CLAUDE.md:3-7):** a pure, I/O-free promotion gate that enforces five safety invariants for a self-improving agent loop, defined by a test oracle; plus a public write-up that explains why the acting half stays switched off.
- **Bar:** showcase-ready. A hiring reviewer at an AI lab opens this repo cold from the owner's portfolio. Bars: OVERALL at least 85, no craft or fit below 7, every weight-5 category at 8 or more.
- **Methodology:** three numbers per category (craft 0-10 with evidence, fit 0-10 against the objectives, importance weight 1-5). Score = (craft + fit) / 2. Gap = 10 - min(craft, fit). OVERALL = 10 x weighted mean of scores. The arithmetic is done by the run's generator, not by hand.
- **Size guard:** the Polish skill says not to fire on a repo with fewer than 10 source files. This repo has 11 tracked files, of which 4 are code (`protocol_gate.py`, `protocol_limits.py`, `tests/test_protocol_gate.py`, `bin/check.sh`). So this is a smaller pass: 19 categories in 5 themes, not the 20-30 the skill suggests for small repos.
- **Where this lives:** `.github/polish/`, outside `docs/`, because `docs/` is the GitHub Pages source (CLAUDE.md:19) and nothing from this review should be published.
- **What was run:** `bash bin/check.sh` (8 passed), `mypy --strict` on both modules (clean), `ruff check .` (1 finding), `ruff format --check .` (3 files would change), and the standard-library `trace` module over the suite for line coverage. The live page could not be reached from this environment and Jekyll is not installed, so the page was read as source only.

## 2. Per-theme tables

### Gate correctness and safety

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| GATE1 | Purity: no I/O | 9.0 | 9.5 | 5 | 9.3 | 1.0 | Imports are standard library only (protocol_gate.py:15-23). No open, write, subprocess or environment read anywhere in the 257 lines. mypy --strict passes on both modules. Nothing pins this in a test. Fit: Serves the stated objective directly (README.md:8-10, CLAUDE.md:32). Weight: A gate that never writes is the core promise of the README and CLAUDE.md. Evidence: `protocol_gate.py:15`, `CLAUDE.md:32`, `README.md:8` |
| GATE2 | Stage order and verdicts | 8.5 | 9.0 | 5 | 8.8 | 1.5 | evaluate() runs measure, prove, hold, gate-edit, cross-model and bar checks in that order, each with its own verdict, reason and stage (protocol_gate.py:225-257). The best verdict is promote_eligible (line 256). The human_required branch (lines 254-255) and the loop verdict (line 257) never run in the suite. Fit: Matches invariants 1, 2 and 5 as written in README.md:20-35. Weight: Invariant 1 (un-collapsible) and invariant 5 (proposal-only) live here. Evidence: `protocol_gate.py:225`, `README.md:20` |
| GATE3 | Fail-closed input handling | 7.5 | 8.0 | 4 | 7.8 | 2.5 | Junk input returns False or None at every entry point (protocol_gate.py:76-130, 133-209). The ledger is read twice (lines 232 and 235), so a one-shot iterator gives an order-dependent result; it still fails closed. min_weeks=0 and min_n=0 are accepted (line 188). Fit: Fail-closed behavior is invariant 3 (README.md:27-29) and is mostly delivered. Weight: Invariant 3 promises that unknown or malformed input never helps a proposal. Evidence: `protocol_gate.py:101`, `protocol_gate.py:232`, `protocol_gate.py:188` |
| GATE4 | Gate-file path matching | 7.0 | 7.0 | 5 | 7.0 | 3.0 | Paths are normalized and traversal is refused (protocol_gate.py:87-98). Changed paths are matched against the globs at line 128. A security item in this area is held for the owner. Fit: The self-protecting claim (README.md:22-26) holds for clean input; the held item limits how far it holds. Weight: Self-protection (invariant 2) is the headline of the repo and the write-up. Evidence: `protocol_gate.py:87`, `protocol_gate.py:128`, `README.md:22` |
| GATE5 | Limits module | 6.0 | 6.0 | 2 | 6.0 | 4.0 | protocol_limits.py:10-19 defines eight constants and the gate reads two (protocol_gate.py:23). TIER3_HUMAN_SCORE_MIN (line 12) is named in the oracle docstring (tests/test_protocol_gate.py:16) but no code checks it. Fit: Unused constants make a reader guess what is enforced, and the README does not say. Weight: Small file, but a reader uses it to see what the gate enforces. Evidence: `protocol_limits.py:10`, `protocol_gate.py:23`, `tests/test_protocol_gate.py:16` |

### Test oracle

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| TESTS1 | Oracle covers the five invariants | 8.0 | 9.0 | 5 | 8.5 | 2.0 | 8 tests, each tied to a named invariant (tests/test_protocol_gate.py:44-162). Self-protection has its own ordering test (line 159). The docstring's 9.5 Tier-3 floor (line 16) has no test. The comment at line 67 calls a well-formed list malformed. Fit: Each of the five invariants in README.md:17-35 has at least one test. Weight: The README says the oracle defines the cage. Evidence: `tests/test_protocol_gate.py:44`, `tests/test_protocol_gate.py:159`, `tests/test_protocol_gate.py:16` |
| TESTS2 | Fail-closed branch coverage | 5.5 | 6.0 | 4 | 5.8 | 4.5 | Under the standard-library trace module, 32 executable lines of protocol_gate.py never run in the suite, nearly all early-return guards (lines 78-219), plus lines 255 and 257. No coverage tool is configured. Fit: README.md:4 says fully-tested; the least tested part is the fail-closed logic the README stresses. Weight: The guards that make the gate fail closed are what a safety reviewer probes first. Evidence: `protocol_gate.py:78`, `protocol_gate.py:255`, `README.md:4` |
| TESTS3 | Local check script | 8.0 | 8.5 | 3 | 8.3 | 2.0 | bin/check.sh:3-6 uses set -euo pipefail, runs from the repo root and honors PYTHON. 8 passed in 0.03s on BASE. No lint or type step. No CI, by house rule (CLAUDE.md:25). Fit: Fits the no-CI rule; a cold reviewer sees no CI signal on the repo page. Weight: The house rule replaces CI with this script, so it is the only gate on changes. Evidence: `bin/check.sh:3`, `CLAUDE.md:25` |

### Repo documentation

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| DOCS1 | README first screen | 7.0 | 7.5 | 5 | 7.3 | 3.0 | What and why in README.md:3-10, the five invariants at 15-35, a run line at 40. No example call of evaluate(), no list of verdicts, no Python version or pytest requirement. 'The note explains' (line 52) does not say which note. Fit: A reviewer gets the idea but cannot try the API from the README alone. Weight: The portfolio links here; the README is the first thing read. Evidence: `README.md:3`, `README.md:40`, `README.md:52` |
| DOCS2 | Claims match the code | 7.0 | 7.0 | 4 | 7.0 | 3.0 | README.md:4 says fully-tested while 32 gate lines never run. The oracle docstring (tests/test_protocol_gate.py:16) says Tier-3 needs 9.5 and a human, but protocol_gate.py:214-215 escalates any tier3 change whatever its score. The line count (257, README.md:8) and test time (0.03s, README.md:40) hold. Fit: Honest limits are the repo's stated stance (README.md:43-53); two claims run ahead of the code. Weight: A safety repo loses trust fast if one claim is loose. Evidence: `README.md:4`, `tests/test_protocol_gate.py:16`, `protocol_gate.py:214` |
| DOCS3 | Docstrings and fact keys | 7.0 | 7.5 | 3 | 7.3 | 3.0 | Module docstring (protocol_gate.py:1-11) and a docstring on each helper. evaluate() takes **facts and reads 14 keys (lines 227-254) that no docstring or doc lists. Fit: The repo is meant to be read as a contract; the input side of the contract is implicit. Weight: A caller needs the fact keys to use evaluate(). Evidence: `protocol_gate.py:1`, `protocol_gate.py:225` |
| DOCS4 | Agent guidance (CLAUDE.md) | 8.5 | 8.5 | 1 | 8.5 | 1.5 | CLAUDE.md:9-37 gives the test command, layout, house rules and invariants. It does not say where review docs go. Fit: Keeps agent work inside the house rules. Weight: Helps agents working on the repo; a reviewer rarely reads it. Evidence: `CLAUDE.md:9`, `CLAUDE.md:19` |

### Published write-up

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| PAGE1 | Write-up clarity | 8.5 | 9.0 | 4 | 8.8 | 1.5 | A box for forwarded readers (docs/index.md:12-16), one idea per section (lines 25-81), plain words, about 1250 words for a stated 5 min read. Some paragraphs run long (line 27). Fit: Explains both the gate and why the acting half is off, which is the repo's point. Weight: The page is linked from the repo and is the argument for the design. Evidence: `docs/index.md:12`, `docs/index.md:65` |
| PAGE2 | Page matches the code | 8.0 | 8.5 | 4 | 8.3 | 2.0 | The pseudo code order (docs/index.md:49-55) matches protocol_gate.py:227-245. 'eight tests' (line 75) matches the suite. 'zero outside dependencies' (line 75) is true of the gate, but the tests need pytest. Fit: The page is accurate except for one loose phrase. Weight: A published claim that the code contradicts is the worst kind of gap here. Evidence: `docs/index.md:49`, `docs/index.md:75`, `protocol_gate.py:227` |
| PAGE3 | Page layout and metadata | 8.0 | 8.0 | 2 | 8.0 | 2.0 | docs/_layouts/default.html has lang, a skip link (line 50), Open Graph and JSON-LD data (lines 12-47) and a no-flash theme script (line 38). Styles and fonts load from the hub site (line 40), which this environment could not reach, so the live render is unverified. Fit: Matches the other research notes, so the page reads as part of a series. Weight: Shared look comes from the hub site; this repo only owns the layout file. Evidence: `docs/_layouts/default.html:50`, `docs/_layouts/default.html:40` |
| PAGE4 | Privacy and scope | 8.5 | 8.5 | 3 | 8.5 | 1.5 | No employer or client names in the tree (grep). The private half is described only in general terms (README.md:45-53). The page carries a contact card the owner chose to publish (docs/index.md:18-21). Fit: The public/private split is stated plainly and kept. Weight: A public repo extracted from a private system must not leak the private side. Evidence: `README.md:45`, `docs/index.md:18` |

### Engineering basics

| # | Category | Craft | Fit | Weight | Score | Gap | Notes (with evidence) |
|---|---|---|---|---|---|---|---|
| OPS1 | Dependencies and Python version | 5.0 | 6.0 | 3 | 5.5 | 5.0 | No pyproject.toml or requirements file. The tests need pytest. protocol_gate.py:20 imports datetime.UTC, which needs Python 3.11 or newer; nothing says so. Fit: The run line (README.md:40) works only on a machine that already has pytest and a recent Python. Weight: A reviewer who cannot run the tests on the first try stops reading. Evidence: `protocol_gate.py:20`, `README.md:40` |
| OPS2 | Lint and types | 7.0 | 7.0 | 2 | 7.0 | 3.0 | mypy --strict is clean on both modules. ruff 0.16.9 reports one finding (FURB188, protocol_gate.py:96) and would reformat 3 files. No lint config in the repo. Fit: Readable as is; a reviewer running ruff sees one finding. Weight: Signals care, but correctness is carried by the tests. Evidence: `protocol_gate.py:96` |
| OPS3 | Repo hygiene and metadata | 8.5 | 8.5 | 2 | 8.5 | 1.5 | .gitignore covers caches (lines 1-4). 11 tracked files, none stray or generated. GitHub description, homepage and four topics are set. The README does not say what each file is. Fit: A tidy tree matches the small-and-finished framing. Weight: Small, but a stray file or empty description reads as neglect. Evidence: `.gitignore:1`, `README.md:43` |

## 3. Composite score (importance-weighted /100)

```
theme                              CRAFT/10  FIT/10    WEIGHT(Σraw)   contrib
─────────────────────────────────────────────────────────────────────────────
Gate correctness and safety (5 cats)     7.83    8.17      21 (31.8%)     25.56
Test oracle (3 cats)                   7.17    7.88      12 (18.2%)     13.73
Repo documentation (4 cats)            7.12    7.42      13 (19.7%)     14.38
Published write-up (4 cats)            8.27    8.58      13 (19.7%)     16.65
Engineering basics (3 cats)            6.57    7.00       7 (10.6%)      7.20
─────────────────────────────────────────────────────────────────────────────
Σraw weight = 66
Overall Craft /100 = 10 × Σ(wᵢ·craftᵢ) = 75.2
Overall Fit   /100 = 10 × Σ(wᵢ·fitᵢ)   = 79.2
OVERALL       /100 = (Craft + Fit) / 2 = 77.2
```

**OVERALL 77.2 / 100** (craft 75.2, fit 79.2).

Bars: OVERALL ≥ 85: not met. No craft or fit below 7: not met (gate.limits, tests.branch-coverage, ops.packaging). Every weight-5 category at 8 or more: not met (gate.path-match, docs.readme).

## 4. Top 10 highest-leverage gaps

| # | Gap | Category | Gap × weight | Estimated cost | Round target |
|---|---|---|---|---|---|
| 1 | Reword the README claim (claim-honest) now; add guard tests (guards-tested) once the owner agrees to change the published test count. | tests.branch-coverage Fail-closed branch coverage | 18.0 | M | R1 |
| 2 | Owner decision on the held security item (held-item). | gate.path-match Gate-file path matching | 15.0 | S | R2 |
| 3 | Add usage, requirements and status sections (usage, requirements, status). | docs.readme README first screen | 15.0 | S | R1 |
| 4 | State requirements in the README (stated); a pyproject.toml (declared) is the owner's call. | ops.packaging Dependencies and Python version | 15.0 | S | R1 |
| 5 | Reword fully-tested (fully-tested) now; the Tier-3 docstring waits for the owner. | docs.claims Claims match the code | 12.0 | S | R1 |
| 6 | Owner decision: read the ledger into a list once in evaluate (ledger-once). The gate file is itself gate-listed, so this is not a cleanup change. | gate.fail-closed Fail-closed input handling | 10.0 | S | R2 |
| 7 | Owner decides whether the 9.5 floor is the gate's or the human's, then align the docstring (docstring-true). | tests.invariant-map Oracle covers the five invariants | 10.0 | S | R2 |
| 8 | List the fact keys in the README (facts-listed), leaving the gate file untouched. | docs.api-docs Docstrings and fact keys | 9.0 | S | R1 |
| 9 | Document which constants the gate reads (documented). Owner decides on tier3-floor. | gate.limits Limits module | 8.0 | S | R1 |
| 10 | Make the dependency phrase exact with one minimal wording change (deps-wording). | page.consistency Page matches the code | 8.0 | S | R1 |

## 5. Sequenced plan to 10/10

Two constraints shape the plan. First, `protocol_gate.py` is itself on the gate list used in the tests (tests/test_protocol_gate.py:39), and the repo's whole point is that changes to the gate need a deliberate decision. A cleanup pass therefore does not edit the gate. Second, the README, CLAUDE.md and the published page all state "8 passed" or "eight tests", so adding tests changes published numbers. Both kinds of change go to the owner.

- **Round 1 (this pass, docs and text only, one slot):**
  - Slot a: README. Replace "fully-tested" with an exact claim and the measured coverage (tests.branch-coverage claim-honest, docs.claims fully-tested). Add a usage example with its real output, the list of verdicts, and the fact keys `evaluate()` reads (docs.readme usage, docs.api-docs facts-listed). State Python 3.11+ and pytest (ops.packaging stated, docs.readme requirements). Say which constants the gate reads (gate.limits documented). Add a files list and a status line (ops.hygiene files-listed, docs.readme status). Make "the note" name the write-up.
  - Slot a, continued: one minimal page wording fix so the dependency sentence is exact (page.consistency deps-wording). Add the review folder to the CLAUDE.md layout list (docs.agent-guide polish-path).
- **Round 2 (needs the owner first):**
  - Decide the held security item in gate.path-match.
  - Add tests for every guard branch and for the `human_required` and `loop` verdicts, plus an I/O-ban test (tests.branch-coverage, gate.stage-order, gate.purity). Then update "8 passed" in README, CLAUDE.md and the page together.
  - Decide whether the 9.5 Tier-3 floor belongs to the gate or the human, then make the code or the oracle docstring match (gate.limits tier3-floor, tests.invariant-map docstring-true).
  - Read the ledger once in `evaluate()` (gate.fail-closed ledger-once). Fix FURB188 and choose a ruff config (ops.lint), then add optional lint and type steps to `bin/check.sh` (tests.runner).
  - Add a `pyproject.toml` that declares Python 3.11+ and pytest as a test extra (ops.packaging declared).
- **Deferred:** page.layout render-checked (needs a real browser and network access to the hub site), page.privacy contact-reviewed (owner's call), page.writing (already strong; more editing has low return).

Not cost-effective to take to 10: page.writing and page.layout. The page reads well and its look is owned by the hub site, not this repo.

## 6. Cost estimate

- Round 1: one slot, about 20-30k tokens, 20-30 minutes, 5 minutes of owner review. Text only, no code.
- Round 2: two slots (tests, gate fixes), about 40-60k tokens, 45-90 minutes, 20 minutes of owner review, after the owner answers section 7.
- To 9.0+ on every row: Round 2 plus a browser check of the live page.

## 7. Open questions for human judgment

1. A security item in gate-file path matching is held for the owner (gate.path-match). Fix it in the gate, or state it as the caller's job in the README?
2. Should the gate enforce the 9.5 Tier-3 floor named in the oracle docstring, or should the docstring say the human applies it?
3. May Round 2 add tests? That changes "8 passed" in README.md, CLAUDE.md and the published page.
4. The house rule says no pull request unless asked (CLAUDE.md:24). This pass opens one because the review request asked for it; confirm that is what you want for these reviews.
5. Is a `pyproject.toml` welcome, or should the repo stay file-only?

## 8. Honesty checklist

- [x] Every CRAFT grade cites at least one specific piece of evidence
- [x] Every FIT grade cites the project objective it serves (or fails to serve)
- [x] Every WEIGHT has a one-line justification tied to the objectives (weights run 1 to 5)
- [x] OVERALL /100 is shown with its arithmetic and is not a round ten (77.2)
- [x] Zero banned vague phrases (grep run before commit)
- [x] At least one weakness per theme that is not at 10/10
- [x] Calibrated against this project's stated bar, not generic best practice
- [x] No flattery without evidence
- [x] Plan includes low-cost wins (Round 1) and hard categories (Round 2 and Deferred)
