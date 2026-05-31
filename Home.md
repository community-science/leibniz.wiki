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

## Target Architecture: Contract-Owned Codebase

The equilibrated endpoint for the current contract work is not an incrementally
tidier version of the current file tree. It is a codebase with one durable
source of protocol truth and a small number of projection engines around it.
Hand-authored Python contract-bearing classes are the source of truth. JSON
contracts, TypeScript parsers, schemas, fixtures, source-graph records, console
transport records, and dashboard materializations are projections.

A contract-bearing class is simultaneously:

- a semantic contract declaration,
- an instance validator and normalizer,
- a serializer and deserializer for durable records,
- a source for Python validation runtime,
- a source for TypeScript parser and type surfaces,
- a source for conformance cases,
- a source for console presentation facts when the record has a console role,
- and a source-graph fact emitter.

Generic algorithms live in generic modules. Domain modules supply domain
semantics: names, fields, invariants, allowed values, composition rules,
mathematical behavior, and durable identifiers. Generated files are disposable
projections. Before the first stable release, compatibility layers for retired
temporary representations should not be preserved when a cleaner contract
boundary is available.

### Equilibrium File Set

The target file tree should make authority obvious. At equilibrium, files should
mostly fall into one of three categories: semantic domain code, generic
projection machinery, or thin command/UI shells.

Core contract and projection machinery:

- `contracts.py` owns generic protocols and base objects such as
  `ContractObject`, `ContractSurface`, `RuntimeProjection`, `ConformanceCase`,
  and projection/source-graph interfaces.
- `record_contracts.py` owns record-shaped contracts such as `RecordContract`
  and `FieldContract`, including validation, normalization, Python runtime,
  TypeScript runtime, fixture, and source-graph projection methods.
- `projections.py` owns generic projection discovery, selection,
  materialization, drift checks, and projection manifests.
- `source_graph.py` owns generated graph projection from contract-bearing
  classes and projection manifests.

Domain modules keep meaningful names and own semantics:

- `artifacts.py`, `benchmarks.py`, `architectures.py`,
  `model_inspection.py`, `observations.py`, `measurements.py`,
  `publications.py`, and similar domain files contain contract-bearing classes
  plus domain algorithms.
- Exported durable record classes own their fields, invariants, validation,
  serialization, runtime projections, conformance cases, and source-graph facts.
- Module-level `RecordSpec` islands should disappear when a real domain class
  exists to own the record.

Projection and materialization modules are generic or narrowly named:

- `result_projections.py` converts benchmark runs, imported publications,
  progress records, and measurement datasets into stable result projections.
- `console/projections.py` defines generic console presentation records such as
  summaries, detail sections, metric tables, reference lists, graph views,
  plots, leaderboards, and timelines.
- `console/data.py` becomes a thin assembler that discovers projection sources,
  invokes projections, and writes canonical console data.
- Existing CLI entrypoints remain command wrappers around projection discovery
  and materialization.

The console frontend should render projections rather than reinterpret protocol
records:

- `consoleData.ts` imports generated transport parsers and types.
- `presentation.ts` contains generic presentation record types, preferably
  generated or mostly generated.
- `ConsoleShell.tsx`, `ArtifactBrowser.tsx`, and `PresentationRenderer.tsx`
  provide application shell, navigation, and generic rendering.
- `styles.css` styles the generic presentation vocabulary.

Files that should shrink hard or disappear:

- `console/codegen.py` should not remain a broad design center. Any remaining
  code should discover contract objects and materialize requested projections.
- Handwritten TypeScript parser modules such as artifact-detail,
  model-inspection, operator-vocabulary, benchmark-task, result-view, and
  other durable transport parsers should be generated projections or thin
  imports.
- Domain-specific React renderers such as benchmark dashboards and typed detail
  panels should give way to generic presentation rendering.
- `local_results.py` should stop owning both publication IO and console/result
  projection logic; publication IO and result projection should separate.
- `CONTRACT_GENERATION_STATUS.json` should reduce to thresholds, exceptions,
  and ratchet policy. It should not duplicate source graph authority.
- `scripts/contract_source_graph.py` should disappear or become a thin wrapper
  over `leibniz.source_graph`.

### Architectural Rule

At equilibrium, adding a durable record should mean adding or editing a
contract-bearing Python class. Exposing that record to Python validation,
TypeScript runtime parsing, conformance fixtures, schemas, source graph facts,
console data, or result views should mean selecting projections from that class,
not creating parallel hand-maintained structures.

## Active Sprint: Target-First Contract Collapse

This sprint should now be planned from the target file set backward. The
objective is not to add contract plumbing PR by PR and hope the line count
improves. The objective is to build the end-state spine, migrate behavior onto
it, and let obsolete parallel systems collapse.

### Current Status

- PR #206 introduced the retrospective code and contract-generation inventory.
- PR #207 refined the source implementation line budget and excluded package/build metadata.
- PR #208 added a structural contract-runtime boundary for record extraction.
- PR #209 added a deterministic source-graph projection from the inventory.
- PR #210 added AST-derived record-spec coverage facts in that source graph.
- PR #211 added the first authored record-contract pilot for submission registries.
- PR #212 added generated TypeScript parsing for work-queue items from an authored contract.
- PR #213 tightened the implementation-line ratchet and excluded-category evidence.
- PR #214 refactored the TypeScript parser generator into a reusable record-contract path.
- PR #215 made typed record contracts own their Python and TypeScript runtime factories.
- PR #216 introduced generic contract-object abstractions and moved contract
  artifacts out of the `contracts` package namespace.
- PR #217 converted `work_queues.py` so `WorkQueueItem` owns its record contract
  and runtime projections directly.
- PR #218 converted architecture records toward class-owned contracts and added
  hierarchy/source-graph facts.
- PR #219 added source-graph discovery for class-owned contract objects.
- PR #220 collapsed console transport parsing duplication.
- PR #221 collapsed console result-view validation while preserving parser,
  loader, stylesheet, and dashboard contract coverage.
- PR #222 collapsed generated result-view parser code and removed the
  standalone console Artifacts page while preserving functional console
  navigation, benchmark/model artifact references, and browser contract
  coverage.
- PR #223 removed work queue planning, simplified the benchmark runner to one
  training session at a time, collapsed the Samples console view to one
  deterministically mixed balanced grid, retired work-queue protocol/codegen
  surfaces, and made PR contribution-term validation insensitive to line
  wrapping.
- PR #224 simplified benchmark sample/detail presentation while preserving the
  console navigation surface and persisted active benchmark/page state.
- PR #225 replaced the hidden `.runs` local result root with ignored
  `results/`, added the HF API/Git publication remote boundary, removed
  `.leibniz` and `.runs` compatibility, and renamed storage-facing symbols and
  CLI options to result terminology.
- PR #226, outside the LOC-reduction sprint, decoupled the digits canvas from
  square/fixed-shape assumptions: digits now use independent `W` and `H`
  resolution axes, sampled rectangular canvases, sequence-layout terminology,
  pixel-space stroke rasterization, balanced console sample generation,
  per-sample console materialization batches, and UI-only square preview crop
  metadata while preserving raw full-field sample images. The runner now rejects
  fixed-shape-only architectures for sampled digits runs, and the README
  explicitly tells users to use variable-spatial-shape architectures such as
  adaptive-pooling designs before fixed readout.

Benchmark-design decision now captured by PR #226: the rendered field size must
not be a proxy for sequence complexity. The information-density weighting uses
outcome-space growth rather than canvas pixel count, and digits preserve `C` as
the content-complexity coordinate while sampling canvas shape as a nuisance
materialization factor.

Follow-up benchmark work should add explicit renderer-quality invariants and
review variation bounds under the new sampled rectangular geometry. Those
checks should prove that generated samples remain discriminatable across
representative sequence lengths, canvas shapes, and transform extremes; they
should not reintroduce fixed element extent or fixed-shape architecture
compatibility.

The source graph and inventory are ratchets and traceability surfaces, not
design authority. The next sprint work should stop treating them as the center
of the design. They should become projections from contract objects and
projection manifests.

### Reduction Gate

The sprint should close only when committed `src/leibniz` source lines have
dropped by at least 20% without losing behavior.

Current measured baseline:

- `src/leibniz` source nonblank lines: 34,549.
- Hard 20% close target: at most 27,639 nonblank lines.
- Required net reduction: at least 6,910 nonblank lines.
- Planning target: at most 24,500 nonblank lines, giving room for new generic
  machinery while still deleting obsolete systems.
- Current source nonblank lines after PR #223: 30,688.
- Current net reduction from baseline: 3,861 lines.
- Remaining reduction to the hard close target: 3,049 lines.

Each implementation PR in this sprint must report its measured source-line
delta and reduce committed `src/` lines by at least 1,000 net lines. A proposed
PR that cannot meet that bar should be redesigned, combined with its deletion
consumer, or rejected and retried. Generic machinery is acceptable only when it
lands with the collapse of an obsolete path large enough to clear the same
1,000-line net reduction bar.

Line-count reduction must not weaken contracts. Future PRs in this sprint must
identify the functionality they alter while deleting or generalizing code and
must include test coverage that exercises that functionality at the relevant
contract boundary. Review should reject LOC reductions that remove validation,
normalization, parser behavior, generated-data guarantees, or UI assumptions
without replacement tests proving the preserved behavior.

### Sprint Shape

#### 1. Establish The End-State Spine

Create or settle the target modules before further local optimizations:
`projections.py`, `source_graph.py`, `result_projections.py`, and
`console/projections.py`. This work should define the final vocabulary for
projection discovery, projection manifests, materialization targets, source
graph facts, and console presentation records.

Exit criteria:

- Projection discovery operates over real contract-bearing objects.
- Source graph generation has a repository module home rather than living only
  in a script.
- Console presentation records can express benchmark result summaries, model
  inspection details, and artifact/reference lists without domain-specific
  React data structures.
- At least one existing generated/runtime path moves onto the spine so this is
  not an abstract framework PR.

#### 2. Move Console Transport To Contract Projections

Make TypeScript transport parsers and types projections from Python contracts.
The target is not one more generated file; the target is that handwritten
console parser modules stop declaring protocol schema.

Exit criteria:

- `RecordContract` or a generic projection object emits the TypeScript runtime
  needed by console transport.
- Existing console data validation remains runtime-enforced.
- Handwritten parser modules for work queues, result views, artifact details,
  model inspections, operator vocabulary, or benchmark tasks are deleted or
  reduced to generated imports.
- Browser and TypeScript contract tests still prove malformed transport data is
  rejected.

#### 3. Move Console Presentation To Generic Records

Make Python materialization emit generic presentation records and make the
frontend render those records. React should own interaction, navigation, and
layout; it should not own protocol interpretation for every domain record.

Exit criteria:

- `console/projections.py` can emit detail sections, summary fields, reference
  lists, tables, graph views, plots, leaderboards, and timelines.
- `PresentationRenderer.tsx` renders the generic presentation vocabulary.
- Domain-specific dashboard/detail components shrink or disappear.
- Console smoke and browser contract tests cover the preserved views.

#### 4. Separate Publication IO From Result Projection

Refactor local result handling around explicit projection sources and targets.
Publication checkout operations, import/export IO, benchmark progress loading,
and console result projection should not be one large mixed module.

Exit criteria:

- `result_projections.py` owns benchmark/result/publication view projection.
- Publication IO code is narrow and does not hand-build console view models.
- Repeated document load, validation, digest, canonical write, and summary
  helpers are centralized.
- Existing publish, import, materialize, and console result tests still pass.

#### 5. Bulk Convert One High-Duplication Domain Cluster

Convert a cluster selected for cross-system duplication, not convenience. Good
candidates are architecture/model inspection/resources, or
observation/materialization/inspection. The cluster should touch Python records,
console transport, source graph facts, and presentation records so old parallel
surfaces can be deleted.

Exit criteria:

- Durable record classes in the cluster own contracts and projections.
- Module-level `RecordSpec` declarations that duplicate classes are removed.
- Generated TypeScript, source graph, conformance, and console presentation
  surfaces come from the contract-bearing classes.
- The PR deletes more old code than it adds.

#### 6. Retire Design-Center Codegen And Hand Inventory

After transport, presentation, result projection, and one domain cluster are on
the new spine, delete the obsolete adapters.

Exit criteria:

- `console/codegen.py` is gone or reduced to command-only materialization.
- `scripts/contract_source_graph.py` delegates to `leibniz.source_graph` or is
  removed.
- `CONTRACT_GENERATION_STATUS.json` contains policy thresholds and explicit
  exceptions, not hand-authored facts that contracts can emit.
- The measured line count is at or below the hard 20% reduction target.

### Design Principles

- Start from the target file set, not from the easiest current deletion.
- Maintain intellectual contract decisions by hand in contract-bearing Python
  classes.
- Generate repeated validation, parser, fixture, source graph, console
  transport, and presentation glue when the contract is clear.
- Do not preserve compatibility for retired behavior before the first stable
  release.
- Prefer positive contract tests over tests that memorialize old behavior.
- Avoid arbitrary inventory categories; every carve-out needs a principled
  basis.
- Keep public source traceable as a graph of contracts, runtime support,
  generated outputs, tests, projection manifests, and implementation paths.
