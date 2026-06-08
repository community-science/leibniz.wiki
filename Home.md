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

Recent progress: PRs #258-#284 moved benchmark authority into Python
implementations, made runners request benchmark-owned complexity intervals,
exposed Digits' realized complexity curriculum in the console, and moved
tensor-backed training onto the single generator call surface. PR #272 made the
Digits metadata-free training path tensor-native inside `Generator.__call__`
without adding a second sample generation API. PR #273 moved training gate
estimates onto the sampled-competence scoring path, records measured
inference/training compute from actual batches, keeps provisional training
evidence compact, and makes gate scoring tensor-first rather than
Python-field-first. PR #274 moved Digits runtime-backed tensor generation off
Python field records, made the curriculum use benchmark-selected
representative windows for the competence-integral approximation, and added
timing that accounts for the remaining batch-generation pauses. PR #275 then
removed generated-state tensor precompute from Digits production generation:
training, evaluation, evidence fields, and console previews now sample indices
and render the requested batch directly through the same generator call path.
PR #276 changed training convergence to stop on low normalized rung competence
instead of training all the way to chance, set the default rung competence
threshold to `0.01`, added NumPy to the development environment, and fixed the
console so repeated runs of the same architecture stay distinct by run id and
checkpoint model key rather than being merged by architecture digest.
PR #277 removed user-facing training/evaluation/gate sample-count knobs,
removed sample counts from run identity, renamed recipe-level protocol fields
to evidence counts, and made accepted checkpoint evaluation execute through
runtime-memory-budgeted physical chunks. PR #278
then made accepted evaluation converge per rung instead of using a fixed
evidence count, generalized free competence to all empty complexity intervals,
and preserved interval metadata through training estimates, accepted
evaluation, local result materialization, and console records. PR #279 made
training-estimate drift inspectable against accepted evaluation, refreshed
earlier-rung evidence from replay batches already computed during training,
made accepted-result comparison use the selected checkpoint's score estimate
rather than the terminal training estimate, restored checkpoint selection to
the global sampled-competence score estimate, capped the reduce-on-plateau
learning-rate restart at curriculum expansion, and added a pip-installable
`console` extra for hosted static console publishers.
PR #280 removed user-facing optimizer, learning-rate, and schedule knobs from
`leibniz benchmark train`; made the default `loss-search` optimizer choose an
Adam-style adaptive direction internally while line-searching for a
loss-decreasing step; and separated plateau detection, rung trainability, and
frontier advancement. The `rung_competence_threshold` is now a stop/continue
threshold for a plateaued rung, not an immediate advancement threshold.
PR #281 then strengthened replay retention during training: after the first
frontier rung, training now alternates deterministically between frontier and
prior-rung replay updates, cycles replay across unlocked prior rungs, and
refreshes replay score evidence on every replay batch.
PR #282 then tightened accepted evaluation score semantics: accepted frontier
rungs must now be confidently above chance using the lower confidence bound,
training estimates are materialized as `provisional` scores, and
capacity-limited evaluation scores are also tagged `provisional` through
`evaluation_protocol.score_status` so they remain inspectable without entering
accepted leaderboards or frontiers. PR #283 then made benchmark-owned
complexity spacing explicit, initially set Digits to dense log2-cardinality
windows, renamed the public curriculum/generation contract from legacy
terminology to `ComplexityRequest`, `ComplexityValue`, and
`ComplexityCandidate`, and moved training replay score updates onto direct
sampled-competence records without materializing per-sample measurement records
on the hot path. PR #284 then
made accepted evaluation independent of training curriculum history: checkpoint
records no longer carry `evaluation_rung_count`, accepted evaluation starts
from the benchmark-owned complexity curriculum, and it continues until
evaluation evidence has inspected a fixed lookahead beyond the last
confidently above-chance frontier rung or runtime capacity stops it as
provisional. PR #285 seeded Chess as the first source benchmark that is not
Digits-shaped: it declares a fixed finite UCI move vocabulary, per-position
available legal moves, mate-in-one target distributions, and
`log2(legal_move_count)` complexity candidates. It also made console generated
sample rendering tolerate text-backed/non-image samples instead of assuming
every sample has `field_shape` and `image_data_url`. PR #286 then made Chess
exercise the generic tensor sample path: the existing `Generator.__call__`
surface can now return FEN-backed metadata for inspection or runtime-backed
fixed board tensors and target vectors over the global UCI move vocabulary for
training/evaluation. The runner no longer requires every benchmark to expose
Digits-specific materialization/formation concepts, while Digits remains a
variable-shape materialized benchmark that requires a scale contract.
PR #287 then expanded Chess into a small KQK mate-in-one corpus across
multiple legal-move-count complexity classes, validates legal moves and mate
targets through the rules engine, adds a simple checked-in Chess architecture,
preserves declared FEN observation ids in measurement evidence, and makes
finite sparse curricula stop cleanly in training and accepted evaluation.
PR #288 then made Chess samples inspectable in the console: FEN-backed samples
now include benchmark-owned SVG board images in `image_data_url`, generic grid
move-overlay metadata derived from legal UCI moves and target distributions,
centered 512px board presentation in the Samples pane, hover highlighting for
legal and target/correct destinations, and browser smoke coverage for console
dropdown background/menu-item theme consistency.
PR #289 then broadened the mate-in-one corpus so every legal-move-count
class from `2` through `33` is represented by at least one rules-validated FEN
position, including an exact two-legal-move position. PR #290 then replaced
runner-imposed fixed request windows with a benchmark-owned ordered complexity
schedule. PR #291 then made Chess representative quality explicit: each
candidate records benchmark-defined representative FENs, target policy,
legal-move piece symbols, mate-move piece symbols, and mate count so the corpus
can be reviewed without teaching the runner Chess semantics. PR #292 then
corrected the complexity interpretation shared by Digits and Chess:
`ComplexityCandidate.cardinality` now means the number of possible generated
`(input, output)` samples at a rung. Cardinality `1` is valid
(`log2 == 0`). Output-head size, valid label count, global move vocabulary
size, and legal move count are benchmark-private task structure and metadata,
not the complexity cardinality being integrated. The console web test harness
also now uses the same explicit console-data payload buffer as the Vite plugin
so dense generated preview payloads do not fail CI through Node's default
`spawnSync` buffer.
PR #293 added the first benchmark-owned oracle inference reference curve
surface: complexity candidates may declare an `oracle_inference_compute`
metadata record, local result materialization projects those records into
console `reference_curves`, and the console overlays them on the Score vs Cost
plot. The initial reference is deliberately simple:
Digits uses canvas pixel count (`H * W`) and now emits deterministic reference
points from sample cardinality `1` through the default inference-cost domain:
the first point is `log2(1) == 0`, and later points sample canvas sides on the
4-pixel lattice and derive score from finite affine capacity. Chess uses the
maximum legal move count across the representative samples in the candidate.
Materialization now emits benchmark result views for known benchmarks even
when there are no model runs yet, so the console can show reference-only plots
instead of an empty model-results state.
Oracle points do not expand either plot axis; horizontal and vertical scaling
remain determined only by measured, frontier, and provisional model points.
Plotted overlays are clipped to the chart frame, so oracle reference lines do
not spill into chart margins when the current axis domain cuts through them.
PR #294 then removed the Relative scoring frame entirely. Benchmark evaluation
now accepts a single `Score` directly from checkpoint evaluation evidence;
pairwise competition bundles, Bradley-Terry fitting, relative frontier
confidence, relative evaluation discovery, `score_axes`, and `score_views` are
retired. The console keeps a single vertical `Score` axis label and no longer
has a vertical-axis selector.
PR #295 then applied the same bet to the horizontal axis: benchmark result
views no longer publish `cost_axes`, the console no longer has an x-axis
selector, and the single visible horizontal axis is `Cost`.
PR #296 then changed the Cost metric itself: the single visible `Cost` axis is
now compute integrated over observed complexity intervals. The initial basis is
competence-independent and uses current measured
`inference_compute` as the per-sample density source, multiplied by an explicit
32-bit operation length. This preserves raw inference compute as resource
detail while making the plotted x-coordinate a bit-op cost integral. Oracle
reference curves are projected onto the same integrated axis as cumulative
cost over their successive complexity intervals. Existing result views must be
rematerialized after this contract change; stale views can otherwise show
measured model points on the old raw-inference scale while oracle curves are
on the integrated Cost scale.
PR #297 then tightened the Cost evidence boundary: sampled competence points
record the evaluated `input_shape`, and result materialization reconstructs
per-rung inference density from the architecture specialized to that input
shape. The runner still records run-level maximum inference compute as
throughput/resource detail, but the Cost integral no longer persists or trusts
per-point compute measurements. Training artifacts now keep compact validation
history and checkpoint summaries, checkpoint records do not embed cumulative
sampled-competence history, and portable `results/...` checkpoint record paths
resolve through the active result root during evaluation. Existing local
training/evaluation artifacts that predate sampled `input_shape` cannot
rematerialize under this contract and should be regenerated rather than patched
with a run-level fallback.
PR #298 introduced representative intervals and removed the dense Digits
schedule scan bottleneck. PR #299 then made score and cost construction
explicit integration records: sampled competence and compute-cost integrals now
publish human-readable terms with interval bounds, density, width, contribution,
and final value. Training estimates use the same explicit score-integral shape,
local result records require `score_integral` and emit `cost_integral` where
measurable, stale console payload caching is fingerprinted, and obsolete
parallel score/cost basis fields and normalized view wrappers were removed.
PR #300 then made accepted evaluation stop from explicit score-integral
convergence rather than a fixed frontier-plus-lookahead rung count. Each
accepted-evaluation rung still converges locally by accepted-mass confidence,
but the outer curriculum now continues until the aggregate score-integral
uncertainty is below a relative threshold and the model has shown enough
consecutive post-frontier failures. Evaluation bundles now record
`evaluation_protocol.integration_convergence`, throughput records distinguish
runtime capacity from finite curriculum exhaustion, and the old fixed
`_default_evaluation_frontier_lookahead_rungs` control is retired. A support20
Digits validation run reproduced the same 17,056-step training trajectory and
then accepted evaluation converged after 21 rungs, max complexity 20, accepted
score about `9.1349`, without curriculum exhaustion.
PR #301 then unified provisional training Cost with accepted/materialized Cost.
Training estimates now publish `training_estimate.cost` and
`training_estimate.cost_integral` from the same sampled-competence
input-shape reconstruction path used by local result materialization, while
`max_inference_compute` remains only a diagnostic resource detail. The PR did
not add training lookahead: training Cost covers only intervals training has
actually observed, and the only valid reason for training to inspect beyond its
current frontier is to collect evidence about whether training should continue.
The adjacent cleanup removed the obsolete `ComputeCostPoint` /
`integrated_compute_cost_integral` API, consolidated sampled-competence record
parsing on `CompetencePoint.from_sampled_record`, and removed stale
`ViewManifest.cost_axes` metadata left over from the old multi-axis design.
The support20 validation rerun selected step `15,648`, produced a provisional
training Score `7.6375` at Cost `1,203,367,379.6619`, and accepted evaluation
then produced 191 measurements with accepted Score `9.2264` at Cost
`2,452,266,496.0`. That difference is expected under the current contract
because accepted evaluation inspected farther complexity intervals than
training did.

PR #302 then added compact local result inspection and removed obsolete
derived-view protocol code. `leibniz benchmark inspect` now emits a canonical
`leibniz.local-benchmark-result-summary` document from the same normalized run
records used by console result materialization, but omits dense console
payloads such as point arrays, console view models, model inspections, sampled
integral terms, and embedded training-comparison point series. The adjacent
cleanup deleted the old `projection_records` and `view_manifests` modules,
their CLI validators, and their authority-index coupling. Authority indexes
remain generic artifact/dependency indexes rather than knowing about retired
derived view records.

Current state: the complexity, accepted-evaluation convergence, provisional
score, oracle-reference, single-Score, single-Cost, and explicit integration
contracts are in `main`. The shared curriculum coordinate is log2 sample
cardinality, exposed through `ComplexityRequest`, `ComplexityValue`, and
`ComplexityCandidate`. Benchmarks own their ordered complexity schedules and
how to realize concrete complexity candidates. Digits treats cardinality as
the number of possible generated digit image/label pairs available at the
rung; its ten-label output head remains fixed benchmark-private task
structure. Chess treats cardinality as the number of possible generated
board/target-distribution samples available at the rung; its global UCI move
vocabulary and per-position legal move set remain fixed benchmark-private
task structure. Legal move counts are still useful Chess metadata for
reviewing the corpus, but they are not the
score-integral cardinality. Seeds sample states from finite benchmark-owned
sample spaces: for Digits this currently means a bounded set of digit identity
and affine transform pairs, not off-grid continuous perturbations or new stroke
definitions; for Chess this currently means a benchmark-defined prefix of the
mate-in-one representative corpus.
The score integral treats empty complexity intervals as free competence
wherever they occur, and measured intervals contribute above-chance sampled
competence over their recorded request bounds. Accepted evaluation no longer
has a fixed evidence count and no longer uses training-discovered rung counts
as hints. Evaluation samples each rung until the configured confidence gate is
satisfied, accepted frontier selection requires confidence above chance, and
accepted checkpoint evaluation keeps probing benchmark-owned complexity rungs
until the score-integral convergence gate is satisfied, runtime capacity is
reached, or the finite benchmark curriculum is exhausted.
Physical batch size remains a runtime execution detail.
Console result views can now include benchmark-owned reference curves in
addition to measured/provisional/frontier points. These curves are derived
views, not accepted evidence, and should remain benchmark-owned metadata
projected through generic result materialization rather than runner-side
knowledge about Digits or Chess.
The single Cost axis is now uniformly the bit-op compute-cost integral over
observed sampled-competence intervals. Per-rung input shapes are recorded in
sampled competence evidence; materialization reconstructs inference density by
specializing the architecture to those input shapes and multiplying by the
current 32-bit operation length. Run-level max inference compute remains useful
throughput/resource metadata, but it is not a plotted x-coordinate. Training
provisional Cost is intentionally limited to training-observed intervals;
accepted evaluation is the authority for accepted Score/Cost and must not use
training-discovered frontier hints.
PR #298 then moved training and accepted evaluation onto representative
complexity intervals instead of exhaustive dense cardinality points. The runner
still renders exact benchmark candidates, but sampled-competence records carry
the interval that each representative point owns for score integration.
Skipped representable candidates are charged to the representative interval;
genuinely unrepresentable schedule gaps remain free competence gaps.
Production adaptive planning now requires direct benchmark lookup by
`complexity_candidate_for_request` and must not walk dense benchmark schedules
to reach a target complexity. That guard matters: during #298 validation,
letting the planner fall back to dense Digits schedule scanning recreated the
old candidate-generation bottleneck at high cardinalities. Accepted evaluation
uses a coarse `1.0` complexity interval; training reuses the same bounded
planner machinery with a finer `0.1` interval so models do not have to jump
directly between much harder rungs. Accepted evaluation score chunks now use
tensor targets directly and request per-sample metadata only for the final
frontier measurement bundle.

The #298 support20 Digits validation rerun exposed both the improvement and the
remaining issues. With the corrected training ladder, support20 stopped after
`17,056` steps rather than the earlier `136,096`-step run. The selected
checkpoint had provisional Score `8.2516` at step `15,648`, while the terminal
training estimate was `7.9792`. Accepted evaluation then completed quickly:
`177` measurements, `5,253` score samples, about `1.12` recorded evaluation
seconds, and accepted Score `9.3660`. This is much cheaper than the post-#297
dense evaluation, but it also did not reproduce the old accepted Score around
`13`. Treat the old `13.7385` result as suspect under the now-retired dense
exact-cardinality/free-gap behavior. The remaining accepted-vs-provisional
delta is about `+1.11`, and the evaluation frontier contains noisy near-chance
high-complexity representatives; both should inform the next scoring-design
PR.

The runner has one generator call surface. Training requests metadata-free
tensors through `Generator.__call__`; evidence, result materialization, and
console previews request inspectable metadata from the same operation. Digits
runtime-backed generation samples component and transform indices, renders the
requested tensor batch directly, and derives field records and preview images
from that same tensor path. It no longer materializes or caches specific
generated states as an intermediate artifact. Training estimates use the same
sampled-competence semantics as accepted evaluation, but replay/gate updates
now compute the sampled record directly from predictions so score estimation
does not allocate per-sample measurement records on the training hot path.
Chess now uses that same generator call surface for both metadata and tensors:
metadata previews expose FEN-backed samples, and runtime generation exposes
fixed `18x8x8` board tensors plus target vectors over the global UCI move
vocabulary. Chess console previews now also expose a deterministic static board
image derived from the declared FEN and a benchmark-owned grid overlay for
legal and target moves. The browser renders the generic image and grid overlay;
it still does not implement Chess rules or a Chess-specific board engine. The
current corpus spans every legal move count from `2` through `33`, with each
declared FEN validated through the Chess rules engine as having at least one
mate-in-one target. The checked-in linear fixture has completed local
train/evaluate smoke coverage on the earlier fixture-sized corpus and should be
rerun against the expanded ladder. Core runner code should continue treating
Digits image formation as one benchmark implementation of the tensor sample
path, not as the shape of the benchmark protocol. Finite sparse benchmarks such
as Chess may exhaust their benchmark-owned complexity candidates before the
accepted-evaluation lookahead is satisfied; that should be a clean end of the
available curriculum, not a runtime failure.

PR #276 made training convergence score-based with a default
`rung_competence_threshold` of `0.01`; PR #280 restored the default threshold
to `0.5` as a trainability threshold only. Plateau below the threshold stops
training, while plateau above the threshold permits continued refinement and
possible later frontier advancement. Older local threshold sweeps predate the
current evaluation harness and `0.1` complexity windows, so they should be
treated as historical debugging context rather than current calibration data.
The post-#283 local Digits development sweep completed all 8 checked-in
development architectures against the new complexity window contract, with
terminal training estimates spanning roughly `3.34` to `7.10`. Those local
training records are validation/debugging artifacts, not accepted evidence and
not published results.

For PR #279, support20 training/evaluation showed that accepted evaluation
must be compared against the selected checkpoint estimate, not the terminal
training estimate after later harder-rung training. The final local support20
rerun selected step `9088` / check `284`, with selected-checkpoint estimate
`10.1848`, accepted console score `10.5564`, and terminal training estimate
`9.2372`. PR #280 then replaced the public Adam/reduce-on-plateau recipe with
parameter-free `loss-search`. The first loss-search run exposed a curriculum
bug: without a scheduler, the runner advanced immediately after the first
above-threshold plateau. After adding scheduler-independent plateau refinement,
support20 improved from selected estimate `7.3629` to `8.3796`. Switching the
search direction from raw gradient descent to Adam-style adaptive moments
improved the selected estimate again to `8.8759` with terminal estimate
`8.1756`. PR #281 changed the replay schedule to a 50/50 frontier/replay
curriculum and refreshed replay evidence on every replay batch. The local
support20 validation run selected gate `285` with training estimate `10.3202`
and accepted score `10.8922`, but terminal training state still
regressed to `8.6119` after later harder-rung training. The remaining training
question is no longer the immediate roadmap item, but the post-gate-284
accepted-score regression is preserved in the backlog.

Digits training and accepted evaluation now use dynamic physical batch sizing
when the runtime exposes a fixed device-memory budget. Recipe-level counts are
runner-owned evidence counts, not exposed user options and not immutable
physical batch sizes. Physical execution chunks are selected from runtime
memory budgeting; factual `sample_count` values remain only on evidence
records, sampled-competence points, and throughput records where they describe
rows that actually exist. The runner uses 10% of
total GPU memory as the default batch construction budget; if a single sample
cannot fit under that budget, training can stop as `capacity-limited` rather
than crashing or pretending to have converged. The default CUDA training run
exercised this path through frontier rung 18 at `2292x2292`, with score
`21.3219`, `13344` steps, and dynamic physical/requested batch ratios below
1.0 by the end.

PR #277 also renamed durable protocol surfaces that previously implied fixed
batches: new training protocols use `training_evidence_count` and
`gate_evidence_count`, checkpoint artifacts and evaluation protocols use
`evaluation_evidence_count`. Observed result records still keep factual
`sample_count` where the count is part of the evidence itself. New run slugs no
longer contain `samples512`, and the local architecture manifests under
`results/architectures` do not need or carry evidence-count settings.

Repository policy now treats backend-specific terms as runtime-boundary terms:
`torch`, `cuda`, and `cpu` are banned case-insensitively in Python source
outside `src/leibniz/tensor_runtime.py`. Non-runtime code should use host/tensor
runtime helper functions rather than spelling concrete backend or device names.
Hardware-dependent tests should be run with escalation on this system so GPU
coverage runs instead of silently skipping in the sandbox.

Hosted static console deployment now has an explicit pip packaging contract:
install Leibniz with `python -m pip install -e '.[console]'` and enable pip
caching in the workflow. The matching Pages repository PR updated the deploy
workflow to use the new extra and cache pip downloads keyed on
`leibniz/pyproject.toml`.

Target architecture:

- `src/leibniz/` owns typed benchmark implementation interfaces, validation
  source/result record types, durable evidence validation, and generic
  evaluator/materializer machinery.
- Each benchmark root is an executable benchmark package. Its `benchmark.py`
  file is the source of truth for the benchmark manifest and for composing
  stand-alone surfaces: data generators, outcome spaces, evaluation curricula,
  external validation sources, data loading, parsing, adaptation, and
  benchmark-owned scoring hooks.
- Synthetic sources such as Digits require a reusable data generator that can
  stand alone for scientific use, not only as a benchmark harness dependency.
  That generator is a provisional scientific model of the underlying domain:
  as digit structure, stroke formation, nuisance variation, or real-world
  mismatch become clearer, the generator should be refinable as science rather
  than benchmark-harness plumbing.
- Real-world validation sources such as MNIST require benchmark-owned Python
  code for download, integrity checking, parsing, label mapping, tensor
  adaptation, and potentially multi-source validation scoring.
- JSON documents for benchmark manifests, materialization declarations,
  observation formation, and validation source declarations are artifacts only
  when they are outputs of calculations or derivations from those calculations.
  They are not hand-authored authority and should not get a parallel export API
  before the calculating code needs one.
- Durable result evidence remains plain protocol records. Python code produces
  and validates evidence; accepted evidence must not depend on importing a
  private local benchmark implementation to be inspected later.

Constraints to preserve:

- No active LOC-reduction or code-quality-ratchet sprint exists. PR #227
  removed those artifacts; do not use line-count targets, hand-authored
  inventories, or generated traceability reports as review gates.
- Digits observation semantics, affine variation, discriminability analysis,
  variable-shape scale support, and single-label finite-outcome scoring are
  benchmark-owned contracts. Do not reintroduce trainer-specific resolution
  rules, fixed-shape compatibility shortcuts, or digits-only source logic in
  core protocol layers.
- Keep Digits as one benchmark file. The right cleanup direction is to make
  `src/leibniz/benchmarks/digits/benchmark.py` read as a clear benchmark
  implementation with well-named in-file domain sections/classes, not to split
  benchmark-owned internals into multiple Python files.
- Accepted benchmark evidence lives in evaluation bundles. Leaderboards,
  frontiers, and console plots are derived views. Training records and
  checkpoints are local workflow inputs, and provisional training estimates
  must not be confused with accepted benchmark evidence.
- Score is accepted directly from benchmark evaluation. The old relative
  pairwise competition/rating frame has been retired; do not reintroduce
  pairwise scoring machinery unless a future design establishes a new protocol
  need for it.
- Logical training, gate, and evaluation counts are runner-owned evidence
  counts. They are not user-facing sample-count options, not architecture
  settings, and not physical batch sizes. Physical batch size is a runtime
  execution detail selected from memory budgeting and measured in throughput
  records.
- The local benchmark command surface is `leibniz benchmark train`,
  `leibniz benchmark evaluate`, and `leibniz benchmark publish`. Do not
  reintroduce the old proposal/publication/federation path or the flat result
  view path.
- The console must continue to monitor in-progress training from compact
  progress summaries and materialized views. It must not watch every raw model
  checkpoint artifact or duplicate benchmark execution logic in browser code.

Immediate PR sequence:

1. Improve local result record ergonomics for humans and tools. Simple
   questions like "what score did this run get?", "which checkpoint was
   selected?", "how many points were evaluated?", "what Cost integral was
   materialized?", or "why did training/evaluation Cost differ?" should not
   require loading a huge benchmark view object or dumping deeply nested
   console payloads. Add a compact, typed summary surface or CLI inspection
   path derived from authoritative training/evaluation records and
   materialized views. Keep raw evidence separate from derived views, but make
   common scalar summaries easy to query by run id, architecture digest, model
   key, or benchmark without duplicating authority across parallel records.
   This should also make the training-vs-accepted distinction explicit:
   provisional training estimates cover training-observed intervals only, while
   accepted evaluation may integrate farther.
2. Improve the actual Chess representatives under the corrected
   sample-cardinality and single-Score contracts. PR #289 provides contiguous
   legal-move-count fixture coverage from `2` through `33`, PR #290 makes
   Chess expose a benchmark-owned schedule, and PR #291 exposes piece/mate
   motif metadata for each representative. The next Chess PR should use that
   review surface to reduce obviously synthetic low-count positions, broaden
   target-piece motifs beyond queen-heavy mates where feasible, and rerun local
   train/evaluate smoke coverage against the curated ladder. Deterministic
   construction remains a later option only if it can preserve the
   benchmark-owned sample schedule cleanly. The key design constraint is that
   legal move count can guide corpus review but must not become the score-axis
   cardinality again: each rung should expose benchmark-defined sample
   alternatives, each sample may have its own legal-action set, and the global
   move vocabulary remains task-interface structure. Keep the single
   `Generator.__call__` surface, avoid Chess-specific runner paths, and do not
   add any pairwise scoring path to compensate for Chess difficulty.
3. Continue evidence-led performance work on the direct-batch Digits path under
   real GPU-visible test execution. PR #275 removed the known full-state
   precompute bottleneck, and PR #276 made lower competence thresholds exercise
   deeper curricula. PR #277 made accepted evaluation chunking use the same
   memory-budget direction, and PR #284 intentionally increases accepted
   evaluation coverage by probing past the confident frontier. Remaining
   performance work should account for runner overhead, gate evaluation,
   checkpoint/progress writes, dynamic physical batch sizing, renderer kernel
   time, and the accepted-evaluation harness before optimizing further.
4. Revisit console data payload size and restart latency. The current local
   console payload can be tens of megabytes because materialized Digits result
   views duplicate dense `plot_runs` and `training_history` data, and PR #292
   made generated benchmark preview payloads denser under sample-cardinality
   semantics. A follow-up should make first-page console load cheap by
   reducing duplication and summarizing or lazily loading dense training
   histories/generated previews, without hiding in-progress training state or
   accepted evidence.
5. Refine benchmark-owned reference scaling curves now that the first oracle
   overlay and integrated single-Cost axis are in place. The current Digits
   `H * W` and Chess legal-move-count references are intentionally dumb
   lower-order baselines. PR #296 projects these reference costs onto the
   integrated Cost axis by treating oracle inference compute as a per-sample
   density and accumulating over adjacent complexity intervals. Future work
   should decide whether benchmarks need multiple named reference curves,
   whether reference curves should include training-compute analogues, how the
   single Cost metric should be named internally, and how to present reference
   curves without implying that they are accepted measurements. For
   Digits specifically, revisit the low-cost end of the curve: PR #293 anchors
   cardinality `1` at the benchmark's current 16x16 minimum canvas, so the
   first inference-cost point is `256` rather than a mathematical lower bound
   independent of render-frame policy.
6. Revisit the training-progress console presentation now that the GPU-native
   Digits path and score-based convergence have landed. PR #273 made training
   score estimates use the sampled-competence recipe, PR #275 made training
   compute and inference compute depend on actual dynamically sized batches, PR
   #276 kept repeated architecture runs distinct in the console, and PR #277
   renamed recipe counts to evidence counts. PR #282 renamed the public status
   to `provisional`, and PR #284 made accepted evaluation capable of producing
   accepted-only rungs in the training-vs-accepted comparison. Confirm that
   selected checkpoint, score, inference compute, accumulated training compute,
   capacity-limited stop states, evidence counts, physical throughput sample
   counts, accepted-only rungs, and provisional evaluation scores are clear in
   the console view.
7. Rename or split `src/leibniz/observation_generation.py` only after the
   generic sample/curriculum boundary is clearer. The current name is broader
   than the remaining contents, but a rename should follow the stable concepts
   that emerge from the generator cleanup rather than introduce churn during
   the Digits migration. Likely destinations are small modules for sample sets,
   complexity requests, scoring/evaluation events, and resource measurement
   records.

Deferred but still relevant:

- Add the validation evidence boundary after the generator/core split is clean.
  Define core typed records for benchmark-owned validation sources: source
  identity, benchmark id, split/version, source digest or checksum,
  parser/adaptation identity, outcome mapping, sample count, optional generated
  field type, optional complexity annotations, scoring mechanic, and
  validation-result measurements. Exercise the records with a small fixture
  validation source before implementing MNIST.
- Implement MNIST as a Digits validation source after the validation evidence
  boundary exists. Keep download/cache, checksum verification, parsing, label
  mapping, tensor adaptation, accepted-mass scoring, and accuracy diagnostics
  inside the Digits benchmark package.
- Add validation view materialization and console presentation after validation
  evidence exists. Validation should remain a separate score frame from the
  accepted benchmark Score unless a later PR explicitly defines a combined
  frontier frame.
- Add richer Chess console affordances after the corpus/training path is no
  longer fixture-sized. Static FEN-backed board previews and hover overlays for
  legal/target moves are now in place; later work should make boards genuinely
  interactive and could add a model-inspection surface that lets users play
  against submitted Chess models by applying the same fixed move vocabulary and
  legal-action mask contract.
- Revisit how score integration should interpolate between benchmark-owned
  complexity schedule points after Chess is trainable. Digits and Chess now
  enumerate concrete candidates directly instead of being forced through
  evenly spaced request windows, but accepted scoring may still need clearer
  policy for sparse regions, dense synthetic ladders, and later benchmarks
  whose supported complexities are not integer cardinalities.
- Explore bounded Digits nuisance perturbations after the finite-cardinality
  schedule settles. The recommended direction is to keep the scored complexity
  axis as the finite digit/affine-state cardinality, then optionally let the
  seed draw small within-cell continuous jitter around each selected affine
  state to test local generalization and robustness. The jitter envelope should
  be benchmark-declared, reproducible, small enough not to cross into adjacent
  transform cells or create label ambiguity, and treated as nuisance variation
  unless a later design explicitly promotes it into the measured state-space
  cardinality.
- Continue calibrating the training-process benchmark-score estimate against
  accepted evaluation. PR #273 removed the old validation-loss proxy, PR #278
  aligned empty/measured interval scoring, and PR #279 made comparisons use the
  selected checkpoint estimate. Remaining gaps should now be interpreted
  rung-by-rung as sampling/evidence differences or as real checkpoint
  generalization differences, not as terminal training state being compared
  with an earlier selected checkpoint.
- Return to the remaining training-retention/generalization backlog after the
  next non-training PRs. PR #280 removed public learning-rate control and fixed
  the immediate plateau/advancement conflation. PR #281 made replay stronger
  and improved support20 selected-checkpoint behavior, but the local run still
  regressed in accepted Score after gate `284`: the selected checkpoint around
  gate `285` scored much better than the terminal training state after later
  harder-rung training. A future evidence-led PR should diagnose why later
  training damages retained benchmark performance, with candidate
  directions including rollback/backoff when new-rung training damages global
  competence, replay-aware acceptance, stronger replay scheduling, or a better
  parameter-free optimizer family.
- Keep profiling no-op evaluation on clean result checkouts. Remaining fixed
  cost should come from accepted evidence discovery, summary parsing,
  score materialization, and view transport rather than legacy recomputation.
- Extend the existing `leibniz benchmark profile` surface with NVIDIA system
  and kernel profiling options (`nsys` and `ncu`) when deeper GPU diagnosis is
  needed. Keep this as a general benchmark profiling capability rather than
  adding benchmark-specific profiling scripts.
- Consider making result view materialization more incremental after durable
  evidence formats stabilize, but do not add caches or compatibility layers
  that allow unmeasured accepted evidence onto plots.

Active next step:

- Review the local result record layout around training summaries, evaluation
  bundles, generated console views, checkpoint references, and compact
  inspection summaries. The goal is to make operator inspection and automation
  ergonomic without embedding cumulative history in every checkpoint, requiring
  scripts to traverse bulky console views for simple score/cost/status
  questions, or adding parallel summary formats that can drift from accepted
  evidence. Prefer deletion or consolidation of stale record surfaces before
  adding new convenience helpers.

Design constraints for the active migration:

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
