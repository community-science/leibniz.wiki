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

## Active Sprint: Contract Ratchet

This sprint tightens the relationship between handwritten contracts, generated
runtime surfaces, and source inventory. The goal is to make conceptual pivots
mechanically cheap: contract intent should be maintained by hand, while repeated
Python and TypeScript glue should increasingly be derived or bounded by explicit
contract/runtime machinery.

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
- PR #215 is making typed record contracts own their Python and TypeScript runtime factories.

The inventory is a ratchet and traceability surface, not design authority. For
each PR, inspect the current source before deciding which code should move
behind a contract/runtime boundary.

### Remaining PR Sequence

#### 1. Contract-Surface Coverage Graph

Status: merged as PR #210.

Replace ad hoc `RecordSpec` text scanning with AST-derived source facts that
map record declarations to modules and surfaces. Publish a generated source-map
artifact for tests rather than hand-maintaining every edge.

Exit criteria:

- Record declarations are discovered from source structure.
- Contract surfaces can be checked against generated source facts.
- Tests fail when declared surfaces drift from actual record declarations.

#### 2. Contract-Authored Schema Pilot

Status: merged as PR #211.

Choose one small record family after inspecting the current source, move its
schema declaration to a handwritten contract artifact, and generate the Python
`RecordSpec` plus conformance fixtures from that contract.

Exit criteria:

- The contract artifact is the maintained schema.
- Python validation machinery is generated from that artifact.
- Existing behavior is covered by positive contract tests, not retired-behavior tests.

#### 3. TypeScript Generation Pilot

Status: merged as PR #212.

Extend the same authored contract to generate the corresponding TypeScript
parser or type surface where a real web consumer exists. Keep React rendering,
layout, and interaction code handwritten.

Exit criteria:

- A Python-owned contract produces both Python and TypeScript validation surfaces.
- The generated web file is deterministic, isolated, ignored by Git if materialized, and checked by tests.
- Handwritten TypeScript no longer duplicates schema details for that surface.

#### 4. Ratchet Tightening

Status: merged as PR #213.

Lower the handwritten domain-implementation budget after each successful
extraction. Add positive tests for excluded categories so new carve-outs require
a structural marker, generated-output status, authored-data status, or another
principled basis.

Exit criteria:

- The budget reflects the new source state.
- Excluded source categories have structural or generated evidence.
- New source cannot escape the ratchet through arbitrary category creation.

#### 5. Generic Record-Contract TypeScript Generation

Status: merged as PR #214.

Replace one-off generated TypeScript parser templates with a shared path that
derives parser/type code from authored record contracts.

Exit criteria:

- Generated TypeScript record types reflect contract fields, optional fields, literals, sequences, and allowed values.
- Generated parsers reject unknown fields when the authored contract is closed.
- Parser helpers are emitted only when the contract needs them.
- Protocol-owned literals remain injected through protocol vocabulary constants rather than hardcoded in generated parser output.

#### 6. Contract-Owned Runtime Factories

Status: in review as PR #215.

Move generated runtime behavior onto the typed record-contract classes so
callers ask contract objects to produce Python or TypeScript runtime surfaces,
rather than sending raw contract JSON through a separate codegen module.

Exit criteria:

- Authored record contracts parse into explicit typed contract objects.
- Python `RecordSpec` generation consumes typed contract objects.
- TypeScript parser/type generation is a method on `RecordContract`.
- Console generation passes only console-specific names, imports, and protocol constants.

#### 7. Pivot Audit

After the generated-contract machinery has both Python and TypeScript consumers,
review whether the source graph and codegen boundaries would allow a major
contract-representation change with localized edits. Any broad mechanical edits
exposed by that audit become the next ratchet target.

Exit criteria:

- The audit identifies remaining mechanical coupling points.
- The next sprint target is selected from concrete coupling evidence.
- The source graph can explain the affected modules, generated outputs, tests,
  and contract surfaces.

### Design Principles

- Maintain intellectual contract decisions by hand.
- Generate repeated validation, parser, fixture, and transport glue when the contract is clear.
- Do not preserve compatibility for retired behavior before the first stable release.
- Prefer positive contract tests over tests that memorialize old behavior.
- Avoid arbitrary inventory categories; every carve-out needs a principled basis.
- Keep the public source traceable as a graph of contracts, runtime support, generated outputs, tests, and implementation paths.
