# Leibniz Planning Wiki

This wiki is informal development planning for an unstable research codebase.
Items may be revised, reordered, split, or dropped as contracts become clearer.
Authoritative behavior lives in the repository, tests, and accepted PRs.

## Planning Conventions

- Keep planning provisional and scoped to design direction.
- Prefer PR-linked status over issue-style commitments while contracts are still moving.
- Treat checked-in code, tests, and accepted pull requests as authoritative.
- Use this page to preserve sprint intent that should not live in the main repository history.

## Sprint Management Strategy

Sprint plans should describe direction, sequencing, and exit criteria. They are
not protocol authority. If a plan disagrees with the repository, the source,
tests, accepted pull requests, and reviewed contracts win.

Use sprints to keep work small enough to review:

- Every implementation PR should establish or tighten a specific contract.
- Every non-documentation PR should add or update tests for the contract it changes.
- Public PR bodies should explain purpose, boundary, public surface, dependencies, tests, rationale, and design review.
- PR body contribution terms must preserve the template text, but line wrapping
  alone must not affect validation.
- Before adding public surface, ask whether it can be private, generalized, deferred, or deleted.
- Until a first stable release exists, do not add compatibility layers for removed or redesigned interfaces.
- Do not create placeholder public artifacts merely to exercise layout or make tests concrete.

Keep sprint state current but compact:

- When sequencing or policy changes, update this page before continuing.
- When a sprint closes, remove detailed sprint logs, old gap analyses, and closed-sprint plans.
- Preserve current state, active or proposed next work, durable decisions, and short PR-linked history.
- Retire details that are now captured better by code, tests, or merged PR discussion.

Keep protocol design separate from implementation convenience:

- Prefer typed, versioned, composable protocol records with explicit inputs, outputs, invariants, and composition behavior.
- Leibniz is a protocol, not a platform; reference implementations demonstrate compliance but do not define the protocol by themselves.
- Raw evidence should remain separate from derived interpretation. Leaderboards, frontiers, rankings, and dashboards are derived views.
- Core protocol layers should be field-agnostic. Benchmark-specific concepts belong in benchmark-owned declarations or implementation.
- Generated artifact formats should pass through explicit format funnels rather than ad hoc string handling.

Keep operational state out of the source contract:

- Local runs, checkpoints, generated working state, queues, caches, and local registries should remain ignored local output.
- Public documentation should explain durable protocol or workflow facts, not every operational detail.
- Planning should avoid hardcoding contributor-specific names, private coordination details, or temporary local paths.

## Active Work

The active sprint is the Python benchmark implementation migration. The
direction is to stop treating hand-authored benchmark JSON as runtime authority:
benchmark roots should expose a small `benchmark.py` implementation, while JSON
documents remain exported protocol artifacts, evidence payloads, or
cross-checks during the unstable pre-release period.

Recent progress: PRs #258-#261 established the benchmark implementation
boundary, moved Digits declaration construction into `benchmark.py`, and routed
observation generation, local result materialization, and CLI benchmark
selection through implementation-owned benchmark manifests.

Constraints to preserve:

- No active LOC-reduction or code-quality-ratchet sprint exists. PR #227
  removed those artifacts; do not use line-count targets, hand-authored
  inventories, or generated traceability reports as review gates.
- Digits observation semantics, affine variation, discriminability analysis,
  variable-shape scale support, and single-label finite-outcome scoring are
  benchmark-owned contracts. Do not reintroduce trainer-specific resolution
  rules, fixed-shape compatibility shortcuts, or digits-only source logic in
  core protocol layers.
- Accepted benchmark evidence lives in evaluation and competition bundles.
  Leaderboards, frontiers, and console plots are derived views. Training
  records and checkpoints are local workflow inputs, and tentative training
  estimates must not be confused with accepted benchmark evidence.
- Relative score is derived from accepted pairwise competition evidence using
  deterministic Bradley-Terry fitting. Inference compute is measured evidence,
  not reconstructed from legacy batches.
- The local benchmark command surface is `leibniz benchmark train`,
  `leibniz benchmark evaluate`, and `leibniz benchmark publish`. Do not
  reintroduce the old proposal/publication/federation path or the flat result
  view path.

Immediate next steps:

- Update console benchmark tasks in `src/leibniz/console/data.py` to discover
  packaged benchmark roots with `discover_benchmark_roots(...)` and load
  previews through benchmark implementations, while leaving artifact-index
  entries for exported JSON files intact.
- Move benchmark-owned runtime decisions out of generic runner and result code
  when the decision can be expressed as a method or record produced by
  `BenchmarkImplementation`. Generic layers should orchestrate and validate;
  benchmark packages should own domain policy.
- Tighten the sample payload boundary so core benchmark APIs do not assume
  image-like observations. Define the generic payload, outcome, complexity,
  curriculum, and evidence contracts that Digits and non-image benchmarks can
  both satisfy.

Deferred but still relevant:

- Improve or remove the training-process benchmark-score estimate. The current
  validation-loss proxy can overstate later accepted Absolute Score; it should
  be calibrated against the benchmark scoring recipe or kept out of score-frame
  presentation until measured under the evaluation contract.
- Replace embedded accepted evaluation bundles inside Relative competition
  bundles with digest/path references once the reference contract is clear, so
  each competition does not duplicate large Absolute evidence.
- Keep profiling no-op evaluation on clean result checkouts. Remaining fixed
  cost should come from accepted evidence discovery, summary parsing,
  Bradley-Terry fitting, and view transport rather than legacy recomputation.
- Consider making result view materialization more incremental after durable
  evidence formats stabilize, but do not add caches or compatibility layers
  that allow unmeasured accepted evidence onto plots.

## Benchmark Implementation Migration Plan

The migration target is an implementation-owned benchmark architecture.
Real-world validation sources such as MNIST require benchmark-owned Python code
for download, integrity checking, parsing, label mapping, tensor adaptation, and
potentially multi-source validation scoring. `src/leibniz/` should therefore
define the class/protocol interfaces that each benchmark implementation must
satisfy, while each benchmark package provides a `benchmark.py` implementation
as its authoritative definition.

End state:

- `src/leibniz/` owns typed benchmark implementation interfaces, validation
  source/result record types, durable evidence validation, and generic
  evaluator/materializer machinery.
- Each benchmark root is an executable benchmark package. Its `benchmark.py`
  file is the source of truth for the benchmark manifest, outcome space,
  observation generation, evaluation curriculum, external validation sources,
  data loading, parsing, adaptation, and benchmark-owned scoring hooks.
- JSON documents for benchmark manifests, materialization declarations,
  observation formation, and validation source declarations become generated or
  exported protocol artifacts, not hand-authored authority. They may remain as
  durable evidence payloads or compatibility outputs during the migration, but
  source behavior should be derived from the Python benchmark implementation.
- Durable result evidence remains plain protocol records. Python code produces
  and validates evidence; accepted evidence must not depend on importing a
  private local benchmark implementation to be inspected later.

Migration sequence:

1. Continue replacing file-system benchmark discovery that treats `manifest`
   documents as runtime authority. Console data and protocol authority scans
   should ask benchmark implementations for manifest/reference records where
   they consume benchmark behavior, while exported artifact indexes may still
   inspect JSON files as artifacts.
2. Tighten the sample-generation protocol boundary. Because benchmarks now own
   sample generation, `src/leibniz/` should stop carrying field-specific
   machinery whose only purpose is constructing image-like observations. Core
   code should define the generic sample/result interfaces, typed tensor-like
   payload contracts, complexity metadata, outcome spaces, and evidence records
   that every benchmark must satisfy. Benchmark implementations should return
   generic protocol objects, such as typed tensors or other benchmark-declared
   sample payloads, rather than relying on core image-construction helpers.
3. Retire core image-construction machinery once Digits no longer needs it as a
   shared runtime dependency. The likely removal surface includes genericized
   or benchmark-owned replacements for observation formation, component-mark
   rasterization, field-specific geometry helpers, and any source-layer code
   that exists only to render synthetic images. Keep only the parts that are
   truly cross-benchmark protocol concepts, such as typed payload shape,
   complexity class declarations, reproducibility identifiers, sample ids,
   accepted events, scoring evidence, and resource measurements.
4. Generalize complexity/curriculum contracts for non-image benchmarks. Chess is
   the next benchmark to add, so the common interface should not assume spatial
   fields, materialized canvases, affine nuisance transforms, or finite rendered
   component vocabularies. Core should ask benchmarks for benchmark-independent
   concepts: outcome space, sample payload type, complexity coordinates or
   classes, curriculum frontier/gating behavior, validation sources, and score
   evidence. Digits' canvas/state-complexity curriculum and Chess' position or
   game-state complexity should both fit through the same clean protocol.
5. Define external validation source interfaces. A benchmark implementation
   should be able to declare validation sources such as MNIST and return
   core-defined validation datasets/samples after download or local fixture
   loading. Source records should include source id, benchmark id, outcome
   mapping, split/version, checksum or content digest, license/citation
   metadata when available, parser/adaptation identity, sample count, payload
   type, complexity annotations when applicable, and scoring mechanic.
6. Add validation result evidence independent of Absolute and Relative benchmark
   scores. The first implementation can evaluate a checkpoint on MNIST and
   record accepted-mass and accuracy diagnostics, but the design should allow a
   validation suite score to be generated from a weighted or otherwise declared
   aggregate over multiple validation sources.
7. Add validation view materialization and console presentation after the
   durable evidence contract is clear. Validation should be a separate score
   frame from Absolute and Relative unless a later PR explicitly defines a
   combined frontier frame.
8. Once benchmark implementations are authoritative, remove hand-authored
   benchmark JSON manifest loading from core evaluation paths. Keep JSON export
   commands only where useful for protocol inspection, publication, or backwards
   comparison during the unstable pre-release period.

Reasonable next PRs:

- Console benchmark-task PR: in `src/leibniz/console/data.py`, build
  `benchmark_tasks` by discovering packaged benchmark roots with
  `discover_benchmark_roots(...)` and loading each root's implementation;
  keep artifact-index entries for exported JSON files, but do not require
  `manifest.json`, `latent_factors.json`, `materialization.json`, and
  `observation_formation.json` before generating console benchmark previews.
- Protocol authority artifact-scope PR: rename protocol-authority tests and
  helper comments around committed benchmark declarations so they state that
  `src/leibniz/protocol_authority.py` scans exported JSON protocol artifacts,
  not runtime benchmark roots; add a regression test that a `benchmark.py`-only
  benchmark root is not required for artifact scanning.
- Sample payload boundary PR: define the core typed sample payload protocol and
  migrate Digits generation to return that protocol object explicitly, with a
  short removal map for current image-construction modules that should become
  benchmark-owned or disappear.
- Complexity contract PR: define benchmark-independent complexity coordinates,
  classes, and curriculum/frontier gate hooks that can cover both Digits and a
  future Chess benchmark without assuming spatial tensors.
- Chess benchmark skeleton PR: add a minimal Chess benchmark implementation or
  fixture-backed prototype to pressure-test the sample payload and complexity
  interfaces before the MNIST validation work overfits the API to images.
- Validation contract PR: add `ValidationSource`, validation samples/datasets,
  validation result bundles, and a local fixture-backed source so the contract
  is testable without network access.
- MNIST PR: implement MNIST as a Digits validation source with download/cache,
  checksum verification, parsing, label mapping to `digit-*` outcomes, typed
  tensor adaptation, accepted-mass scoring, and accuracy diagnostics.
- Validation aggregation PR: define validation suites and weighted or otherwise
  declared multi-source aggregation after at least one real source and one
  fixture source exist.

Design constraints for this migration:

- The user-facing benchmark implementation protocol must be extremely clean,
  elegant, and intuitive. `benchmark.py` is the part of the codebase benchmark
  authors and reviewers are most likely to read, so the public API should be
  small, explicit, unsurprising, and straightforward to implement. Avoid clever
  registration magic, sprawling inheritance hierarchies, implicit global state,
  or boilerplate-heavy patterns that obscure what a benchmark does.
- Benchmark implementations own sample generation and domain adaptation. Core
  code should not know how to draw Digits images, parse MNIST pixels, or build
  Chess positions except through generic typed sample/evidence interfaces.
- Core benchmark APIs should focus on shared protocol information: outcome
  spaces, sample payload typing, complexity coordinates/classes, curriculum or
  evaluation gates, reproducibility metadata, resource measurements, and
  durable evidence records.
- Avoid image-first abstractions in new core contracts. Spatial tensors are one
  possible sample payload, not the benchmark abstraction.
- Do not make MNIST a special core case. MNIST should be the first external
  validation source implemented by the Digits benchmark package.
- Do not make Chess a special core case either. Use Chess to keep the benchmark
  protocol honest about non-image samples, richer structure, and different
  complexity axes.
- Do not let arbitrary benchmark Python silently define durable evidence shape.
  Benchmark implementations may load and adapt data, but they must return
  core-defined validation/evaluation objects and records.
- Downloaded or parsed real-world data must be reproducible: declare source,
  version/split, digest/checksum, and parser/adaptation identity.
- Validation scores should not affect Absolute or Relative frontier status
  unless a new score frame is explicitly defined.
- Avoid compatibility layers for old JSON-authoritative benchmark behavior once
  a benchmark has migrated. During transition, cross-check generated JSON
  against Python implementations instead of treating both as independent
  sources of truth.

## Completed Sprint: Source Layer Consolidation

Closed in PRs #239-#244: source-layer cleanup consolidated duplicate helpers,
centralized runtime dependencies, and retired unused proposal-era code without
changing protocol semantics.
