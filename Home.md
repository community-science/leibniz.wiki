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

PR #228 added generic live resolution discriminability analysis to observation
formation. The digits benchmark now declares a manifest-owned scalar
`resolution_analysis.discriminability_margin`, removes its fixed per-element
canvas extent from materialization, and derives the sampled-canvas floor from
component separation under transform-boundary cases. Keep this behavior
benchmark-manifest driven and field-agnostic; do not add digits-specific source
logic or fixed-shape architecture compatibility.

PR #229 generalized spatial augmentation as homogeneous affine matrix
coordinates. Translation, scale, shear, and coupled linear effects now share a
single observation-formation contract; the digits benchmark declares an
offline-conservative, upright-readable affine envelope so normal training and
evaluation sampling does not depend on runtime rejection. Runtime acceptance
checks, counters, and bounded rejection-cache machinery remain generic
instrumentation/backstops for future benchmark-owned proposal spaces.

Current benchmark follow-up: use the affine and resolution-analysis contracts
to prepare synthetic-only digits training for comparison against MNIST-style
validation. Keep future augmentation expansion manifest-owned, field-agnostic,
and visually inspectable; avoid digits-specific source logic, clipping-based
proposal repair, fixed-shape architecture compatibility, and runtime rejection
as the expected fast path.
