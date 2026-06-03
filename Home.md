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

Current follow-up: keep result publication and console materialization aligned
with the evidence contract. Console views are derived state over local or
imported results, and should not be the only place where score-reconstruction
data exists. Future benchmark changes should preserve manifest-owned
affine/resolution semantics and make every public result artifact independently
auditable.

## Active Sprint: Source Layer Consolidation

An audit of `src/leibniz/` identified four categories of accretion worth
addressing as a dedicated cleanup sprint. None of these changes protocol
semantics; all improve internal consistency and remove silent duplication that
makes future contract changes harder to reason about.

**PR A — ✓ #239 — Remove `contract_artifacts` package.** Removed the
`contract_artifacts/` package and its bundled JSON contract document. Replaced
the `record_specs_from_package_contract` call in `submission_registries` with
inline `RecordSpec` definitions. Removed `record_specs_from_package_contract`
from `records.py` and `record_contract_set_from_package` from
`record_contracts.py` entirely, as `submission_registries` was their only caller.

**PR B — Consolidate per-module field-extraction helpers into `RecordExtractor`.**
Every module that reads a document defines private copies of `_as_string`,
`_as_int`, `_as_float`, `_as_mapping`, and `_as_identifier`. By count:
`_as_mapping` and `_as_identifier` each appear in approximately 27 modules;
`_as_int` in 15; `_as_string` in 14. `records.py` already exports `RecordExtractor`
with equivalent typed accessors. The PR should extend `RecordExtractor` to cover
the full variant set used in practice (including `non_empty_string`,
`positive_integer`, `finite_float`, and optional forms), then remove the private
copies across all modules. The canonical idiom should be a module-scoped instance
binding the module's error type: `_extract = RecordExtractor(error_type=FooValidationError)`.
The incidental signature inconsistency — four modules use positional `field`
rather than `*, field` — resolves automatically when callers switch to the method
interface. The PR should not change validation semantics: modules that currently
reject empty strings must continue to do so via the appropriate method variant.

**PR C — ✓ #240 — Consolidate reference sort and duplicate helpers into
`artifacts.py`.** `reference_sort_key`, `first_duplicate_reference`, and
`first_duplicate` were each defined identically across up to eight modules.
The canonical definitions now live in `artifacts.py` and are exported from its
public surface. `model_inspection` and `authority_indexes` had divergent return
types; both were unified to the canonical `str | None` ContentDigest form with
no test relying on the previous return values.

**PR D — Consolidate all PyTorch dependence into `tensor_runtime.py`.**
Four files currently touch `torch` directly: `tensor_runtime.py` (the intended
adapter), `model_operators.py` (builds `nn.Sequential` and `nn.Module` layers),
`benchmark_runner.py` (training loop, optimizer, seed), and `formation_timing.py`
(`torch.cuda.synchronize`). All direct `torch` usage outside `tensor_runtime.py`
should be moved into it or surfaced through it. For `model_operators.py` this
means extracting the `torch_model()` / `torch_operation_modules()` torch-building
logic into `tensor_runtime.py` while leaving semantic interpretation in
`model_operators.py`. For `benchmark_runner.py` and `formation_timing.py` the
few direct `torch.*` calls become calls into `tensor_runtime`. The `_torch()`
duplication resolves as a consequence: it lives only in `tensor_runtime.py`.
`_fixed_support_axes` and `_optional_positive_int_parameter` in `model_operators.py`
vs `operator_interpretation.py` should also be resolved in this PR: the
`int | None` form in `operator_interpretation.py` is more correct (axes are
optional constraints), so it becomes canonical and `model_operators.py` imports
from `operator_interpretation.py`.

**PR E — Deduplicate observation-formation geometry helpers between
`observation_formation.py` and `tensor_runtime.py`.** Five items are defined in
both: the `_VariationCoordinate` dataclass, `_sequence_center`,
`_linear_affine_matrix`, `_affine_translation`, and `_sequence_relative_translation`.
The class fields even diverge between the two files (`_SpatialAffineCoordinate`
vs `_AffineMatrix2D`), indicating `tensor_runtime` was written independently
rather than importing from the formation module. The canonical definitions belong
in `observation_formation.py`; `tensor_runtime.py` should import them. The PR
must reconcile the field-type divergence and explain which representation is
correct.

**PR F — Explicitly state the fate of the experiment-selection cluster.** The
`selection.py`, `proposals.py`, `surrogates.py`, and `relationships.py` modules
form a coherent active-learning / experiment-proposal system built across
PRs #45–#134. `proposals.py` and `surrogates.py` are referenced as optional
fields on submission publication bundles. `selection.py` is not imported by any
`src/` module and has no CLI surface; it is reachable only through tests. The
local architecture-proposal loop was removed in PR #238. The PR should make a
deliberate decision: either add CLI surface so the selection workflow is reachable
and document it as a supported path, or retire `selection.py` (and any modules
that become unused as a result) with an explicit explanation in the PR body. A
module that is tested but unreachable from any public entry point is not a
protocol artifact.

Sequencing: A and C done. Next: D (mechanical, independent), then B (largest,
touches the most files), then E (requires reconciling the field-type question),
then F (requires a product decision). B should not land before A because A may
change how `submission_registries` uses
record extraction.
