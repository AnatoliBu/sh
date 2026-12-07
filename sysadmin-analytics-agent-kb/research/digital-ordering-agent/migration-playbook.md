# Digital Ordering migration — monolith baseline, parity and distributed risks

Status: reusable QA workflow. The actual corporate monolith, target design,
test platform, release policy and environments have not been inspected here.
Do not assume a particular decomposition, broker, data store, event pattern,
rollout strategy or consistency guarantee. All private findings remain local.

## Objective

Preserve approved business behavior during extraction of Digital Ordering from
the monolith into microservices. First establish a sufficiently tested legacy
baseline, then reuse business scenarios on the new path and independently
cover risks introduced by the new architecture. "Same behavior" refers to
the externally observable business contract, not identical source code,
database tables, internal events or request topology.

Use the [questionnaire](questionnaire.md), [candidate catalog](coverage-catalog.json),
[baseline audit schema](audit-result.schema.json) and
[parity report schema](migration-parity.schema.json). The industry catalog
is a discovery aid, not the baseline and not a required feature list.

## Progress and iteration tracking

Use [progress tracking](progress-tracking.md) and a corporate-local copy of
[progress-template.json](progress-template.json). Track overall gates and
per-slice substeps; M3 includes audit, design, implementation and execution,
while M4 freezes the baseline. Update after each work batch with linked
artifacts, actual run evidence, unresolved blockers and next actions.

## Phases and gates

| Stage | Work | Exit evidence |
| --- | --- | --- |
| M0 Scope and access | Discover legacy entrypoints, versions, configuration, supported channels/markets, test platform, authorized environment; identify what is moving | Pinned baseline revision, scope and access limitations |
| M1 Monolith discovery | Answer domain questionnaire and monolith migration questions using approved documents, code, configurations and repeatable runtime experiments | Filled legacy questionnaire, intended/observed distinction, unresolved decisions |
| M2 Reference gap review | Compare industry candidates, derive local-only scenarios, investigate missing answers in legacy code/runtime | Local obligations and partitions, dispositions for industry leads, approved exceptions |
| M3 Monolith coverage | Audit actual setup and assertions, reuse existing tests, implement missing checks, run legacy tests | Evidence-backed coverage matrix, legacy failures/known defects, prioritized remaining gaps |
| M4 Freeze baseline | Version reusable scenarios, independent expected results, legacy observations, fixtures, comparison rules | Reproducible baseline manifest and approved behavior/exception decisions for scoped slice |
| M5 Target mapping and parity | Answer target migration questions, map each business operation, run equivalent scenarios on new implementation | Per-scenario legacy/new run evidence, normalized comparisons, classified differences |
| M6 Target-specific coverage | Inspect service boundaries and design; contract, component, integration, fault, concurrency and migration transition tests | Architecture-specific coverage and execution matrix, unresolved risks |
| M7 Acceptance | Evaluate parity, independent expectations, architecture-specific checks, readiness and rollback | Owner-approved disposition for exceptions and risks; explicit release recommendation |

Iterate per coherent functional slice if useful. Complete M0–M4 for that
slice before claiming parity; target discovery may happen in parallel but
cannot replace the monolith baseline. Start with composition, available
time, discounts/gifts/tips and order validation; include throttling,
preparation and delivery interactions. Payments remain minimal and
menu publication/sync deferred unless an explicit migration dependency
requires a narrowly scoped check.

### M1: the monolith is an observable reference, not infallible

For each local rule keep three distinct values:

- Intended behavior: approved requirement/contract/config/owner decision,
  with evidence and scope.
- Observed legacy behavior: code path and/or reproducible runtime result,
  exact inputs, revision, configuration and output.
- Expected target behavior: preserve approved legacy behavior or follow an
  explicitly approved change. If intent is unclear, retain a characterization
  observation and open decision; do not silently turn it into a requirement.

Classify known legacy defects explicitly. If the owner approves fixing one
during migration, the old and new results may legitimately differ. If
the owner requires temporary backward compatibility despite a defect,
record that decision and its scope. A match between implementations is
not proof of correctness. An observed difference is not automatically a
regression.

### M3: baseline coverage first

Use the existing test platform and its conventions. Inspect and map test
methods, parameter values, setup, assertions and execution evidence. Prefer
adding shared business scenarios to the existing suite rather than creating
a separate test framework. Preserve tests specific to monolith internals as
legacy-only coverage; do not force them to run on the new implementation.

Distinguish design coverage from executed coverage. Cover approved local
rules with independent expected results; where behavior is only observed,
label characterization tests separately. Run and record baseline evidence
before extracting golden results. Pin the build, contract and config, and
version changes to the baseline rather than silently accepting a new output.

### M4–M5: one scenario, two targets

Use stable local requirement IDs and scenario IDs. A scenario defines
business inputs, initial state, clock, config, dependency responses, action
sequence, independent expectations and comparison policy. Only adapters
should differ where API transport/schema requires it. Keep adapter mappings
reviewable; do not move business computation into an adapter. Compare at
the common external boundary or a documented equivalent business boundary.

A single scenario executes twice using independently initialized equivalent
fixtures. Do not run two submits against the same shared entitlement, stock,
capacity or payment state. Use synthetic test data and isolated accounts;
never mirror production writes. Read-only shadowing requires authorization,
privacy review, and explicit control of side effects. Avoid live replay if
a dependency could mutate production state.

Record logical fixture identity and separate physical IDs per target. Pin
both builds and versions; fix clock and IANA zone, menu snapshot, promotion
and gift policies, currency, tax, availability, kitchen load, provider
responses, address and flags. Reset state, or use independent fixtures,
before every run. Record environment discrepancies as not comparable.

Use exact comparison for business values. Normalize only documented
representation differences such as generated IDs via a bijective logical
mapping, or timestamp encoding of the same instant. A tolerance must be
explicitly approved and field-specific. Do not normalize away money,
rounding, time boundaries, available slot ordering when contractual,
error cause, quantity, selected modifier path, gift identity, or side
effects. Preserve raw authorized evidence and normalized evidence.
If asynchronous processing is expected, compare terminal state within
approved deadline and inspect intermediate allowed states separately;
avoid arbitrary sleeps and unbounded eventual assertions.

### Comparison and result categories

| Result | Meaning |
| --- | --- |
| match | Comparable business outcomes equal under approved policy |
| mismatch | Comparable outcomes differ; triage required |
| not_comparable | Fixture/config/clock/dependency or mapping mismatch |
| not_run | One or both targets have not executed |

Separately record each implementation's independent assertion verdict
(passed/failed/unknown/not run) and a disposition: preserved, approved change,
known legacy defect, target regression, baseline defect, environment issue,
unresolved, or not applicable. Both can match and fail the independent
oracle; report the defect rather than claiming success. Both can pass
approved target-specific expectations yet differ because of an approved change.

### Example: comparable scenario

Synthetic, not local policy. Freeze restaurant time 13:30, closing 14:00,
preparation 30 min, no throttle and pickup. If the approved rule permits
handoff at closing, assert ASAP=14:00 and exact last custom slot under
configured grid. Run the same data and independent expectation against
both implementations. At 13:31, use the local reject/roll-forward rule,
not the observed monolith response alone. Include a mixed item/combo/gift
order and check exact prices, modifiers, discount, tip and ready-time output.
Keep fixture and scenario IDs stable across targets.

## M6: migration-specific risk catalog

These are architecture discovery and test-design candidates, not domain
requirements and not additional items in the 546-row business catalog.
Use only risks applicable to the observed target design. Keep coverage
separate from the business parity denominator. Existing X candidates may
overlap; deduplicate local obligations.

| ID | Risk / question | Evidence to seek and test |
| --- | --- | --- |
| MR001 | Boundary mapping | Every moved business operation has a target owner and observable contract; no missing path |
| MR002 | Contract compatibility | Required/optional/null/default fields, enum, version, units, errors; old/new consumers |
| MR003 | Money across boundaries | Decimal/minor-unit precision, currency, discount/tax/tip allocations and serialization |
| MR004 | Time across boundaries | UTC instant vs local date/time, zone, precision, clock skew, horizon and cutoff |
| MR005 | Object graph mapping | Regular item, combo child, item gift, combo gift, modifiers, identity, quantity and parent paths |
| MR006 | Configuration parity | Flag/default/override precedence and versioned effective settings across services |
| MR007 | Snapshot coherence | Quote, validate and submit use documented menu/config/stock/capacity version or revalidate |
| MR008 | Data ownership | Authoritative writer, read models and visibility; no conflicting writes |
| MR009 | Partial dependency failure | Missing/late response and timeout before/after remote commit; explicit client result |
| MR010 | Retry budget | Transient/permanent error classification, timeout, backoff, bounded retries; no retry storm |
| MR011 | Idempotency | Repeated requests/events and ambiguous response; stable logical order and side effects |
| MR012 | Idempotency conflict | Same key/different payload; scope, expiry and documented rejection/reuse |
| MR013 | Atomicity/compensation | Order, capacity, gift and coupon reservations; partial commit and recovery |
| MR014 | DB/event consistency | If outbox or equivalent exists, commit/publish crash windows and recovery |
| MR015 | Delivery guarantees | Duplicated, delayed, reordered, missing or replayed events according to actual guarantees |
| MR016 | State transitions | No illegal regression; allowed intermediate states, eventual convergence deadline |
| MR017 | Concurrent capacity | Competing ASAP/custom reservations, last slot, reschedule and release |
| MR018 | Concurrent entitlement | Last gift/coupon/stock eligibility, cancellation and exactly-once business effect where promised |
| MR019 | Service restart | Crash/restart around state transitions; recover without duplicate effects |
| MR020 | Read-after-write | Immediately requested order/quote visibility follows declared consistency contract |
| MR021 | Error mapping | Preserve client-facing business error category and useful fields across service boundaries |
| MR022 | Tenant/location isolation | Cache/lookup/event/identity scope and no cross-store state leakage |
| MR023 | Dependency compatibility | Consumer/provider version skew and independent deployment; contract tests |
| MR024 | Observability | Correlation IDs, trace, logs and metrics link failed operation and recovery without sensitive data |
| MR025 | Latency and capacity | End-to-end latency, resource/queue saturation and burst behavior against approved SLO |
| MR026 | Safe degraded mode | Dependency unavailable, circuit open or fallback; no fabricated valid time or discount |
| MR027 | Routing coexistence | If phased rollout, legacy/new routing, sticky order ownership and cross-path requests |
| MR028 | Data migration/backfill | If applicable, completeness, identity mapping, units, state, reconciliation and repeated backfill |
| MR029 | In-flight orders | If coexistence, create before switch then read/modify/cancel after switch; no orphan |
| MR030 | Rollback | If supported, in-flight requests, ownership and duplicate/replay protection during rollback |
| MR031 | Contract vs transport | Real service integration covers behavior that mocks cannot establish |
| MR032 | Fault recovery | Bound recovery, dead-letter/reconciliation and operator action where designed |

Architecture references for agent discovery:

- [Microsoft Azure Strangler Fig](https://learn.microsoft.com/en-us/azure/architecture/patterns/strangler-fig)
  — incremental routing and coexistence, applicable only if this rollout
  follows that pattern.
- [AWS Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
  — atomic persistence/publication motivation, duplicate messages and order.
- [AWS Saga pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-data-persistence/saga-pattern.html)
  — coordination/compensation across transactions, if used.
- [Contract testing](https://martinfowler.com/articles/microservice-testing/testing-contract-introduction.html)
  — consumer-facing boundary contract verification.

These official/technical references were checked for relevant guidance.
They do not prescribe the actual corporate implementation.

## M7: reporting and acceptance

Maintain a separate baseline audit for monolith and a target audit for
microservices using shared local obligation and partition IDs.
A parity report references the same IDs and scenario IDs rather than
duplicating the domain catalog. Use separate architecture-only IDs for
target-specific risks; map overlapping X cases. Record scope/versions,
unresolved questions, legacy defects, approved changes, skipped or
non-comparable scenarios, and evidence for each target.

Report, separately:

- Monolith design and executed coverage of confirmed local partitions.
- Microservice design and executed coverage of the same confirmed partitions.
- Parity: matches/mismatches/not comparable/not run for the agreed shared
  scenario set; also independent oracle verdicts and approved changes.
- Architecture-specific design and executed coverage of applicable risks.

Do not claim full parity based only on HTTP success or on a percentage that
omits mismatches/not-run cases. Define the common denominator before runs;
approved changes remain visible. Treat missing baseline evidence as a blocker
for claiming parity of the affected scope. Agree release thresholds, critical
scenario set, operational monitoring and rollback conditions with product/QA
owners; no universal percentage or latency threshold is assumed. A failed
critical invariant, unresolved material regression or lack of comparable
evidence must be escalated rather than hidden. Release approval is human/
organizational, not an automated agent decision.

## Agent task for the migration

First study the monolith and complete the monolith-stage questionnaire.
Compare with industry references, resolve local policies, audit and expand
the monolith's test coverage where authorized. Save repeatable scenario
definitions, independent expected results and actual legacy observations.
Do not begin normative target parity assertions by copying target code.
Once the baseline is frozen for a slice, inspect the new service design,
run the same business scenarios through adapters and compare results.
Investigate every material difference and separately design tests for
the actual distributed risks. Return a traceable report, not a test count.
