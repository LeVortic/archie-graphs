# Architecture Decision Records

## ADR-001: Split extraction and orchestration behind an extractor interface

Status: Accepted

### Context

Roslyn Workspaces provide the first required C# semantic analysis. Future repositories may need different extractors or languages. NetworkX, retrieval, experiment execution, and local-model integration fit the Python ecosystem. One process would couple unrelated runtimes and make failures harder to isolate.

### Decision

Define a language-neutral extractor interface and versioned output contract. Use a small .NET Roslyn adapter first. Each future extractor adapter emits the same contract through a file or standard output. A Python CLI validates that contract and owns graph construction, retrieval, answering, and evaluation.

### Consequences

- Clear ownership and independent tests.
- Future extractors can connect without changing the Python application layer.
- Reproducible extractor artifacts can be inspected without running the model stack.
- JSON schema versioning becomes mandatory.
- Cross-process diagnostics and cancellation need explicit handling.

## ADR-005: Use versioned JSON Schema contracts for interchange

Status: Accepted

### Context

Different extractor adapters must connect without importing each other’s types. The graph, retrieval, and evaluation layers also need stable persisted records.

### Decision

Use JSON Schema Draft 2020-12. Keep shared types in `schemas/common.schema.json`. Reject unknown fields in persisted objects. Additive changes use a minor release; incompatible changes create a new major `vN` schema identifier.

### Consequences

- Adapters can be tested independently and replaced.
- Schema fixtures become part of the compatibility contract.
- Cross-record checks, such as edge endpoints and evidence IDs, still require application-level validation.

## ADR-002: Keep evidence attached to relationships

Status: Accepted

### Context

Architecture answers are only useful when claims can be checked against source. A graph edge without a file and line range can mislead the model and the evaluator.

### Decision

Every extracted relationship stores source path, line range, edge type, project identity, and extraction status. Query results preserve this metadata.

### Consequences

- Storage is larger.
- Citation validation is straightforward.
- Relationships without source evidence remain diagnostics or explicitly non-extracted records.

## ADR-003: Use ports for model, embedding, storage, and graph adapters

Status: Accepted

### Context

The study needs one local model now, but tests must not require model hardware. Future adapters must not change application logic.

### Decision

Application services depend on narrow interfaces. Concrete local runtimes are selected only in the composition root. Tests inject deterministic fakes.

### Consequences

- Slightly more wiring.
- Fast unit tests and replaceable infrastructure.
- Ports must define error, timeout, ordering, and metadata behavior precisely.

## ADR-004: Equalize source and graph context budgets

Status: Accepted

### Context

A graph mode with more context can appear better because it receives more tokens, not because graph evidence helps.

### Decision

The experiment runner uses the same model, generation settings, question set, and context budget for both modes. It records actual context size and truncation.

### Consequences

- Some graph paths may be truncated.
- Results are more defensible.
- Context assembly needs deterministic prioritization.


## ADR-006: Portable local source embeddings with optional CUDA

Status: Accepted

### Context

The development machine has an RTX 5080 Laptop GPU, while other study machines may have only a CPU. Embedding generation should use available hardware without tying published indexes to CUDA or a hosted service.

### Decision

Use Sentence Transformers with `sentence-transformers/all-MiniLM-L6-v2`, selecting CUDA automatically when available and allowing explicit CPU/CUDA selection. Record the resolved model commit, runtime versions, dimensions, normalization, and token budget. The device is run metadata rather than embedding identity. Token-aware source chunks retain deterministic content IDs and exact source spans. Cache vectors in SQLite by model identity and chunk content; publish validated JSON vectors atomically with the index. Use exact local cosine search for the current study size.

### Consequences

- GPU generation and CPU querying use the same artifact format and model identity.
- ADR-010 supersedes first-use downloads. Provision weights and optional dependencies before running commands.
- Runtime/model changes invalidate the cache; device-only changes retain reuse with minor numerical differences possible.
- Source snapshots allow retrieval without the original checkout.
- Linear in-memory search is intentionally limited to local study indexes; a larger corpus may need a dedicated vector index.
- This general-purpose model is an initial retrieval baseline; benchmark quality still needs evaluation before research claims.


## ADR-007: Pinned Qwen3-4B for source-only local answering

Status: Accepted

### Context

The user selected Qwen3-4B and requested a real test against `ignore/MarkovJunior`. CUDA inference should use the existing RTX 5080 while keeping a CPU execution path. Generated architectural claims must not be accepted solely because they mention a source citation.

### Decision

Use `Qwen/Qwen3-4B-Instruct-2507` at commit `cdbee75f17c01a7cc42f958dc650907174af0554` through installed Transformers/PyTorch. Run generation in a subprocess with a hard deadline and greedy decoding. Use bfloat16 on CUDA and float32 on CPU. Count prompt tokens using the model's chat template and select whole retrieved chunks within a fixed budget. Use LM Format Enforcer through its runtime-neutral API to constrain JSON generation and allowed citation IDs. Prompt instructions alone did not prevent malformed trailing tokens in the MarkovJunior test. Independently validate completed responses, require supplied evidence IDs, reject invalid/incomplete output, and allow abstention. Construct source evidence from validated index chunks, never from model-provided paths. Preserve raw model output and run metadata in answer records.

### Consequences

- No hosted inference or additional model server is needed.
- Each generation reloads weights; isolation and cleanup take precedence over repeated-call latency for this slice.
- Citation checks establish referential validity, not semantic support; generated claims remain `uncertain`.
- Strict JSON failures remain visible and are not silently repaired or retried.
- GPU and CPU use the same pinned weights but differ in memory demand and numerical behavior.
- Source-only answering does not complete graph-augmented answering or research evaluation.


## ADR-008: Bounded graph evidence shares the source context budget

Status: Accepted

### Context

The source-only Qwen adapter works. The graph mode must expose extracted multi-hop relationships without receiving an extra context allowance or inventing runtime behavior. A high-degree early seed can otherwise consume every candidate path slot.

### Decision

Reuse the source-answering pipeline and preserve its public API. Anchor graph seeds to retrieved source spans, prioritize explicitly named symbols, search bounded directed paths between named anchors, and share remaining slots across bounded outgoing neighborhoods. Admit only connected extracted relationships backed by indexed source chunks. Supply clipped source excerpts and preserve full node/edge identity and provenance in answer records. Reserve up to half of the remaining context budget for graph evidence and fill the rest with retrieved source. Keep model identity, generation settings, and total context ceilings identical across modes; record actual token usage and all search/context truncation.

### Consequences

- Source behavior and the existing index format remain compatible.
- Graph evidence can expose paths absent from the top-k source excerpts without adding inferred edges.
- Path selection is bounded and heuristic; absent results are not proof of absent dependencies.
- The initial graph loader required the original checkout. ADR-010 adds portable source snapshots for span validation.
- Citation validity is checked mechanically; semantic support remains uncertain.
- A paired smoke test validates execution, not comparative quality. Reviewed benchmarks and experiment controls are still required.


## ADR-009: Reviewed benchmarks and resumable paired experiments

Status: Accepted for runner behavior; research labels and scoring protocol remain draft

### Context

Both answer modes work. The project owner selected factual correctness on multi-hop C# architecture questions as the primary research focus. Running comparisons before label review or treating citation validity as correctness would produce misleading results. Interrupted or failed generation attempts must remain visible.

### Decision

Draft separate versioned fixture and MarkovJunior development benchmarks with expected facts, source regions, categories, depth, source hashes, and explicit human-review metadata. Keep them unapproved until reviewed. Use the existing `ask` workflow for both evaluation modes. Shuffle questions with a recorded seed and counterbalance first-mode order. Freeze model/runtime/device, embedding identity, context/output/deadline settings, hardware, code/schema hash, benchmark snapshot, source/index identity, subset, and execution schedule. Checkpoint raw attempts atomically under a single-writer lock. Preserve interrupted and failed attempts without automatic retry; reject incompatible resumes. Report structural citation checks and operational observations separately from pending human fact grading. Never overwrite a human review template.

### Consequences

- No extra inference service or automatic model-based judge is introduced.
- The existing file-lock dependency is declared explicitly for evaluation and lightweight fake-runtime tests.
- Benchmark changes or review approval require a fresh run directory, preserving draft history.
- A content hash pins the vendored MarkovJunior source because its upstream Git revision is unverified.
- The proposed primary metric is human-annotated atomic-fact F1 on multi-hop questions, with precision and recall; this protocol still needs approval.
- Development/calibration questions cannot be presented as held-out research evidence.
- Citation validity alone does not establish factual correctness, support, or relevance.

## ADR-010: Portable indexes, offline execution, and partial extraction

Status: accepted

Published V1 indexes must support inspection, source and graph answering, and
evaluation after the original checkout moves or changes. The extractor result is
the canonical graph input. Publish source snapshots for span validation alongside
it. Earlier indexes remain readable with their original checkout and can be
re-indexed to obtain a portable artifact.

Commands must work with networking disabled once dependencies, C# project
references, and model files have been provisioned. Model adapters load only
locally cached files. Provisioning is a separate setup step.

Inspect and ask warn on partial extraction and point to the index diagnostics.
A missing relationship in a partial index is inconclusive. Evaluation also warns
and rejects partial extraction by default. An explicit development override
allows the run and records its extraction status. Factual analysis preserves the
warning and status when reading such a run.

Graph and storage ports and extractor probe and cancel remain proposed.

## ADR-011: Answer direct subclass questions from indexed inheritance

Status: Accepted

### Context

The outgoing graph search and prompt limits in ADR-008 can omit subclasses.
Direct inheritance is stored as an incoming edge on the base type.

### Decision

When an explicit direct-subclass question resolves to one indexed base type,
list every extracted incoming inheritance relationship with its source-backed
citation. Build the list directly from the index without model generation or
prompt limits. Record the selection as `direct_inheritance` in the answer.

### Consequences

- Completeness is limited to the indexed relationships. Partial extraction
  remains visible, and missing source evidence fails the query.
- ADR-004 and ADR-008 govern model-generated answers. A comparison involving
  direct inheritance measures the deterministic lookup as part of graph mode,
  so it cannot isolate the effect of supplying graph context to the model.
