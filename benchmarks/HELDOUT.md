# Held-out benchmark questions (frozen)

These files are the frozen held-out set. They have been used in the runs below and are no longer unseen.

| File | Version | Questions | SHA-256 |
| --- | --- | ---: | --- |
| `fixture-heldout-v1.json` | `fixture-heldout-v1` | 1 | `69560d38b55c56cdb2e8f8c138da01609ae3da850fed36d2d4f0c717087743eb` |
| `markovjunior-heldout-v1.json` | `markovjunior-heldout-v1` | 3 | `550f773b16ca647a6c49ea0d49a95a1c15816f18ec806891541b2df0ec9650b0` |

Frozen on 14 November 2026 by Rosa Cortes. The questions were drafted with Claude and checked by hand against the source and the extracted graph. Three are multi-hop paths (depth 2, 3 and 2) and one is a reverse dependency (depth 1). Each file uses the same source snapshot hash as its development benchmark.

## Rules

- **Do not run these questions** during development, prompt or retrieval tuning, or smoke tests. Run them only in a formal evaluation, after its settings are fixed and recorded.
- **Do not edit a frozen file.** `tests/test_evaluation.py` checks the hashes above, so an edit fails the test suite. To change a question, publish a new version (for example `-heldout-v2`) and freeze it in this table.
- **Record every run.** Note each formal run against a held-out file here, with its run ID and date. A held-out file that has been run is no longer unseen for later experiments.
- **Second review.** A second reviewer, such as Victor, should review the questions before the formal run. Record that review as a new version, because changing the `review` block changes the hash.

## Runs

| Date | File | Run ID | Model | Answers | Run directory | Review |
| --- | --- | --- | --- | ---: | --- | --- |
| 30 Nov 2026 | `fixture-heldout-v1.json` | `run:9cee087c797649298665eadfb8cd871c` | Qwen3-4B-Instruct-2507 @ `cdbee75` | 2 | `artifacts/evaluations/fixture-heldout-v1/` | Blind, Rosa Cortes, 30 Nov 2026 |
| 30 Nov 2026 | `markovjunior-heldout-v1.json` | `run:0077a88bd8404403afa6ce4323e19d43` | Qwen3-4B-Instruct-2507 @ `cdbee75` | 6 | `artifacts/evaluations/markov-heldout-v1/` | Blind, Rosa Cortes, 30 Nov 2026 |
| 19 Dec 2026 | `fixture-heldout-v1.json` | `run:64d2a654b9bb4ca098db2dbd6fe3574b` | Qwen3-4B-Instruct-2507 @ `cdbee75` | 2 | `artifacts/evaluations/fixture-heldout-v1-rerun-2026-12-19/` | Pending |
| 19 Dec 2026 | `markovjunior-heldout-v1.json` | `run:225f90592d444853bbdf44bb8bab358c` | Qwen3-4B-Instruct-2507 @ `cdbee75` | 6 | `artifacts/evaluations/markov-heldout-v1-rerun-2026-12-19/` | Pending |

Both MarkovJunior runs record a partial extraction (NuGet vulnerability warnings only). The December rerun used `--allow-partial`. Grades for the November runs are in `review.json`, and `archie analyze` output is in `analysis.json`.

Result, preliminary (4 questions, one reviewer): graph mode answered 4 of 4 questions and source mode 3 of 4, but mean F1 with abstentions as 0 was 0.13 for graph mode and 0.17 for source mode. Source mode was better on one question; the three multi-hop questions were ties at F1 0. Graph mode had 2 unsupported claims out of 5, source mode 1 out of 3. Neither acceptance criterion on accuracy or unsupported claims was met.
