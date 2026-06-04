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
documents should appear only as evidence payloads, calculation outputs, derived
views, or cross-checks during the unstable pre-release period.

Recent progress: PRs #258-#262 established the benchmark implementation
boundary, moved Digits declaration construction into `benchmark.py`, and routed
observation generation, local result materialization, CLI benchmark selection,
and console benchmark previews through implementation-owned benchmark manifests.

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

- Make the Digits data generator a first-class benchmark-definition surface:
  define a single shape-aware sample-set object returned by reusable data
  generators and consumed directly by training, evaluation, and console preview
  paths; make Digits produce device-native scalar, vector, or tensor-shaped
  outputs through that surface; and remove Digits image-formation assumptions
  from core sample generation paths.
- Generalize benchmark complexity/curriculum calculation with a small non-image
  benchmark pressure test so the next interface does not encode Digits canvas
  assumptions.
- Add validation-source calculation and validation-result evidence after the
  runtime benchmark boundary can express generated samples and complexity
  without benchmark-specific core code.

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

The migration target is an implementation-owned benchmark architecture made of
first-class scientific surfaces. Real-world validation sources such as MNIST
require benchmark-owned Python code for download, integrity checking, parsing,
label mapping, tensor adaptation, and potentially multi-source validation
scoring. Synthetic sources such as Digits require a reusable data generator that
can stand alone for scientific use, not only as a benchmark harness dependency.
That generator is a provisional scientific model of the underlying data domain:
as we learn more about digit structure, stroke formation, nuisance variation, or
real-world mismatch, the generator should be refinable without treating those
refinements as benchmark-harness plumbing.
`src/leibniz/` should therefore define the class/protocol interfaces that each
benchmark surface must satisfy, while each benchmark package provides a
`benchmark.py` implementation as its authoritative composition point.

End state:

- `src/leibniz/` owns typed benchmark implementation interfaces, validation
  source/result record types, durable evidence validation, and generic
  evaluator/materializer machinery.
- Each benchmark root is an executable benchmark package. Its `benchmark.py`
  file is the source of truth for the benchmark manifest and for composing
  stand-alone surfaces: data generators, outcome spaces, evaluation curricula,
  external validation sources, data loading, parsing, adaptation, and
  benchmark-owned scoring hooks.
- JSON documents for benchmark manifests, materialization declarations,
  observation formation, and validation source declarations are artifacts only
  when they are outputs of calculations or derivations from those calculations.
  They are not hand-authored authority and should not get a parallel export API
  before the calculating code needs one.
- Durable result evidence remains plain protocol records. Python code produces
  and validates evidence; accepted evidence must not depend on importing a
  private local benchmark implementation to be inspected later.

Migration sequence:

1. Tighten the data-generator protocol boundary. Because benchmark definitions
   are composed from stand-alone surfaces, `src/leibniz/` should stop carrying
   field-specific machinery whose only purpose is constructing image-like
   observations. Core code should define one returned sample-set object that
   carries payload type, requested output shape or structure, outcomes,
   complexity metadata, reproducibility identity, and evidence-ready metadata.
   The Digits data generator should expose a hot-path sample generation
   operation that can be used directly or by benchmark runners, returning that
   object with scalar, vectorized, or tensor-shaped device-native payloads,
   labels, and compact metadata without forcing per-sample Python objects
   through training.
2. Retire core image-construction machinery once Digits no longer needs it as a
   shared runtime dependency. The likely removal surface includes genericized
   or benchmark-owned replacements for observation formation, component-mark
   rasterization, field-specific geometry helpers, and any source-layer code
   that exists only to render synthetic images. Keep only the parts that are
   truly cross-benchmark protocol concepts, such as typed payload shape,
   complexity class declarations, reproducibility identifiers, sample ids,
   accepted events, scoring evidence, and resource measurements.
3. Generalize complexity/curriculum contracts for non-image benchmarks. Chess is
   the next benchmark to add, so the common interface should not assume spatial
   fields, materialized canvases, affine nuisance transforms, or finite rendered
   component vocabularies. Core should ask benchmarks for benchmark-independent
   concepts: outcome space, sample payload type, complexity coordinates or
   classes, curriculum frontier/gating behavior, validation sources, and score
   evidence. Digits' canvas/state-complexity curriculum and Chess' position or
   game-state complexity should both fit through the same clean protocol.
4. Define external validation source interfaces. A benchmark implementation
   should be able to declare validation sources such as MNIST and return
   core-defined validation datasets/samples after download or local fixture
   loading. Source records should include source id, benchmark id, outcome
   mapping, split/version, checksum or content digest, license/citation
   metadata when available, parser/adaptation identity, sample count, payload
   type, complexity annotations when applicable, and scoring mechanic.
5. Add validation result evidence independent of Absolute and Relative benchmark
   scores. The first implementation can evaluate a checkpoint on MNIST and
   record accepted-mass and accuracy diagnostics, but the design should allow a
   validation suite score to be generated from a weighted or otherwise declared
   aggregate over multiple validation sources.
6. Add validation view materialization and console presentation after the
   durable evidence contract is clear. Validation should be a separate score
   frame from Absolute and Relative unless a later PR explicitly defines a
   combined frontier frame.
7. Once benchmark implementations are authoritative, remove hand-authored
   benchmark JSON manifest loading from core evaluation paths. Keep JSON export
   commands only where useful for protocol inspection, publication, or backwards
   comparison during the unstable pre-release period.

Reasonable next PRs:

- First-class Digits generator PR: define the core shape-aware sample-set object
  returned by reusable data generators; migrate Digits generation to a
  first-class surface that returns that object with device-native scalar,
  vector, or tensor-shaped outputs from one sample-generation operation; include
  generator identity/version, reproducibility inputs, payload facts, outcomes,
  complexity, and compact metadata on that returned object; have training,
  evaluation, and console previews consume the same returned object; and add
  tests proving core sample generation no longer reaches into Digits-specific
  formation details.
- Complexity and non-image benchmark PR: define benchmark-independent
  complexity coordinates and curriculum/frontier hooks, then add a minimal
  fixture-backed Chess implementation to prove the API does not assume spatial
  tensors or rendered components.
- Validation evidence PR: add `ValidationSource`, validation datasets/samples,
  validation result bundles, and console/result materialization for validation
  as a score frame separate from Absolute and Relative.
- MNIST validation PR: implement MNIST as a Digits validation source with
  download/cache, checksum verification, parsing, label mapping to `digit-*`
  outcomes, typed tensor adaptation, accepted-mass scoring, and accuracy
  diagnostics.

Design constraints for this migration:

- The user-facing benchmark implementation protocol must be extremely clean,
  elegant, and intuitive. `benchmark.py` is the part of the codebase benchmark
  authors and reviewers are most likely to read, so the public API should be
  small, explicit, unsurprising, and straightforward to implement. Avoid clever
  registration magic, sprawling inheritance hierarchies, implicit global state,
  or boilerplate-heavy patterns that obscure what a benchmark does.
- Minimize the number of benchmark-surface APIs. Each added method, record, or
  protocol must justify its cognitive cost; prefer one coherent object or
  operation with derived views over parallel APIs that users must keep in sync.
- Keep one source of truth per fact. Payload shape, dtype, outcome, complexity,
  seed, generator version, and source identity should not be copied across
  parallel records; if a fact appears in more than one view, one view must be
  derived.
- Every major surface in a benchmark definition should be meaningful on its
  own. A data generator, validation source, curriculum, or scoring surface
  should be something a user can inspect and use directly for scientific work,
  not only through the benchmark train/evaluate harness.
- Data generators are provisional scientific models of their domains. Their
  interfaces should support the science loop of inspecting generated structure,
  comparing it with observed reality, refining the generator, and then using
  the refined generator in benchmark or non-benchmark workflows.
- Benchmark surfaces own sample generation and domain adaptation. Core code
  should not know how to draw Digits images, parse MNIST pixels, or build Chess
  positions except through generic typed sample/evidence interfaces.
- Benchmark APIs should make fast hot paths the default result of using the
  ordinary interface. The same sample-generation operation should accept a
  requested output shape and return implementation-produced device-native
  outputs without materializing a Python object per sample.
- Avoid redundant data-description APIs. If a generator returns a sample-set
  object, that object should be the source for payload shape, dtype, outcome,
  complexity, and metadata facts; any schema or description view should be
  derived from it or from generator capabilities, not maintained as a parallel
  record with duplicate fields.
- Request shape is a parameter, not a different API. One sample-generation
  operation should cover scalar, vector, and tensor-shaped output requests.
- Prefer composable objects over manager or factory layers. If `benchmark.py`
  can expose a generator, validation source, curriculum, or scorer plainly,
  avoid registries, implicit globals, and framework-like indirection.
- Artifacts are consequences, not authority. JSON and views should be outputs of
  calculations, accepted evidence, or derived summaries, never a second
  implementation.
- Version the scientific model, not just the benchmark. Generator refinements
  to stroke logic, nuisance distributions, source adaptation, or domain
  assumptions should be identifiable so runs can be compared and reproduced.
- Make reproducibility cheap to do correctly. Seeds, generator version,
  requested shape, determinism-relevant device facts, and complexity settings
  should naturally travel with generated sample sets.
- Keep metadata compact and structured. Metadata can exceed what training
  consumes, but it must not force per-sample Python object churn on high-volume
  generation paths.
- Names should match the scientific concept. Prefer names such as
  `generate_sample`, `sample_set`, `generator`, `validation_source`, and
  `curriculum` over names that expose implementation mechanics.
- Every public API should have a direct user story. If a benchmark author or
  researcher cannot use an API for a clear purpose in one sentence, the API is
  probably premature.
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
