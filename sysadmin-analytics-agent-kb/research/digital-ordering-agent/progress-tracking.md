# Migration progress tracking — where we are

This is the tracking protocol, not live corporate project status. Copy the
[blank tracker](progress-template.json) into the authorized corporate work
area. Keep it beside the filled questionnaire and coverage artifacts.
Do not publish filled trackers, corporate references, results or decisions
to the public research repository.

## Single source of progress

Maintain one corporate-local `progress.json` using the supplied template
and a concise derived `STATUS.md` for humans. Existing corporate work
tracking can be used instead if it represents the same information and
stable IDs. Do not create a parallel task system unnecessarily.
The tracker links to existing artifacts; it must not duplicate their
detailed requirements, fixtures, results or evidence.

Use the canonical M0–M7 identifiers in [migration-playbook.md](migration-playbook.md).
M3 includes audit, design, implementation and execution of monolith tests;
M4 is baseline freeze, not another name for test implementation.
These substeps are tracked separately by workstream.

## Update protocol

At the start of every iteration read the latest tracker and source artifacts;
resume unfinished work rather than restarting discovery. At the end of every
meaningful work batch (and before returning a report), update progress from
actual artifacts and execution evidence. Record as-of date, iteration,
revisions, changed IDs, blockers, decisions and next actions. If an iteration
produced no new evidence, say so. Preserve history via existing corporate
version control or an append-only iteration log. Do not overwrite previous
baseline observations when a build or configuration changes.

The human summary should answer:

1. Where are we overall, and which functional blocks are active?
2. What specifically changed since the previous report?
3. Which phases and workstreams are complete, partial, blocked or deferred?
4. What do we know about actual test design and execution coverage?
5. What is preventing the next gate, and what will be done next?

## Status vocabulary

| Status | Meaning |
| --- | --- |
| not_started | No meaningful work recorded |
| in_progress | Work started; completion evidence still missing |
| blocked | Cannot advance this scope without named prerequisite/access/decision |
| ready_for_review | Evidence produced, required review not completed |
| done | Exit criteria satisfied, evidence linked, required review completed |
| deferred | Explicit scope decision with rationale |
| not_applicable | Evidence establishes this work does not apply |

Do not use done for a partially answered questionnaire, a list of test names,
a planned test, a skipped run or a single smoke observation. A blocker on
one subset must not block unrelated workstreams. Record affected scope.
Unknown applicability in the candidate catalog is not deferred work.
Status is not a percentage. Never derive a global percent by averaging
arbitrary stage weights.

## Overall milestones

| ID | Gate | Evidence required before done |
| --- | --- | --- |
| M0 | Scope and access | Pinned legacy revision and routing, available sources and platforms, explicit access limitations and agreed slice scope |
| M1 | Monolith discovery | Evidence-backed local policy answers, intended vs observed behavior, unresolved questions identified and dispositioned for scope |
| M2 | Reference gap review | Applicable candidates mapped to atomic local rules, unknowns tracked, local-only rules and decisions retained |
| M3 | Monolith coverage | Audited assertions and partitions, agreed gap plan, authorized missing tests implemented and relevant runs recorded; residual gaps explicitly accepted or blocking |
| M4 | Behavioral baseline | Versioned reproducible shared scenarios, fixtures, independent expectations, observed legacy outcomes, comparison rules and approved exception decisions |
| M5 | Microservice parity | Comparable runs on genuinely distinct implementations, material differences investigated, approved changes and remaining blockers visible |
| M6 | Architecture coverage | Applicable distributed risks mapped to tests and run evidence, residual risks dispositioned |
| M7 | Migration acceptance | Approved release criteria, unresolved risks and recommendation reviewed by authorized owners; not an agent-only decision |

Allow partial progress and review by functional slice. Do not claim a global
gate complete while material required slices remain incomplete without an
explicit approved scope decision. Target design discovery can overlap legacy
work but does not substitute for a frozen baseline.

## Workstream view

Use these starter slices; add local-specific slices or split large ones without
changing existing IDs. Candidate prefixes and question IDs are discovery hints,
not disjoint sets or coverage denominators. Overlapping references and
obligations are deduplicated by stable local IDs. For deferred menu sync,
filter by candidate scope rather than all M/X prefixes.

| ID | Workstream | Default scope |
| --- | --- | --- |
| F01 | MenuItem and modifiers | Core |
| F02 | Combo composition | Core |
| F03 | Item gift and combo gift validation | Core |
| F04 | Gift pricing and fiscal/POS rules | Core |
| F05 | Order discount eligibility | Core |
| F06 | Discount calculation, stacking and allocation | Core |
| F07 | Tips, taxes, fees and totals | Core |
| F08 | Restaurant schedules and configuration | Core |
| F09 | ASAP | Core |
| F10 | Custom time and available slots | Core |
| F11 | Kitchen preparation time | Core |
| F12 | Order throttling | Core |
| F13 | Delivery time and location | Core |
| F14 | Order validation and cross-feature interactions | Core |
| F15 | Order submission and lifecycle | Core |
| F16 | Minimal payment boundary | Minimal boundary |
| F17 | Menu synchronization (deferred) | Deferred |

For each row track separately:

| Step | Completion evidence |
| --- | --- |
| Discovery | Local rules, exact sources, configuration and intended/observed distinction |
| Reference review | Relevant candidate dispositions and unanswered questions |
| Coverage audit | Atomic rules/partitions mapped to actual tests/assertions and gaps |
| Test design | Prioritized missing scenarios with independent oracle and fixtures |
| Implementation | Authorized changes/test IDs, review and traceability |
| Monolith execution | Relevant current run evidence, failures and non-run cases |
| Baseline | Frozen scenario and fixture manifest with legacy observation and approved comparison policy |
| Parity | Target result and comparison disposition for comparable scenarios |
| Architecture specific | Applicable service-boundary risks, checks and execution evidence |

A workstream may be at test design while another remains in discovery.
Maintain explicit next action and linked blockers, not merely a color.

## Metrics and honest denominators

Derive counts from the corresponding current artifacts, not from the
number of files, PRs or total tests. Null means unavailable/not measured;
zero is a measured count of none. Record source path, scope and as-of
revision for each metric object. Keep unknown/not run visible.

| Metric | Definition |
| --- | --- |
| Questionnaire | Total and counts by question status; additionally fully resolved vs partial answers for the scoped baseline; observed_only is not normative confirmation |
| Candidate review | Total by catalog scope, reviewed applicable/not applicable/disputed, unknown/unreviewed and deferred; do not count unreviewed as intentionally deferred |
| Monolith coverage | Unique confirmed applicable local partitions, design status counts, separate execution status counts; report observed-only characterization separately |
| Target coverage | Same common business partition IDs; record scope changes explicitly; target-specific risks separate |
| Baseline | Planned shared scenario IDs, comparable reproducible legacy runs, frozen cases, blocked and not run |
| Parity | Agreed scenario denominator, match/mismatch/not comparable/not run; independent oracle verdicts and approved changes separately |
| Architecture | Applicable risk obligations and their design/execution statuses; unknown/deferred outside confirmed denominator |

If reporting a percentage, show numerator and denominator and scope.
For design coverage use fully covered unique confirmed applicable
partitions / all confirmed applicable partitions. For verified coverage,
require relevant successful execution and adequate assertions on the
same pinned scope. No artificial weighting for partial coverage.
Report characterization, approved changes, unknown requirements and
unreviewed scope separately; a small confirmed denominator must not
be presented as total product coverage.

## Backlog, blockers and decisions

Keep stable work item IDs or links to the existing corporate tracker.
For each blocker record affected stages/slices, what is missing, owner
if known, next action and status. For decisions include evidence, who
approved it when applicable, scope and effect on baseline/parity. Keep
suspected defects separate from confirmed defects; preserve known
legacy defect dispositions. Every next action should state what will
be verified and which artifact or run evidence will establish completion.

## Human status report format

Use a short report derived from progress.json and linked source artifacts:

- As of, iteration, baseline revision, target revision, scope.
- Current focus and completed changes since last report.
- M0–M7 table with status, evidence and remaining gate criteria.
- Workstream matrix: discovery, reference review, audit, test design,
  implementation, monolith run, baseline, parity and architecture.
- Metrics with explicit denominators and unknown counts.
- Active blockers and decisions required.
- Next prioritized actions with concrete exit evidence.

Do not claim live progress beyond the last recorded iteration.
