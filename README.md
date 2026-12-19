# ArchiE Graphs

The first working milestone indexes a local C# solution into validated, source-backed JSON artifacts. Python orchestrates the workflow; a separate Roslyn process resolves C# symbols. Indexing and graph queries need no model runtime. Source retrieval optionally uses local Sentence Transformers embeddings.

## Setup

See the [Codex or Claude Code quickstart](RUN_WITH_CODEX_OR_CLAUDE.md) to run the fixture with a coding assistant.

Requires Python 3.11+ and the .NET 10 SDK. Run from this directory:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -e . -r requirements-dev.txt
dotnet build extractor/ArchiE.Extractor/ArchiE.Extractor.csproj
dotnet build fixtures/csharp/Fixture.sln
.venv/bin/python -m pytest -q
.venv/bin/archie index fixtures/csharp/Fixture.sln
```

Use an editable source install for this milestone: the CLI locates the built extractor beside the Python source. Standalone wheel deployment is not supported yet. Integration tests skip explicitly if the extractor has not been built; set `ARCHIE_REQUIRE_INTEGRATION=1` to make such a skip fail instead.

For a reproducible environment, install the exact versions used by CI instead of the ranges above. `global.json` selects a .NET 10 SDK, and the extractor's `packages.lock.json` pins its NuGet packages:

```sh
.venv/bin/python -m pip install -r requirements-lock.txt
.venv/bin/python -m pip install --no-deps -e .
dotnet restore extractor/ArchiE.Extractor/ArchiE.Extractor.csproj --locked-mode
```

GitHub Actions (`.github/workflows/ci.yml`) runs these steps on every push and pull request from a clean checkout. It builds the extractor and the fixture, runs the test suite with `ARCHIE_REQUIRE_INTEGRATION=1`, and fails if the run leaves changes in the working tree. Optional retrieval and answering models are not installed in CI. Tests that need them are skipped, and that skip is not a failure.

The SDK installation used during development reports `NETSDK1226` and cannot resolve its distro-specific apphost. On that installation, both build commands need:

```sh
dotnet build extractor/ArchiE.Extractor/ArchiE.Extractor.csproj -p:AllowMissingPrunePackageData=true -p:UseAppHost=false
dotnet build fixtures/csharp/Fixture.sln -p:AllowMissingPrunePackageData=true -p:UseAppHost=false
```

These flags work around that local installation; a normal SDK should use the standard commands.

If the fixture solution build fails without a reported error, try building the
app project and then building the solution with one MSBuild worker:

```sh
dotnet build fixtures/csharp/App/App.csproj
dotnet build fixtures/csharp/Fixture.sln --no-restore -m:1
```

The app project restores and builds its referenced Core project. If the builds
pass but indexing reports that Roslyn's build host exited before connecting
to its pipe, record the extractor error and `dotnet --info` from the same
shell. Retry the indexing command in a local shell with the SDK selected by
`global.json` to see whether the startup failure is specific to the managed
environment.

## Indexing, step by step

1. `archie index` checks the input and creates a staging directory with a `building` manifest.
2. Python sends a versioned request to the Roslyn process, enforcing a 120-second timeout.
3. Roslyn loads the solution and resolves types, methods, inheritance, interface implementation, method calls, field types, and constructor dependencies. IDs contain project paths and documentation symbol identities. Edges contain inclusive source spans. Unresolved calls and compiler errors become diagnostics.
4. Python validates JSON Schema, unique IDs, project membership, edge endpoints, source containment, and source ranges. Unsupported or unbacked edges cannot enter the index.
5. Python writes extractor output, graph records, source snapshots, and diagnostics. It validates the complete manifest and renames the staging directory atomically.
6. Errors preserve a failed manifest in the staging directory. CLI failures return exit code 1; successful output identifies the published directory.

```sh
.venv/bin/archie index fixtures/csharp/Fixture.sln --output artifacts/index
```

Published indexes contain `manifest.json`, `extractor.json`, `graph.json`, `source-chunks.jsonl`, and `diagnostics.json`. Repeated extraction preserves content hashes, IDs, arrays, and source spans; index IDs and creation timestamps intentionally differ.

## Current boundaries

- Build or restore target projects before indexing so Roslyn can resolve references.
- Source and referenced projects must be inside the directory containing the input solution or project. Prefer a solution at the repository root for sibling projects.
- Relationships to external framework symbols are omitted. Partial extraction retains diagnostics and can produce a complete index of the validated subset; inspect `extractor.json` status.
- Published graph records remain JSON. The query layer builds a NetworkX `MultiDiGraph` from the validated extractor artifact, preserving parallel relationships and source evidence.
- Source snapshots use deterministic chunks of up to 40 lines and 2,000 characters, with exact UTF-16 source spans. Embedding-enabled indexes also split to the model token budget. Source and graph-augmented local answering are available; paired evaluation and human-reviewed development analysis are implemented. Formal atomic-fact grading and held-out evaluation remain pending.
- `field_use` links the owning type to the field type and cites the declaration. `parameter_type` links methods to their declared parameter types and also records constructor parameter dependencies on the owning type. `creates` links an indexed method to the type it instantiates, with the creation expression as evidence. `constructor_use` also retains the owning type dependency for object creation. Older indexes use `constructor_use` for constructor parameter types. Reindex to get the new edge kinds and field spans.
- `overrides` links an overriding method to its overridden declaration. `inherits` includes interface-to-interface inheritance. `calls` records statically resolved targets. External symbols are omitted and unresolved symbols remain diagnostics.
- Dependency extraction currently covers directly indexed named types. Array elements, generic type arguments, primary-constructor parameters, and constructor initializers are not traversed.
- Namespaces, capability probing, explicit cancellation messages, and full extractor failure contracts remain unfinished.
- Source files should remain unchanged during indexing. SDK, project imports, and external dependency changes are not yet captured in the source content hash.

Graph query milestone complete: direct/reverse dependencies, bounded neighborhoods, dependency paths, and cycle queries. Source retrieval and both local answer modes are implemented; human-reviewed development analysis is available. Next milestone: approve the formal scoring protocol, complete atomic-fact grading, and run held-out evaluation.

## Query direct dependencies

First index the fixture, then use the published directory printed by `archie index`:

```sh
.venv/bin/archie inspect dependencies artifacts/index/INDEX_DIRECTORY 'type:App%2FApp.csproj:T%3AFixture.App.Controller'
.venv/bin/archie inspect dependents artifacts/index/INDEX_DIRECTORY 'type:Core%2FCore.csproj:T%3AFixture.Core.IService' --limit 10
```

Replace `INDEX_DIRECTORY` with the actual directory name. Exact symbol IDs are available in that index's `extractor.json`; quoted IDs above apply to the supplied fixture.

For example, one of the Controller edges shows why it depends on
`Fixture.Core.IService`. The path in the source span is relative to the
fixture solution directory.

| From | Relationship | To | Source |
| --- | --- | --- | --- |
| `Fixture.App.Controller` | `field_use` | `Fixture.Core.IService` | [App/Controller.cs:7](fixtures/csharp/App/Controller.cs#L7) |

`dependencies` returns outgoing relationships; `dependents` returns incoming relationships while preserving their original `from` and `to` endpoints. Both inspect one hop over all relationship kinds, without aggregating method calls into type-level dependencies. Results include nodes, original edges and citations, extractor identity, extraction status, diagnostics, and a `truncated` flag. The edge limit defaults to 100 and accepts 1–1000; at most limit + 1 nodes are returned. Results are deterministic for identical input regardless of artifact array ordering.

Queries accept only complete published manifests, validate the extractor contract and source evidence, and reject unknown symbol IDs. Partial extraction remains queryable and is labeled in results. Original source files must remain available and unchanged for evidence validation; queries do not rerun extraction or verify source content hashes against current disk contents. Loading and validating the index is not bounded by the query result limit. Queries do not modify published indexes.

## Multi-hop graph queries

Use the same published index directory and exact symbol IDs:

```sh
.venv/bin/archie inspect neighborhood artifacts/index/INDEX_DIRECTORY 'type:App%2FApp.csproj:T%3AFixture.App.Controller' --max-depth 2
.venv/bin/archie inspect paths artifacts/index/INDEX_DIRECTORY 'type:App%2FApp.csproj:T%3AFixture.App.Controller' 'type:Core%2FCore.csproj:T%3AFixture.Core.BaseService' --max-depth 3 --max-paths 10
.venv/bin/archie inspect cycles artifacts/index/INDEX_DIRECTORY --max-depth 3 --max-paths 10
```

Re-index the fixture to include `Core/Cycles.cs`. It supplies a two-type field dependency cycle. No model runtime or new dependency is needed.

- `neighborhood` follows outgoing relationships breadth first; `--reverse` follows incoming relationships without reversing stored evidence. It returns edges expanded from nodes strictly inside the depth boundary, rather than every edge between returned nodes.
- `paths` returns directed simple paths between two symbols. Nodes cannot repeat within a path. Parallel relationships produce distinct edge paths. A query from a symbol to itself returns one empty path; use `cycles` for non-empty loops.
- `cycles` searches the whole index for directed simple cycles, including self-loops. Cycles begin at their smallest symbol ID, avoiding duplicate rotations. Parallel relationships produce distinct edge cycles. This is symbol-level evidence; method calls and type dependencies are not combined into inferred type-level paths.

New query limits:

| Option | Default | Allowed | Meaning |
| --- | --- | --- | --- |
| `--max-depth` | 2 for neighborhoods; 3 otherwise | 1–10 | Maximum edges per traversal path |
| `--max-nodes` | 100 | 1–1,000 | Maximum distinct nodes visited during search |
| `--max-edges` | 1,000 | 1–1,000 | Maximum neighborhood edges |
| `--max-paths` | 10 | 1–100 | Maximum returned paths or cycles |
| `--max-steps` | 10,000 | 1–100,000 | Maximum examined edges across path/cycle search, including dead ends |

Depth defines the requested search scope: longer paths are excluded and do not alone set `truncated`. Other exhausted limits produce `truncated: true` and `truncation_reasons`. Path/cycle result limits use one additional match to detect truncation; the node and step budgets still apply to that check. A truncated empty result does not prove no path or cycle exists. Traversal order is deterministic, but path results are not ranked by shortest length.

`paths` and `cycles` contain ordered lists of edge IDs. Their `edges` array holds each referenced edge once, with original source spans, kind, status, and confidence. `nodes` holds those endpoints (plus the source for a path query). All new results retain extractor provenance, extraction status, and diagnostics. At most 1,000 distinct edges can be returned by paths/cycles (100 paths × 10 edges). Limits apply after full index loading and validation; they do not cap input artifact size.

## Local source retrieval

Install the optional retrieval dependencies. GPU and CPU installations use the same model and portable JSON vector format. For the RTX 5080 tested on this machine:

```sh
.venv/bin/python -m pip install 'torch>=2.7,<3' --index-url https://download.pytorch.org/whl/cu128
.venv/bin/python -m pip install -e '.[retrieval]'
.venv/bin/archie index fixtures/csharp/Fixture.sln --output artifacts/index --embed --device auto
```

On a fresh CPU-only system, install PyTorch from its CPU wheel index first, then the retrieval extra:

```sh
.venv/bin/python -m pip install 'torch>=2.7,<3' --index-url https://download.pytorch.org/whl/cpu
.venv/bin/python -m pip install -e '.[retrieval]'
```

Use a compatible wheel for your GPU/driver; see https://pytorch.org/get-started/locally/. `--device auto` chooses CUDA when PyTorch reports it available, otherwise CPU. `--device cpu` forces portable CPU execution. Explicit `--device cuda` fails clearly when CUDA is unavailable; runtime failures do not silently switch devices. Existing indexing without `--embed` and all graph commands still work without these optional packages.

Query the directory printed by indexing:

```sh
.venv/bin/archie retrieve artifacts/index/INDEX_DIRECTORY 'Where does Controller receive IService and call Run?' --top-k 5 --device auto
```

Replace `INDEX_DIRECTORY` with the actual directory name. `--top-k` accepts 1–100. JSON output includes source text, stable chunk IDs, repository-relative paths, inclusive line/column citations, cosine scores, token counts, selected/skipped chunk counts, cache statistics, extraction status, and source diagnostics. Scores rank semantic similarity; they do not prove a chunk answers the question. Empty indexes are reported explicitly. Blank or over-budget queries fail rather than being silently truncated.

Provision dependencies including NuGet project references and both model caches while network access is available. For the default index output, run from the repository root:

```bash
.venv/bin/hf download sentence-transformers/all-MiniLM-L6-v2 --cache-dir artifacts/index/.models
.venv/bin/hf download Qwen/Qwen3-4B-Instruct-2507 --revision cdbee75f17c01a7cc42f958dc650907174af0554 --cache-dir artifacts/models
```

With a custom index output, provision MiniLM in that output directory's `.models` cache. When copying a published index, provision its recorded embedding revision in the new parent directory's `.models` cache using `hf download ... --revision REVISION`. Install runtime dependencies and build the extractor during setup. Archie commands can then run with networking disabled.

The adapter uses `sentence-transformers/all-MiniLM-L6-v2` (384 dimensions, 256-token input budget). Provision model files before use. The adapter loads only cached files and embedding inference and cosine search run locally. Repository content is never sent to a remote service. Queries reload the exact model commit recorded in `embeddings.json`. Runtime versions are also part of embedding identity; changed model/runtime identity requires re-indexing. CPU and GPU share that identity, excluding the CUDA wheel suffix, although floating-point scores can differ slightly.

`--embed` stores a validated `embeddings.json` beside the other index artifacts before atomic publication. Vectors are cached in `.embedding-cache.sqlite3` in the output root, keyed by text content and model identity. Re-indexing unchanged content reuses cached document vectors; changed text embeds only missing content. Repeated identical chunks share cache entries. Cache counts refer to distinct texts, not chunk occurrences. Model files live in the output root's `.models/` directory. Keep these caches for reuse; they are not required to copy the published index to another machine. Cache files contain source-derived vectors and model files, so store them with the same care as indexes. An empty source produces an `EMPTY_SOURCE` diagnostic.

Published retrieval indexes are self-contained source snapshots. They remain queryable if the source checkout changes or moves; no live source files are read during retrieval. New indexes also include source snapshots for graph span validation. Re-index earlier indexes to make graph operations independent of the original checkout. Old indexes without embeddings need re-indexing with `--embed`. Source coverage remains limited to files referenced by extracted nodes/edges. Chunk IDs now include content and position; adding earlier text can shift later chunk boundaries. The reusable cache follows exact chunk text, so shifted but identical text can still be reused. Line endings are normalized to LF; columns remain UTF-16 code units.

This milestone uses exact cosine search over JSON vectors in memory. Retrieval adds no vector service or approximate search; answering is a separate command. Full index loading and linear scans are suitable for the current local study; larger corpora may need another search implementation. Model weights must be provisioned locally before running the commands. Model/runtime identity changes invalidate reuse; changing only CPU versus GPU does not.

## Local answers with Qwen3-4B

Install the retrieval and answering extras; they use PyTorch/Transformers plus a JSON-schema token constraint library, without an additional runtime service.

```sh
.venv/bin/python -m pip install -e '.[retrieval,answering]'
``` The default language model is `Qwen/Qwen3-4B-Instruct-2507`, pinned to commit `cdbee75f17c01a7cc42f958dc650907174af0554`. Provision roughly 8 GB of model weights into `artifacts/models` before running the command. CUDA uses bfloat16; CPU uses float32 and needs substantially more RAM. CPU generation is supported but has not been benchmarked on this machine.

```sh
.venv/bin/archie ask artifacts/index/INDEX_DIRECTORY 'How does Controller use IService?' --mode source --device auto --format text
```

`INDEX_DIRECTORY` must be an embedding-enabled index. JSON is the default output; `--format text` prints a readable answer and cited file/line/column references. Each invocation retrieves source, assembles whole excerpts within the Qwen-token context budget, and generates claims in a separate local process. Repository content stays local. The embedding model and language model have different tokenizers; context limits use Qwen's actual chat-template token count, including instructions and the question.

Defaults are `--top-k 5`, `--context-budget 4096`, `--max-new-tokens 1024`, and `--timeout 180`. Context budgets accept 1–16,384 tokens, output limits 1–4,096 tokens, and deadlines up to 3,600 seconds. The generation deadline covers worker startup, weight loading, and inference. The subprocess is killed and waited for on timeout; tokenizers initialize in the parent before that deadline. Increase `--timeout` if local weight loading and generation need more time. Each call reloads the language model; a persistent worker is deferred until repeated-call latency warrants it.

Schema-constrained decoding filters generated tokens to produce a JSON object containing an abstention flag and claims with supplied evidence IDs. The runtime is also given the exact allowed citation IDs; the completed response is independently validated afterward. Unknown citations, missing citations, invalid JSON, and output-length stops produce a failed answer record and exit code 1. There is no silent response repair or automatic retry. If no evidence fits, generation is skipped and the result explicitly reports insufficient evidence. A model can also abstain when excerpts do not support an answer. Source text is treated as untrusted data in the prompt; this instruction is not a guarantee against prompt injection.

Successful JSON records include the question/index identity, selected chunk IDs, source evidence, raw model response, exact model revision, runtime/device/dtype, input/output token counts, latency, and context truncation. Failed generation records retain available evidence and raw output for diagnosis and are printed to stderr. Errors before answer assembly use the normal CLI failure JSON. Context truncation means some retrieved excerpts were omitted; top-k retrieval itself is not a completeness guarantee.

Citation IDs and source spans are validated against the excerpts supplied to the model. This does not establish that a claim follows from a cited passage, so generated claims have `support_status: uncertain`. They are not automatically labeled supported. Abstention also does not prove a feature is absent from the entire repository. Generation uses greedy decoding (`do_sample=False`); numerical differences across hardware/runtime versions can still affect output. Graph mode is described below; paired evaluation and human-reviewed development analysis are implemented. Formal atomic-fact grading and held-out evaluation remain pending.

Place the project you want to index inside `ignore/` (for example, `ignore/MyProject/`), then index its project file and query the generated index:

```sh
.venv/bin/archie index ignore/MyProject/MyProject.csproj --output artifacts/myproject-qwen --embed --device cuda
.venv/bin/archie ask artifacts/myproject-qwen/INDEX_DIRECTORY 'How is execution initialized and when does its main loop stop?' --top-k 8 --device cuda --format text
```

Re-use the published directory printed by indexing, replacing `INDEX_DIRECTORY` with that directory name. Preserve any extraction diagnostics reported for your project. Array/dynamic field types are omitted from dependency edges rather than crashing symbol lookup; their source text remains available to retrieval.

## Graph-augmented answers

Use the same embedding-enabled index and question with `--mode graph`:

```sh
.venv/bin/archie ask artifacts/index/INDEX_DIRECTORY 'What static call path connects Interpreter.Load to Node.Load?' --mode graph --top-k 8 --context-budget 4096 --device auto --format text
```

Source mode remains the default. Both modes use the same pinned Qwen model, greedy decoding, output limit, and total context-token ceiling. Graph evidence consumes that ceiling rather than adding an extra allowance. Up to half the budget remaining after the base prompt is allocated to graph paths (including graph instructions); retrieved source chunks fill the remainder and any unused graph allocation. Actual input token counts are recorded and can differ between modes. Equal ceilings do not establish a fair-quality comparison by themselves; reviewed benchmarks and controlled experiments remain necessary.

Graph mode resolves qualified names against the whole index and uses retrieved chunks to rank other seeds. Recognized call-path questions use bounded breadth-first search over static call edges so shorter complete paths reach the evidence budget first. Caller questions use incoming calls, direct subclass lists use incoming inheritance edges, and self-referential field questions use field self-loops. General questions search between named anchors first and share remaining slots across outgoing neighborhoods.

Search limits are five seeds, two neighborhood hops, twenty candidate paths, 100 visited nodes and thirty neighborhood edges per seed, and two returned paths plus 1,000 examined edges per ordered anchor pair. Explicit call-path searches allow three hops and up to five matches per endpoint. Neighborhood expansion stops after a node repeats, while retaining the closing relationship as evidence. Search limits apply after full index loading; graph mode does not provide an unbounded or exhaustive architecture search.

Every graph relationship must be extracted, connect its recorded endpoint IDs in order, and have source snapshot coverage at both ends of its span. Paths without that source backing are skipped and counted. Model prompts include node names/projects, relationship kinds, stored directions, original source spans, and source text clipped from indexed snapshots using UTF-16 columns. Relationships such as calls represent static symbol resolution, not guaranteed runtime dispatch. Class fields and method calls remain distinct symbol-level relations; no inferred type-level call edges are added.

JSON answer records use schema revision 3 in graph mode. The optional `graph_context` retains the selected paths, complete node/edge records and extractor provenance, supporting source chunks, seed IDs, search bounds, and truncation reasons. `graph_path` citations reference canonical node/edge IDs; text output lists the path and each relationship's file/line/column span. Context chunk IDs include the origins of clipped graph excerpts, even when the entire chunk was not sent to Qwen. Only source/graph evidence actually admitted to the prompt is permitted as a generated citation. Unknown IDs and malformed responses are still rejected, and claim support remains `uncertain`.

`run.truncated` reports either context omission or bounded graph search; `graph_context.diagnostics` gives the graph-specific reason. Empty graph evidence falls back to the same source-only prompt while retaining `mode: graph` and its diagnostics. No admitted evidence produces explicit abstention. Missing evidence or an empty bounded search does not prove no dependency exists.

Graph mode validates against the source snapshots in portable indexes and quotes indexed source. Re-index to query a newer source revision. Both modes warn when extraction was partial.

An offline CUDA smoke test on MarkovJunior answered `Interpreter.Load -> Node.Factory -> Node.Load` with a graph-path citation; source mode abstained for that question. Both modes abstained on an unsupported PostgreSQL question. These are plumbing and citation checks, not benchmark results. Generated records are under `artifacts/graph-answering-smoke/` and are intentionally ignored by Git.

## Development benchmarks and paired evaluation

See [why MarkovJunior is used for benchmarking](benchmarks/MARKOVJUNIOR.md) for the selection rationale, architectural coverage, limitations and original project citation.

The primary research focus is factual correctness on multi-hop C# architecture questions. The reviewed development labels and proposed human fact-F1 protocol are in [benchmarks/REVIEW.md](benchmarks/REVIEW.md) and [benchmarks/PROTOCOL.md](benchmarks/PROTOCOL.md). The current development benchmark JSON files record approval by Victor and Rosa Cortes on 2026-11-14. They contain 29 questions: 11 fixture questions and 18 MarkovJunior questions, with eight multi-hop questions and 21 controls. The original sixteen questions (five multi-hop and eleven controls) were expanded with thirteen questions from Rosa. These are development benchmarks, not a held-out research dataset; some original questions were used during earlier smoke tests.

A separate [frozen held-out set](benchmarks/HELDOUT.md) contains four questions: one fixture question and three MarkovJunior questions, including three multi-hop questions and one reverse-dependency control. No runs are recorded. A second review and fixed formal evaluation settings are still required before running it.

Before formal research runs, confirm the scoring protocol, abstention and exclusion policies, and separately reviewed held-out labels. Only after explicit review should a benchmark's review status become `approved` with a non-empty reviewer and an ISO-8601 review date. A source content hash freezes each indexed project. The fixture also records a project Git revision; this vendored MarkovJunior snapshot has no verified upstream Git revision, which is recorded as null rather than invented.

Install the optional model/evaluation dependencies with `pip install -e '.[retrieval,answering]'`. Run a reviewed benchmark using its matching embedding-enabled index:

```sh
.venv/bin/archie evaluate benchmarks/markovjunior-v1.json --index INDEX_DIR --output artifacts/evaluations/markov-v1 --seed 42 --top-k 8 --device auto
```

The default command rejects unreviewed benchmarks. For development only, explicitly add `--allow-draft`. A small smoke run can select individual questions:

```sh
.venv/bin/archie evaluate benchmarks/markovjunior-v1.json --index INDEX_DIR --output artifacts/evaluations/markov-smoke --seed 42 --allow-draft --question-id question:markov-static-path --question-id question:markov-insufficient --top-k 8 --device auto
```

This flag does not approve labels or authorize research claims. The question subset, benchmark contents/review state, source/index identity, embedding identity, model revision/runtime/device/dtype, hardware, Python version, software hash, generation limits, and graph bounds are frozen in the run record. Expected facts and rubric citations are never supplied to the language model. Both modes call the same workflow as `ask`, with equal context ceilings and generation settings. Question order is shuffled by the recorded seed; first-mode order alternates to counterbalance source-first and graph-first trials.

Rosa completed qualitative review of the earlier Qwen3-4B development runs on 2026-11-11. See [answer review](benchmarks/ANSWER_REVIEW.md) for per-mode grades and formatting caveats. On 2026-11-14, she reported human grading and paired analysis of 58 Claude Sonnet 5.5 answers across the expanded 29-question development set. Initial grading hid the mode; subsequent source-consistency corrections did not. See the [benchmark report](benchmarks/results/BENCHMARK-REPORT.md) for results and limitations. The Claude adapter was external to this repository; these results are separate from the local Qwen baseline and must not be pooled with it.

Development precision, recall and F1 are available through `archie analyze`. These grades score model-produced claims without further atomic splitting, so they do not complete the proposed atomic-fact protocol. Formal protocol approval, atomic-fact grading and held-out evaluation remain pending. Raw experiments and runner-generated summaries are preserved; a summary marked `pending_human_review` does not describe subsequent completed human grading.

Evaluation output contains:

- `experiment.json`: benchmark snapshot, exact execution order, raw answer records, failures, timestamps, and frozen settings. It is atomically checkpointed before and after each attempt.
- `summary.json`: status/failure counts, answer/abstention counts, structural citation checks, and mean token/latency observations. `factual_grading` remains `pending_human_review`; there is no automated correctness score.
- `review-template.json`: run and answer identifiers with blank grading fields keyed by claim and fact ID. Copy it to `review.json` and enter grades there. The template is created atomically after completion and never overwritten on resume.
- `review.MD`: questions, claims, cited source and graph excerpts, and the rubric. Use it alongside the grading JSON. Modes are visible.

Refresh the Markdown after editing grades with `.venv/bin/archie review-markdown RUN_DIR --index INDEX_DIR`. It reads the saved experiment, matching index, and `review.json` (or the template if no graded file exists).

Repeat the exact command to resume. Completed attempts, including failures, are never automatically retried. A process interrupted during an attempt leaves an in-flight checkpoint; resuming preserves that attempt as `EVALUATION_INTERRUPTED` and continues with the remaining schedule. To explicitly retry a question, use a new output directory and select it by question ID, preserving the old attempt. Changed benchmark/review metadata, settings, software, model identity, source/index, or question selection require a new directory. Concurrent writers to the same run directory are rejected with a process lock; locks are released when the process exits.

After a completed review, compute paired precision, recall, F1, abstentions, failures, context and latency per mode. The command reads the run, review and benchmark without modifying them, refuses incomplete or mismatched reviews, and records the hash of each input:

```sh
.venv/bin/archie analyze artifacts/evaluations/markov-v1 --review REVIEW.json --benchmark benchmarks/markovjunior-v1.json --output artifacts/evaluations/markov-v1/analysis.json
```

Abstentions on answerable questions are reported both excluded from F1 and as F1 = 0. Add `--subset NAME=REGEX` to report a group of question IDs separately. The current graded runs and the benchmark report are in [benchmarks/results](benchmarks/results/BENCHMARK-REPORT.md).

Structural checks verify cited source spans/chunk origins and canonical graph paths against the selected index. They do not judge truth, entailment, relevance, gold-fact coverage, unsupported claims, or correct abstention. Failed answers remain visible separately; a high citation-validity rate among accepted answers must not hide rejected generations. Development quality analysis uses completed human labels; the analysis command does not judge correctness itself. Formal atomic-fact grading and research claims still require the approved protocol and reviewed held-out evaluation. Do not use keyword matching as a substitute.

`latency_ms` remains worker generation latency, including model loading. The evaluator additionally records `pipeline_latency_ms` for retrieval, graph preparation, answer construction, and generation; model/tokenizer initialization before the run is not included. Means use successful attempts; failed-attempt counts and raw records remain available. Actual context usage may differ between modes despite equal ceilings. CPU generation may exceed the default deadline; select settings before starting a run and keep them fixed.

A partial extraction can be inspected or used with either ask mode. The CLI warns on stderr and extraction diagnostics are available in the published index. Missing relationships are inconclusive. Evaluation warns and rejects partial indexes by default. Use `--allow-partial` to run a development comparison, independently of `--allow-draft`. Experiment and summary JSON record extraction status, and `analyze` carries it forward and warns for partial runs.

Exit code 0 means the schedule completed without model failures or detected citation-record errors, not that answers were factually correct. Exit code 1 reports setup, resume, generation, or structural-check failures. Portable indexes work independently of the original checkout. Keep the benchmark, published index, local model caches, and complete output directory for reproducibility.

### Relationship coverage in reviewed runs

Pass `--index INDEX_DIRECTORY --relationship-gold GOLD.json` to `archie analyze` to track expected graph edges through the pipeline. The gold file maps benchmark question IDs to reviewed edge IDs, for example `{"question:example": ["edge:example"]}`. Use exact IDs from a verified reference index for the same source snapshot and extractor semantics. Keep expected IDs in the file when an experimental index omits those edges.

The report lists expected edges found in the index, supplied as graph evidence, and cited by claims the reviewer marked correct. A citation to a graph path can include several edges. Use the human fact-recall scores to judge what the answer actually stated. Compare runs with the same model and context budget.
