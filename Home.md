# Leibniz Planning Wiki

This wiki is informal development planning for an unstable research codebase.
Items may be revised, reordered, split, or dropped as contracts become clearer.
Authoritative behavior lives in the repository, tests, and accepted PRs.

## How To Use This Page

- Use the repository source, tests, and accepted pull requests as authority.
  This page records design direction and next work only.
- Keep exactly one current-work list: `Rolling Sprint`. Do not create parallel
  roadmap, backlog, active-next, or immediate-sequence sections.
- Update this page when sequencing or design constraints change. Remove stale
  notes once code, tests, or PR discussion capture them better.
- Every implementation PR should tighten a clear contract and test that
  contract. Do not add compatibility layers for removed interfaces before a
  first stable release.
- For the current refactor sprint, implementation PRs should be net-deleting
  lines of code. Delete obsolete code inside the change boundary first; if the
  boundary is naturally additive, delete adjacent dead or redundant code that
  the change makes easier to remove. Do not weaken tests, hide code movement,
  or make cosmetic deletions just to satisfy the count.
- Before adding public surface, ask whether it can be private, generalized,
  deferred, or deleted. Do not add placeholder public artifacts just to make
  layout or tests concrete.
- Keep operational state out of durable planning. Local runs, checkpoints,
  caches, generated working state, and private paths are not source contract.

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
- Tensor sample construction now uses benchmark-owned element programs. Benchmark
  code owns scalar field/target semantics; `tensor_runtime.py` owns coordinate
  lifting, parameter placement, tiling, compilation, caching, synchronization,
  and fallback execution. Core runtime code should not know about Digits curves,
  Chess piece placement, or benchmark-specific targets.
- Chess now uses a deterministic indexed mate-in-one generator family rather
  than a finite FEN ladder. Runtime Chess batches render from global sample
  indexes through one tensor-first sparse piece-slot construction path, while
  full FEN/legal-move/preview records remain bounded inspection projections.
  Chess console previews use representative sample cardinalities rather than
  an exhaustive low-cardinality ladder.
- Complexity is log2 sample cardinality: the number of possible generated
  `(input, output)` samples at a rung. Output-head size, legal-action set size,
  move vocabulary size, and valid label count are benchmark-private task
  structure unless a benchmark deliberately includes them in sample
  cardinality.
- Accepted benchmark Score is a sampled-competence integral over complexity.
  Accepted evaluation probes benchmark-owned complexity intervals until the
  score-integral convergence gate is satisfied, runtime capacity is reached,
  or a finite curriculum is exhausted. The frontier is a contiguous competence
  ladder: later above-chance rungs do not bridge over an earlier failed rung.
  Training estimates and capacity-limited evaluations are provisional.
  Finite-outcome evaluation scores the target contract exposed by generated
  samples, including target distributions when benchmarks provide them.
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
- `leibniz benchmark profile` emits a compact operator profile for tensor-backed
  sample formation. It is diagnostic surface only; ordinary training and
  evaluation behavior remain authoritative for scientific results.
- Relative scoring, pairwise competition/rating, fixed sample-count knobs,
  hand-authored benchmark JSON authority, projection records, and view
  manifests are retired.

## Rolling Sprint

Item 1 is the next active step. Reorder this list as priorities change.

1. Remove the measured Digits training target-construction bottleneck from the
   ordinary `Generator.__call__` tensor path. The current target tensor phase is
   much slower than image tensor rendering and model forward/backward work.
   Collapse or delete the redundant target-generation machinery so tensor-mode
   Digits batches derive labels from the same benchmark-owned sample address
   calculation used by the field tensor path, without materializing per-sample
   Python records. Exit criteria: a net-deleting PR with a focused target-parity
   test, default-convergence MPS before/after timings, and target construction
   no longer dominating Digits training generation.
2. Remove the measured Chess tensor-generation bottleneck from the ordinary
   `Generator.__call__` tensor path. Confirm tensor-mode Chess generation does
   not touch FEN/legal-move/preview metadata, then delete or collapse any
   remaining Python-side work in the sparse board/target construction path.
   Exit criteria: a net-deleting PR with Chess tensor/metadata parity coverage
   and default-convergence MPS timing showing training generation materially
   closer to model forward/backward cost.
3. If training remains generation-bound after Items 1 and 2, make the next PR a
   source-level timing/roofline cleanup rather than a feature PR. The tensor
   formation operator profiler already covers renderer internals; ordinary
   `leibniz benchmark train` timing should expose enough phase detail to
   identify whether the remaining bottleneck is sample-index math, tensor
   program dispatch, device synchronization, checkpoint/progress writes,
   validation gates, accepted-evaluation work, or dynamic physical batch
   sizing.
4. Expand the Chess generator family beyond the first constrained
   corner-mate construction only after the current tensor path is fast enough
   to measure new motifs honestly. The next Chess content step should add new
   programmatic motifs, not a hand-authored corpus, and should keep sample
   cardinality as generated `(input, output)` count rather than legal-move
   count.

## Design Constraints

- The user-facing benchmark implementation protocol must be clean, elegant,
  and intuitive. `benchmark.py` is the part of the codebase benchmark authors
  and reviewers are most likely to read, so the public API should be small,
  explicit, unsurprising, and straightforward to implement.
- Minimize benchmark-surface APIs. Prefer one coherent object or operation
  with derived views over parallel APIs that users must keep in sync.
- Keep one source of truth per fact. Requested shape, generated field type,
  outcome, complexity value, seed, generator version, and source identity
  should not be copied across parallel records; if a fact appears in more than
  one view, one view must be derived.
- Benchmark surfaces own sample generation and domain adaptation. Core code
  should not know how to draw Digits images, parse MNIST pixels, or build
  Chess positions except through generic typed sample/evidence interfaces.
- The ordinary sample-generation API should be the fast path. It must accept a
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
- Avoid redundant data-description APIs. If a generator returns a sample-set
  object, that object should be the source for requested shape, field
  availability/type, outcome, complexity value, and reproducibility
  facts; any schema or description view should be derived from it or from
  generator capabilities, not maintained as a parallel record with duplicate
  fields.
- Request shape is a parameter, not a different API. One sample-generation
  operation should cover scalar, vector, and tensor-shaped output requests.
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
