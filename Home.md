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

There is no active LOC-reduction or code-quality-ratchet sprint. PR #227
removed the code-quality ratchet artifacts from the repository after the
target-first contract-collapse sprint and source-line ratchet experiment ended.
Do not use line-count targets, hand-authored inventories, or generated
traceability reports as review gates.

PRs #228 and #229 established the current Digits observation semantics.
Resolution analysis and affine variation are benchmark-manifest owned: Digits
declares the discriminability floor, sampled canvas behavior, and upright
affine envelope in benchmark artifacts, while the core formation and sampling
machinery stays field-agnostic. Do not reintroduce trainer-specific resolution
rules, fixed-shape compatibility shortcuts, or digits-only source logic in core
protocol layers.

PR #232 returned Digits to single-label finite-outcome scoring. A Digits
submission now predicts a probability distribution over the digit identity for
each generated observation. Published evidence must contain enough sampled
measurements, accepted events, probability measures, protocol metadata, model
inspection, and sampled-competence aggregates for an external reader to
reconstruct the score without relying on the local console.

PR #233 requires benchmark-run architectures to declare a non-fixed
variable-shape scale contract before accepting generated observations. Fixed
`input_shape` manifests and adaptive-pooling-first architectures are no longer
accepted by implication; the manifest must explicitly state which tensor axes
scale and the positive integer domain they support. The existing
`positive-variable-shape-envelope` schema literal remains the record format,
but benchmark policy should be described as variable-shape scale support.

PR #234 aligned benchmark console model selection. The performance plot,
leaderboard table, and model inspector now share one benchmark-scoped selected
model key; changing cost-axis views must preserve that selection, and selecting
a measured model in the performance view drives the inspector. Do not
reintroduce a separate model selector rail inside the model inspector.

PR #235 grouped benchmark cost-axis views into Model, Inference, and Training
sections. Parameters and storage are separate model costs; inference compute is
a per-sample model cost; training compute is aggregate run compute accumulated
from the model operation trace during training. Do not reintroduce downstream
`steps * batch * inference` training-compute estimates or FLOPs-specific naming.

PR #236 expanded the public model-builder operator surface around canonical
general operators. `local-affine` is the general learned local-window operator,
with `convolution` only a narrow syntax alias for the matching specialization.
`fixed-support-affine` projects variable spatial inputs to fixed `O x N x M`
support so fixed-shape convnets can run on Digits' random canvas sizes without
field-specific preprocessing. `rank-collapse`/`flatten`,
`affine-readout`/`dense`, and `local-aggregation`/`adaptive-pooling` should
continue to follow the same rule: sugar aliases are mechanically derived from
the canonical semantic descriptor and must not drift into separate semantics.

PR #237 replaced memory-budget rungs with a competence-gated evaluation
curriculum over internal distinguishable-state complexity. Evaluation remains a
strict complexity-sorted sweep: Digits score integrates competence over the
state complexity exposed by canvas size and nuisance extent, with canvas height
and width growing independently on the benchmark materialization lattice. Keep
the evaluation curriculum as the benchmark-facing contract, not a training
recipe.

Local benchmark training remains a diagnostic/reference workflow, not the
benchmark contract. The default local runner now uses a separate structured
training curriculum that copies the competence gate mechanics while preserving
one global step counter, replaying earlier unlocked rungs, and checking only
the current frontier for gate decisions. Digits training warms nuisance extent
from canonical observations to full nuisance at the base canvas, then keeps
nuisance at `1.0` permanently while expanding canvas size. Do not reintroduce
memory-budget rungs, step-indexed curriculum growth, validation-loss target
options, or nuisance resets on canvas expansion.

PR #245 tightened protocol and console cleanup boundaries. Digest string parsing
now goes through `ContentDigest.from_string`, console data transport explicitly
parses the artifact index/details that Python emits, benchmark result views
reject unknown top-level fields generically, and artifact discovery no longer
swallows unexpected loader failures. Continue avoiding compatibility shims or
old-name sentinel tests for removed interfaces; prefer current generic
contracts such as unknown-field rejection.

PR #246 made the console dev-server result watcher resilient to local
`results/` replacement. Result roots still define the `--result-root` data
contract, while watcher paths include stable parent directories and re-add
recreated result roots so ignored local result checkouts can be deleted,
cloned, or rebuilt without restarting the console. Keep materialized
`results/views/` writes filtered to avoid refresh loops.

PR #247 clarified the benchmark model workbench provenance view. The final
flow item is now Provenance, and its count is derived from the same
architecture, manifest/package, benchmark, measurement, model-artifact, and
training-provenance references rendered in the detail panel. Do not describe
local reference-training runs as missing artifacts merely because they have no
exported model artifact files.

PR #250 added the benchmark Relative score view as a peer to Absolute score.
Relative evidence is generated by explicit pairwise benchmark competitions
between evaluated checkpoint artifacts; training estimates remain tentative
plot points only, while leaderboards and frontiers are composed from accepted
evaluation records. The console model inspector is again the single place for
candidate model/training detail, and accepted evaluation records replace
matching in-training estimates in the performance plot.

PR #252 made benchmark evaluation bundles the result contract and removed the
old publication/proposal/federation path. `benchmark evaluate` now consumes a
valid checkpoint artifact sidecar rather than a training summary, and accepted
Absolute results are self-contained benchmark evaluation bundles under
`results/evaluations/`. Relative evidence is a peer benchmark competition
bundle under `results/evaluations/<benchmark>/competitions/`, generated from two
accepted evaluation bundles and their checkpoint artifacts. Training records and
checkpoint artifacts remain local workflow inputs, but benchmark result views
must be reconstructed from accepted evaluation and competition bundles plus
tentative in-training estimates.

PR #253 consolidated the local benchmark workflow under
`leibniz benchmark`. `benchmark train` auto-discovers pending architecture
manifests from `results/training/<benchmark>/pending/`, runs the selected
packaged benchmarks by default, skips deterministic completed training runs,
and moves completed queue entries to the sibling `completed/` directory.
`benchmark evaluate` now owns both Absolute and Relative evidence generation:
it discovers completed training-run checkpoint sidecars when no explicit
checkpoint is supplied, ignores pending architecture manifests and in-progress
training records, writes accepted Absolute evaluation bundles, completes
missing pairwise Relative competition bundles, and refreshes benchmark-scoped
views under `results/views/<benchmark>/benchmark_results.json`.
`benchmark publish` now only commits and pushes existing result checkout
state, with `--no-push` as the local-only opt out. The old separate result
command surface and flat view path should not be reintroduced.

PR #254 replaced the first-pass Relative score projection with a deterministic
batch Bradley-Terry fit over stored pairwise competition evidence. Relative
ratings are now derived from accepted competition bundles, aggregate reversed
pairs deterministically, expose evidence counts, provisional status, and
approximate uncertainty, and drive confidence-gated frontier completion:
`benchmark evaluate` should keep scheduling competitions until every Relative
frontier point is confidently frontier relative to its nearest competitors.
Evaluation sample count is part of the recipe, not a user-facing option.

PR #254 also tightened benchmark result materialization and console axes.
Result records store repository-relative paths, model cost is presented as
Model Size in bytes, parameter-count fields are removed from materialized
benchmark views, inference compute is the measured maximum FLOPs over actual
evaluation batches, and the three horizontal selectors are Model Size,
Inference Compute, and Training Compute. Cost axes use base-10 log ticks with
a default maximum of `10^10` that expands to fit measurements. Vertical
selectors are Absolute Score and Relative Score; Relative Score defaults to
`[0, 2000]` and expands with headroom when observed ratings exceed that range.

PR #255 stabilized local benchmark queue processing and frontier presentation.
Discovered pending training manifests are claimed before run planning by moving
them to `completed/`, so durable training summaries do not point back into the
transient pending queue. Tentative training estimates remain diagnostics, while
accepted evaluation records replace matching tentative plot points once
available. The benchmark performance plot renders true frontier points above
overlapping non-frontier measurements, and the table below the plot lists only
the active frontier for the selected cost and score axes.

PR #256 reduced the fixed CPU cost of no-op Relative evaluation and benchmark
view materialization. Relative scheduling now builds a compact index of
accepted competition summaries instead of repeatedly reconstructing full nested
competition bundles, and result materialization consumes aggregate competition
summary fields for Bradley-Terry ratings. The durable competition bundle format
is unchanged; replacing embedded evaluation bundles with references remains a
larger protocol cleanup if storage and serialization costs continue to matter.

PR #257 made measured inference compute mandatory for accepted benchmark
evidence. Absolute evaluation bundles must record measured
`max_inference_compute`, Relative competition bundles must record measured
per-side inference compute, and local result materialization no longer
reconstructs inference compute from legacy evaluation batches. No-op
`benchmark evaluate` runs now skip benchmark view rematerialization when no new
Absolute or Relative evidence was produced and the selected benchmark views are
already present. Existing local result checkouts that predate this contract
should be regenerated rather than supported through fallback paths.

PR #258 started the Python benchmark implementation migration. `src/leibniz/`
now defines `BenchmarkImplementation`, a benchmark implementation loader, and a
transitional declaration-backed implementation. Benchmark roots may expose a
single `benchmark.py` entry point, and Digits now has one that delegates to the
existing declaration documents. `load_observation_generator` loads through the
implementation interface, so future work can move behavior behind
`benchmark.py` without changing benchmark runner call sites. Repository policy
allows only the exact `benchmark.py` entry point under benchmark roots; other
benchmark-root Python files remain rejected.

PR #259 moved Digits' benchmark declarations into Python-owned construction.
`src/leibniz/benchmarks/digits/benchmark.py` now constructs the Digits manifest,
latent-factor declaration, materialization declaration, observation-formation
declaration, and observation generator directly. The exported declaration
documents remain checked artifacts, but Digits no longer reads them as runtime
authority. This is the first concrete benchmark on the intended path where
`benchmark.py` is the readable source of truth.

PR #260 moved local benchmark result materialization onto the benchmark
implementation boundary for packaged benchmark identity. Result view
materialization now discovers packaged benchmark manifests by loading benchmark
roots through `load_benchmark_implementation(...)` and reading
`benchmark_manifest`, with `benchmark.py` as the primary benchmark-root signal
and `manifest.json` retained only as the transitional declaration-backed signal.
Do not reintroduce generic runtime or result-materialization paths that scan
packaged benchmark declaration JSON as authority when an implementation entry
point exists.

Potential next steps for the benchmark implementation migration:

- Move remaining benchmark-owned runtime decisions out of generic runner and
  result code when the decision can be expressed as a method or record produced
  by `BenchmarkImplementation`; keep generic layers responsible for orchestration
  and validation, not Digits-specific policy.
- Review direct reads of packaged benchmark JSON and distinguish exported
  artifact/index checks from runtime authority. Exported declaration documents
  should remain inspectable artifacts, but production behavior should prefer
  `benchmark.py` where the implementation boundary exists.
- Consider adding implementation-owned accessors for benchmark preview/showcase
  data only when a real runtime caller needs them. Do not add placeholder public
  methods simply to make all benchmark-root files reachable through Python.

Potential next steps for benchmark result semantics:

- Improve the training-process estimate of benchmark score. The current
  estimate is a validation-loss proxy and can materially overstate the later
  accepted Absolute Score; it should either be calibrated against the benchmark
  scoring recipe or kept out of score-frame presentation until measured under
  the evaluation contract.

Potential next steps for evaluation performance:

- Replace embedded accepted evaluation bundles inside Relative competition
  bundles with digest/path references once the reference contract is clear, so
  each competition does not duplicate large Absolute evidence.
- Keep profiling no-op evaluation on clean result checkouts; the remaining
  fixed cost should come from accepted evidence discovery, summary parsing,
  Bradley-Terry fitting, and view transport rather than legacy recomputation.
- Consider making result view materialization more incremental after the
  durable evidence format stabilizes, but do not add caches or compatibility
  layers that allow unmeasured accepted evidence onto plots.

## Proposed Migration: Python Benchmark Implementations

The next benchmark architecture direction is to stop treating JSON-backed
manifests as the benchmark source of truth. Real-world validation sources such
as MNIST require benchmark-owned Python code for download, integrity checking,
parsing, label mapping, tensor adaptation, and potentially multi-source
validation scoring. `src/leibniz/` should therefore define the class/protocol
interfaces that each benchmark implementation must satisfy, while each
benchmark package provides a `benchmark.py` implementation as its authoritative
definition.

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

1. Completed in PR #258: add core benchmark implementation protocols/classes in
   `src/leibniz/`, add a benchmark implementation loader for benchmark roots,
   allow `benchmark.py` as the benchmark implementation entry point, and route
   `load_observation_generator(benchmark_root)` through the loader.
2. Completed in PR #259: move Digits' generated-observation declarations into
   Python-owned construction. `src/leibniz/benchmarks/digits/benchmark.py`
   directly constructs the benchmark manifest, latent-factor declaration,
   materialization declaration, observation-formation declaration, and
   observation generator. Existing JSON documents are exported artifacts
   cross-checked against the Python implementation, not the source read by
   training/evaluation.
3. Replace file-system benchmark discovery that looks for `manifest` documents
   with implementation discovery. CLI benchmark selection, console artifact
   indexing, local result materialization, and protocol authority scans should
   ask benchmark implementations for their manifest/reference records rather
   than walking hand-authored manifest files as authority.
4. Tighten the sample-generation protocol boundary. Because benchmarks now own
   sample generation, `src/leibniz/` should stop carrying field-specific
   machinery whose only purpose is constructing image-like observations. Core
   code should define the generic sample/result interfaces, typed tensor-like
   payload contracts, complexity metadata, outcome spaces, and evidence records
   that every benchmark must satisfy. Benchmark implementations should return
   generic protocol objects, such as typed tensors or other benchmark-declared
   sample payloads, rather than relying on core image-construction helpers.
5. Retire core image-construction machinery once Digits no longer needs it as a
   shared runtime dependency. The likely removal surface includes genericized
   or benchmark-owned replacements for observation formation, component-mark
   rasterization, field-specific geometry helpers, and any source-layer code
   that exists only to render synthetic images. Keep only the parts that are
   truly cross-benchmark protocol concepts, such as typed payload shape,
   complexity class declarations, reproducibility identifiers, sample ids,
   accepted events, scoring evidence, and resource measurements.
6. Generalize complexity/curriculum contracts for non-image benchmarks. Chess is
   the next benchmark to add, so the common interface should not assume spatial
   fields, materialized canvases, affine nuisance transforms, or finite rendered
   component vocabularies. Core should ask benchmarks for benchmark-independent
   concepts: outcome space, sample payload type, complexity coordinates or
   classes, curriculum frontier/gating behavior, validation sources, and score
   evidence. Digits' canvas/state-complexity curriculum and Chess' position or
   game-state complexity should both fit through the same clean protocol.
7. Define external validation source interfaces. A benchmark implementation
   should be able to declare validation sources such as MNIST and return
   core-defined validation datasets/samples after download or local fixture
   loading. Source records should include source id, benchmark id, outcome
   mapping, split/version, checksum or content digest, license/citation
   metadata when available, parser/adaptation identity, sample count, payload
   type, complexity annotations when applicable, and scoring mechanic.
8. Add validation result evidence independent of Absolute and Relative benchmark
   scores. The first implementation can evaluate a checkpoint on MNIST and
   record accepted-mass and accuracy diagnostics, but the design should allow a
   validation suite score to be generated from a weighted or otherwise declared
   aggregate over multiple validation sources.
9. Add validation view materialization and console presentation after the
   durable evidence contract is clear. Validation should be a separate score
   frame from Absolute and Relative unless a later PR explicitly defines a
   combined frontier frame.
10. Once benchmark implementations are authoritative, remove hand-authored
   benchmark JSON manifest loading from core evaluation paths. Keep JSON export
   commands only where useful for protocol inspection, publication, or backwards
   comparison during the unstable pre-release period.

Reasonable next PRs:

- Discovery PR: replace manifest-file benchmark discovery in CLI, local result
  materialization, and console data with benchmark implementation discovery.
- Sample payload boundary PR: define the core typed sample payload protocol and
  migrate Digits generation to return that protocol object explicitly. This PR
  should identify which current image-construction modules can become
  benchmark-owned or be deleted.
- Core image-machinery removal PR: remove from `src/` the code that exists only
  to construct synthetic images once the Digits implementation owns that
  behavior. Do not preserve compatibility shims for the old formation path.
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

An audit of `src/leibniz/` identified four categories of accretion addressed
across six PRs. None changed protocol semantics; all improved internal
consistency and removed silent duplication that makes future contract changes
harder to reason about.

**PR A — ✓ #239 — Remove `contract_artifacts` package.** Removed the
`contract_artifacts/` package and its bundled JSON contract document. Replaced
the `record_specs_from_package_contract` call in `submission_registries` with
inline `RecordSpec` definitions. Removed `record_specs_from_package_contract`
from `records.py` and `record_contract_set_from_package` from
`record_contracts.py` entirely, as `submission_registries` was their only caller.

**PR B — ✓ #242 — Consolidate per-module field-extraction helpers into `RecordExtractor`.**
Removed ~150 private `_as_*` / `_optional_*` helpers from 28 modules (net −674
lines). `RecordExtractor` gained eight new methods: `non_empty_string`,
`optional_string`, `positive_integer`, `optional_integer`, `float`,
`finite_float`, `optional_float`, `optional_mapping`. Each module now holds a
single `_extract = RecordExtractor(error_type=FooValidationError)` instance. Four
helpers with genuinely different input semantics are intentionally kept in
`local_results.py` and `submissions.py`. A policy test enforces no new copies.

**PR C — ✓ #240 — Consolidate reference sort and duplicate helpers into
`artifacts.py`.** `reference_sort_key`, `first_duplicate_reference`, and
`first_duplicate` were each defined identically across up to eight modules.
The canonical definitions now live in `artifacts.py` and are exported from its
public surface. `model_inspection` and `authority_indexes` had divergent return
types; both were unified to the canonical `str | None` ContentDigest form with
no test relying on the previous return values.

**PR D — ✓ #241 — Consolidate all PyTorch dependence into `tensor_runtime.py`.**
All direct `torch` usage moved out of `model_operators.py`, `benchmark_runner.py`,
and `formation_timing.py` into `tensor_runtime.py`. Added twelve new public
functions to `tensor_runtime` covering architecture building, optimizer/scheduler
construction, tensor creation, seeding, and synchronization. Renamed
`torch_module` → `sequential_module` and `torch_operation_modules` →
`operation_modules` on `ExecutableModelOperator`. Policy test upgraded to a
`\btorch` substring scan so torch-prefixed identifiers outside `tensor_runtime.py`
also fail CI.

**PR E — ✓ #243 — Deduplicate observation-formation geometry helpers between
`observation_formation.py` and `tensor_runtime.py`.** Removed five duplicate
definitions from `tensor_runtime.py`; `observation_formation.py` is now the
sole canonical home. The `_SpatialAffineCoordinate` wrapper was removed in
favour of the flat `_VariationCoordinate(sequence_index, matrix)` design from
`tensor_runtime.py`, with `coordinate_system` validated at parse time. The six
shared items (`AffineMatrix2D`, `VariationCoordinate`, `affine_translation`,
`linear_affine_matrix`, `sequence_center`, `sequence_relative_translation`)
were made non-private and added to `__all__` so pyright strict-mode and the
surface policy test both pass.

**PR F — ✓ #244 — Retire `selection.py` and its tests.** `selection.py` had
no `src/` importer and no CLI surface after PR #238 removed the local
architecture-proposal loop. It was reachable only through tests. Retired with
explicit rationale. Later result-bundle cleanup removed the remaining
proposal/publication path entirely.

Sequencing: all six PRs (A–F) complete. Sprint closed.
