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
- Preserve current state, one rolling sprint list, durable decisions, and short PR-linked history.
- Retire details that are now captured better by code, tests, or merged PR discussion.
- The `Rolling Sprint` section is the only place that may sequence current or
  next implementation work. Do not add parallel `active next`, `immediate
  sequence`, roadmap, or backlog sections for current work; update or reorder
  `Rolling Sprint` instead.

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

## Current State

The benchmark implementation migration has made each benchmark root expose a
clear `benchmark.py` implementation as runtime authority, while JSON documents
remain evidence, calculation outputs, derived views, or cross-checks.

Current state in `main`:

- Benchmarks own sample generation, complexity schedules, representative
  intervals, and reference curves. Core code asks through generic benchmark
  interfaces and should not know Digits or Chess mechanics.
- There is one sample-generation call surface. Training requests tensor-native
  metadata-free batches; evidence, materialization, and console previews ask
  for inspectable records from the same generator path.
- Complexity is log2 sample cardinality: the number of possible generated
  `(input, output)` samples at a rung. Output-head size, legal-action set size,
  move vocabulary size, and valid label count are benchmark-private task
  structure unless a benchmark deliberately includes them in sample
  cardinality.
- Accepted benchmark Score is a sampled-competence integral over complexity.
  Accepted evaluation probes benchmark-owned complexity intervals until the
  score-integral convergence gate is satisfied, runtime capacity is reached,
  or a finite curriculum is exhausted. Training estimates and capacity-limited
  evaluations are provisional.
- The visible Cost axis is a bit-op compute-cost integral over observed
  sampled-competence intervals. Per-rung input shapes are evidence; run-level
  maximum inference compute is diagnostic resource detail, not the plotted
  x-coordinate.
- Console plots are derived views over accepted, provisional, frontier, and
  benchmark-owned reference points. Reference curves are not accepted evidence
  and do not expand plot axes.
- `leibniz benchmark inspect` provides a compact local summary for
  score/cost/status questions without loading dense console payloads. Inspect
  should stay a thin projection over authoritative training and evaluation
  records: selected-checkpoint facts and training-vs-accepted Score/Cost
  comparisons are derived views, not redundant summary artifacts.
- Training protocol records do not persist physical batch-target hints or
  duplicate provisional-score fields. Batch sizing is execution detail; Score
  and Cost facts come from training estimates, selected checkpoints, accepted
  evaluations, and derived comparisons.
- Relative scoring, pairwise competition/rating, fixed sample-count knobs,
  hand-authored benchmark JSON authority, projection records, and view
  manifests are retired.

## Rolling Sprint

The active sprint is the Python benchmark implementation migration. This is
the only current rolling sprint list. Item 1 is the next active step. Reorder
this list as priorities change; do not create a second current-work tracker
elsewhere on the page.

1. Improve the actual Chess representatives under the corrected
   sample-cardinality and single-Score contracts. Use the existing
   representative metadata to reduce obviously synthetic low-count positions,
   broaden target-piece motifs where feasible, and rerun local train/evaluate
   smoke coverage. Legal move count may guide corpus review but must not become
   the score-axis cardinality again. Exit criteria: each supported complexity
   representative has a defensible sample-cardinality interpretation, console
   samples remain inspectable, and the implementation does not introduce a
   Chess-only runner path.
2. Continue evidence-led performance work on the direct-batch Digits path under
   real GPU-visible test execution. Account for runner overhead, gate
   evaluation, checkpoint/progress writes, dynamic physical batch sizing,
   renderer kernel time, and accepted-evaluation harness cost before optimizing.
3. Revisit console data payload size and restart latency. First-page console
   load should be cheap without hiding in-progress training state, accepted
   evidence, or benchmark preview data needed for inspection.
4. Refine benchmark-owned reference scaling curves. Decide whether benchmarks
   need multiple named reference curves, whether training-compute references
   belong in the same frame, and how the single Cost metric should be named
   internally.
5. Revisit training-progress console presentation. Confirm that selected
   checkpoint, Score, Cost, inference diagnostics, accumulated training
   compute, capacity-limited stop states, evidence counts, physical throughput,
   accepted-only rungs, and provisional evaluation scores are clear.
6. Rename or split `src/leibniz/observation_generation.py` only after the
   generic sample/curriculum boundary is stable. Likely destinations are small
   modules for sample sets, complexity requests, scoring/evaluation events, and
   resource measurement records.

## Design Constraints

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
  outcome, complexity value, seed, generator version, and source identity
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
- Benchmark runners request complexity extent, not generator mechanics. The
  runner should ask for a benchmark-declared complexity interval, then let the
  generator decide how to realize that interval for its domain. In the current
  finite curriculum frame, complexity is log2 sample cardinality: the number
  of possible generated `(input, output)` samples at that rung. Output-head
  size, global move vocabulary size, available legal action count, and other
  task-interface facts are benchmark-private structure unless a benchmark
  explicitly includes them in generated sample cardinality.
- Unsupported complexity intervals are represented by an empty generated
  sample set, not by runner-side benchmark knowledge. A curriculum can request
  a broad interval and let each benchmark decide whether it can realize any
  samples in that interval. Score integrals account for unexpressible lower
  ranges as full competence up to the first expressible rung, while advancing
  past an expressible rung still requires measured above-chance competence.
- Avoid redundant data-description APIs. If a generator returns a sample-set
  object, that object should be the source for requested shape, field
  availability/type, outcome, complexity value, and reproducibility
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
- Console previews and source inspection should be tight outputs of benchmark
  implementation code. The console may format or display generated data, but it
  should not contain parallel benchmark logic that can drift from the generator
  or evaluator being inspected.
- Version the scientific model, not just the benchmark. Generator refinements
  to stroke logic, nuisance distributions, source adaptation, or domain
  assumptions should be identifiable so runs can be compared and reproduced.
- Make reproducibility cheap to do correctly. Seeds, generator version,
  requested shape, determinism-relevant device facts, and complexity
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
  spaces, generated field typing, complexity requests, curriculum or
  evaluation gates, reproducibility facts, resource measurements, and durable
  evidence records.
- Avoid image-first abstractions in new core contracts. Spatial tensors are one
  possible generated field, not the benchmark abstraction.
- Do not make MNIST a special core case. MNIST should be the first external
  validation source implemented by the Digits benchmark package.
- Do not make Chess a special core case either. Use Chess to keep the benchmark
  protocol honest about non-image samples, richer structure, and different
  complexity classes.
- Do not let arbitrary benchmark Python silently define durable evidence shape.
  Benchmark implementations may load and adapt data, but they must return
  core-defined validation/evaluation objects and records.
- Downloaded or parsed real-world data must be reproducible: declare source,
  version/split, digest/checksum, and parser/adaptation identity.
- Validation scores should not affect accepted benchmark Score frontier status
  unless a new score frame is explicitly defined.
- Avoid compatibility layers for old JSON-authoritative benchmark behavior once
  a benchmark has migrated. During transition, cross-check generated JSON
  against Python implementations instead of treating both as independent
  sources of truth.

## Completed Sprint: Source Layer Consolidation

Closed in PRs #239-#244: source-layer cleanup consolidated duplicate helpers,
centralized runtime dependencies, and retired unused proposal-era code without
changing protocol semantics.
