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

Recent progress: PRs #258-#263 establish implementation-owned benchmark
manifests and make Digits generation a first-class callable surface returning
one generated sample-set schema.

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

- Replace benchmark-runner-owned Digits curriculum parameters with a generated
  sample request for a benchmark-declared state-space measure interval. For
  Digits, the first measure should be the size of the latent state set, so the
  runner can ask for samples with state-space measure between `M` and `N`, with
  `M == N` allowed. The generator should choose the internal component,
  resolution, nuisance, and field-generation details needed to satisfy that
  request.
- Collapse any remaining public generator contract that exists only to serve
  Digits internals. Core should need a request shape, seed, optional field
  inclusion, and a target state-space measure interval; benchmark-specific
  details should stay inside the generator implementation unless they are
  durable evidence fields on the returned sample set.
- After the state-space-measure request contract works for Digits, add a small
  non-image pressure test so the interface does not encode canvas, affine
  variation, or rendered-component assumptions.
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

1. Make state-space measure intervals the runner/generator contract. The
   benchmark runner should request generated samples by benchmark-declared
   state-space measure, lower/upper bound, requested output shape, seed, and
   optional field inclusion. For Digits, a request such as
   `state_measure="latent_state_set_size", min_value=M, max_value=N` asks the
   generator for samples whose latent state-set size falls in that interval,
   with `M == N` meaning an exact rung. Continuous-state benchmarks should use
   the same interval shape with a domain-specific state-space measure such as
   phase-space volume, probability mass under a declared distribution,
   resolution, entropy, or another benchmark-owned measure.
2. Move Digits curriculum mechanics behind the Digits generator. Component
   count, canvas resolution, nuisance extent, variation sampling,
   discriminability checks, and tensor/field construction are implementation
   details unless they are needed as returned sample facts or durable evidence.
   The runner should stop passing Digits-specific resolution assignments or
   variation extents as curriculum controls.
3. Keep the core generator contract minimal. Core should define the generated
   sample-set schema, reproducibility inputs, output shape request, optional
   field inclusion, and benchmark-declared state-space measure interval. Any
   additional method or record must be justified by the runner contract or by
   durable evidence.
4. Pressure-test the contract with a non-image benchmark. Chess is the next
   benchmark candidate because it should fit the same state-space-measure
   request using a discrete measure such as valid move count, without canvas,
   affine nuisance transforms, or rendered components.
5. Retire core image-construction machinery once Digits no longer needs it as a
   shared runtime dependency. Keep only truly cross-benchmark protocol
   concepts, such as typed generated fields, state-space-measure requests,
   reproducibility identifiers, sample ids, accepted events, scoring evidence,
   and resource measurements.
6. Define external validation source interfaces. A benchmark implementation
   should be able to declare validation sources such as MNIST and return
   core-defined validation datasets/samples after download or local fixture
   loading. Source records should include source id, benchmark id, outcome
   mapping, split/version, checksum or content digest, license/citation
   metadata when available, parser/adaptation identity, sample count, generated
   field type, complexity annotations when applicable, and scoring mechanic.
7. Add validation result evidence independent of Absolute and Relative benchmark
   scores. The first implementation can evaluate a checkpoint on MNIST and
   record accepted-mass and accuracy diagnostics, but the design should allow a
   validation suite score to be generated from a weighted or otherwise declared
   aggregate over multiple validation sources.
8. Add validation view materialization and console presentation after the
   durable evidence contract is clear. Validation should be a separate score
   frame from Absolute and Relative unless a later PR explicitly defines a
   combined frontier frame.
9. Once benchmark implementations are authoritative, remove hand-authored
   benchmark JSON manifest loading from core evaluation paths. Keep JSON export
   commands only where useful for protocol inspection, publication, or backwards
   comparison during the unstable pre-release period.

Reasonable next PRs:

- State-space-measure request PR: add a small core request object or protocol
  fields for state-space measure id, lower bound, upper bound, requested shape,
  seed, and `include_fields`; make Digits use latent state-set size as its
  first measure; migrate benchmark runner curriculum generation to call the
  Digits generator with that request instead of passing resolution assignment,
  component count, or variation extent as runner-owned curriculum controls; and
  assert that returned samples report state-space measure values inside the
  requested interval.
- Generator-internal Digits curriculum PR: move remaining Digits resolution,
  nuisance, discriminability, and state-count selection logic behind
  `Generator.__call__`, deleting any runner-facing helper that only exists to
  compute Digits-specific curriculum rungs.
- Non-image pressure PR: add a minimal fixture-backed Chess generator using the
  same state-space-measure request contract, proving the runner does not assume
  spatial tensors, rendered components, or affine variation. Use a discrete
  Chess measure such as number of possible valid moves from the generated
  position.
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
- Keep one source of truth per fact. Requested shape, generated field type,
  outcome, state-space measure, seed, generator version, and source identity
  should not be copied across parallel records; if a fact appears in more than
  one view, one view must be derived.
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
- Benchmark runners request state-space extent, not generator mechanics. The
  runner should ask for a benchmark-declared state-space measure and interval,
  then let the generator decide how to realize that interval for its domain.
  Discrete latent state-set size is one measure, not the universal contract.
- Avoid redundant data-description APIs. If a generator returns a sample-set
  object, that object should be the source for requested shape, field
  availability/type, outcome, state-space measure/value, and reproducibility
  facts; any schema or description view should be derived from it or from
  generator capabilities, not maintained as a parallel record with duplicate
  fields.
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
  requested shape, determinism-relevant device facts, and state-space measure
  settings should naturally travel with generated sample sets.
- Keep generated sample facts compact and structured. Facts that matter to
  runners, evaluation, reproducibility, or evidence should be typed fields on
  the request, sample set, or sample records rather than generic metadata
  pockets.
- Names should match the scientific concept. Prefer names such as
  `generator`, `sample_set`, `validation_source`, and `curriculum` over names
  that expose implementation mechanics.
- Every public API should have a direct user story. If a benchmark author or
  researcher cannot use an API for a clear purpose in one sentence, the API is
  probably premature.
- Core benchmark APIs should focus on shared protocol information: outcome
  spaces, generated field typing, state-space-measure requests, curriculum or
  evaluation gates, reproducibility facts, resource measurements, and durable
  evidence records.
- Avoid image-first abstractions in new core contracts. Spatial tensors are one
  possible generated field, not the benchmark abstraction.
- Do not make MNIST a special core case. MNIST should be the first external
  validation source implemented by the Digits benchmark package.
- Do not make Chess a special core case either. Use Chess to keep the benchmark
  protocol honest about non-image samples, richer structure, and different
  state-space measures.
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
