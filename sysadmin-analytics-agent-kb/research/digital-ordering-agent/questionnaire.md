# Product discovery questionnaire — stage one

Purpose: have an authorized corporate agent reconstruct local Digital Ordering
behavior before judging coverage. This is a research questionnaire, not a
test checklist and not a survey for the human user to complete manually.
Use [questionnaire-template.json](questionnaire-template.json) as the
fillable artifact; keep the filled copy exclusively in corporate storage.

## Migration-first protocol

For a monolith-to-microservices migration, answer Q001–Q057 against the
monolith first (Q051 remains deferred; Q052 is payment boundary only).
Use code and repeatable non-production experiments to establish actual behavior.
Preserve intended rule and observed result separately. Freeze the first-pass
answers with revision and configuration metadata. Answer Q058–Q063 during
target discovery; reuse the earlier domain questions against the new design
without overwriting the monolith answers. Follow the
[migration coverage playbook](migration-playbook.md) for phase gates and parity.

## Protocol and phase gates

1. Read local instructions, scope and accessible requirements/contracts/code.
   Fill each question from actual evidence. Record exact repo revision,
   symbol/line, document section, configuration scope and version or approved
   owner decision. Do not invent answers or blindly copy external rules.
2. For each answer distinguish intended behavior from observed implementation.
   If only code exists, use observed_only. If sources disagree, use disputed.
   If access is missing, use blocked. Not applicable requires evidence;
   deferred is a scope decision, not a coverage conclusion.
3. Only after the first pass compare mapped catalog prefixes and read relevant
   reference notes and vendor documentation. A candidate may generate a new
   question; record it with its own Q ID in the corporate copy, resolve locally,
   then update the affected answers. Also derive local-only questions and rules.
4. Convert supported local answers into atomic obligations and partitions with
   stable local IDs. Link Q IDs and specific candidate IDs as appropriate.
   Do not use one question or candidate as a single test or as a denominator.
5. Audit test platform and source assertions against those local obligations
   using the [audit output schema](audit-result.schema.json). Unknown answers
   are discovery gaps, not proven missing tests. A confirmed subset may proceed
   while unresolved questions are reported separately.
6. Plan and implement missing tests only within authorization, with local
   independent oracles and execution evidence. Keep menu sync deferred and
   payment boundary minimal.

## Answer format

For every question provide status, answer, evidence, open issues and local
obligation IDs once derived. Status options: confirmed, observed_only,
not_applicable, unknown, disputed, blocked, deferred. A confirmed answer
requires a normative local authority; source implementation alone cannot
confirm intent. An answer may describe multiple policies by configuration
scope rather than invent a single default. Explicitly distinguish current
and selected fulfillment time, physical vs financial quantities, and
configured vs effective values. Record examples with assumptions and exact
boundary values; mark missing data explicitly. Never export filled answers.

A question is resolved for normative test design only when the applicable
behavior and expected output are established. Unknown/disputed/blocked
questions may yield characterization or investigation tasks, not normative
assertions. Deliver the filled questionnaire and unresolved-decision list
before claiming a coverage baseline.

## Questions

### Domain and entrypoints

| ID | Question | Required answer detail | Candidate groups |
| --- | --- | --- | --- |
| Q001 | What services and API versions build, price, list available times, validate, submit and retrieve orders? | Entrypoint → owner → input/output → dependencies → side effects; feature flags, markets and channels. | OG, O, OV |
| Q002 | What are the actual schemas and relations for MenuItem, modifiers, combo, item gift and combo gift? | Field/discriminator, definition ID vs instance ID, reference paths, cardinality, supported nesting and examples of each. | OG, MC, GF |
| Q003 | Which object operations and fulfillment/channel modes are supported, and which are deliberately unsupported? | Feature/mode matrix with configuration scope, default and overrides. | M, C, OC |
| Q004 | Which data sources and snapshots govern build/quote/validate/submit? | Authority per field; clock, configuration, revision, dependencies; consistency and error policy. | OV, TV, X |

### Order composition

| ID | Question | Required answer detail | Candidate groups |
| --- | --- | --- | --- |
| Q005 | Can the same item occur standalone, inside multiple combos, as a gift and inside a gifted combo? | Identity, merge/split rules and independent modifier paths; mixed-cart example. | OG, MC, OC |
| Q006 | How are modifier groups, required/default options, nested modifiers and repeatable options validated? | Min/max per distinct choice vs quantity, per parent unit vs line, default removal, invalid relation and exact errors. | MC, M, OC |
| Q007 | How is a combo composed and edited? | Required/optional slots, allowed item references, quantities, replacements, variants, invalid or missing component. | MC, OC, OG |
| Q008 | How are quantity, item/variant changes, additions, removal and line merges handled in each context? | Accepted bounds, quantity propagation, stable instance IDs, preservation/revalidation of modifiers. | MC, OC, C |
| Q009 | Which availability conditions apply to items, combo children, modifiers and gifts? | Store/channel/menu/item schedules, stock, current vs selected time, overrides and exact failure semantics. | M, OC, ST, GT |
| Q010 | How are base item, combo, modifiers, upgrades and quantity priced? | Independent formula; pricing model, currency precision, per-unit vs per-line, parent vs child allocations. | C, MC, GP |

### Gifts and fiscal price

| ID | Question | Required answer detail | Candidate groups |
| --- | --- | --- | --- |
| Q011 | How is entitlement to item gifts and combo gifts established? | Reward source, explicit vs automatic selection, valid object IDs, eligibility predicates and limits. | GF, OG |
| Q012 | Which thresholds, qualifying products, customers, time windows and compatibility conditions apply to gifts? | Decision table; eligible subtotal and quantity, boundary inclusivity, invalidation, multiple rewards. | GF, DE, DV |
| Q013 | Can each gift type be zero-priced or nominal-priced? | Price strategy, minor/major unit, currency, scope/default/override, approved market/fiscal/POS authority. | GP, GF |
| Q014 | How does nominal gift price apply to quantity, combo components and modifiers? | Per unit/line/reward, parent vs child allocation, fiscal floor, extras/upgrades, rounding and tax categories. | GP, MC |
| Q015 | How do removal, replacement, expiry, retry, cancellation and order changes affect gifts? | Eligibility recomputation, entitlement consumption/release, effective price and side effects. | GF, GP, GT |

### Order discounts

| ID | Question | Required answer detail | Candidate groups |
| --- | --- | --- | --- |
| Q016 | Which order-level discounts exist and how are they activated? | Fixed amount/percentage, automatic/code/manual, identity, configured values, supported scope. | DE, DC |
| Q017 | What predicates determine discount eligibility? | AND/OR decision table for amount, quantity, required/excluded products, customer, usage, restaurant, fulfillment, time; boundaries. | DE, GF |
| Q018 | What amounts qualify and what amounts can be discounted? | Separate qualifying and discountable bases; paid items, combos, gifts, modifiers, fees, tax, prior discounts. | DE, DC, GP |
| Q019 | How is effective percentage/fixed discount calculated? | Formula, maximum/minimum, cap or rejection, precision, rounding phase and worked examples. | DC, C |
| Q020 | How do multiple discounts and gifts interact? | Allowed combinations, order of operations, additive vs compound, incompatibility resolution, gift floor, circular dependencies. | DC, DV |
| Q021 | How are order discounts allocated across eligible lines and combo components? | Allocation formula, residual tie-break, tax/fiscal floors, partial refund behavior; sum invariants. | DC, GP |
| Q022 | When are discounts revalidated and usage reserved/consumed/released? | Quote/validate/submit, expiry, changes, concurrency, retries and cancellation. | DV, X |

### Tips and order totals

| ID | Question | Required answer detail | Candidate groups |
| --- | --- | --- | --- |
| Q023 | Which tips are supported and under what conditions? | Enablement, presets/custom, omitted/zero, recipient, fulfillment/channel/payment restrictions and distinction from service charge. | TP |
| Q024 | How are tips calculated and recalculated? | Fixed vs percentage, base, discounts/gifts/extras, tax/fees/delivery, limits, currency rounding and edits. | TP, DC, GP |
| Q025 | What is the complete monetary calculation sequence and reconciliation contract? | Ordered formulas for subtotal, discounts, gift nominal price, taxes, fees, delivery, tips and payable; independent worked examples. | C, GP, TP, DC |
| Q026 | How are receipt, persisted order and payable amounts reconciled? | Expected field mappings, tax and receipt policies; minimal payment boundary only, partial/full cancellation where supported. | TP, GP, P |

### Calendar and schedules

| ID | Question | Required answer detail | Candidate groups |
| --- | --- | --- | --- |
| Q027 | Which distinct schedules govern order acceptance, kitchen, pickup, delivery and menu eligibility? | Calendar mapping per operation and time axis; timezone, service type, hierarchy/defaults. | FT, ST |
| Q028 | What happens before opening, after closing, during breaks and on closed days? | Decision table for ASAP vs custom, pickup/delivery, outside-hours preorders, cutoff and next open day. | FT, ST |
| Q029 | How are overnight windows, business date, holidays, overrides and DST resolved? | Precedence, interval boundaries, local timezone, overnight and exceptional examples. | FT, ST |
| Q030 | What are booking horizon, minimum lead time, slot grid and opening/closing inclusivity? | Exact units, clock precision, calendar vs rolling horizon, grid anchor, cutoff, partial slots. | FT, AT, ST |

### ASAP and custom time

| ID | Question | Required answer detail | Candidate groups |
| --- | --- | --- | --- |
| Q031 | What does ASAP mean and how is it computed? | Reference algorithm with time components and their precedence, rounding, fallback and no-slot behavior. | AT, KP, TH, DT |
| Q032 | Can ASAP roll forward across a closing time, break, day or capacity limit? | Decision table, maximum wait/horizon, exact error and boundary examples. | AT, FT, TH |
| Q033 | How are available custom dates and time slots calculated? | Forward/backward feasibility, interval/grid, lead time, prep and delivery calendars, ordering/sorting. | ST, FT, KP, DT |
| Q034 | How are custom times validated for all object contexts and time-sensitive promotions? | Past/off-grid/outside horizon, incompatible item windows, gift/discount expiry, errors and revalidation. | ST, OV, GT |
| Q035 | How do time modes and fulfillment changes affect an existing order? | ASAP↔custom and pickup↔delivery, selected time preservation/requote/rejection, cart price/eligibility changes. | AT, ST, OV, TV |

### Kitchen preparation and throttling

| ID | Question | Required answer detail | Candidate groups |
| --- | --- | --- | --- |
| Q036 | What is kitchen preparation time and where does it come from? | Fixed/dynamic, per item/category/order, configuration precedence, aggregation/rounding and independent formula. | KP, AT |
| Q037 | How do all four order object contexts, quantities, combo children and modifiers contribute to kitchen workload? | Separate physical projection, parent/child count, zero/nominal price and paid extra behavior; mixed-order worked example. | KP, GT, TH |
| Q038 | What overrides/extensions or busy modes affect preparation vs waiting? | Effective scope, precedence, activation/expiry, already placed orders, manual vs automatic; no double count. | KP, TH, AT |
| Q039 | What throttling strategies are supported? | Disabled, delay-only, count/value/weighted fixed buckets, rolling windows, overlapping reservations or actual alternatives. | TH, CP |
| Q040 | What are throttle thresholds and capacity accounting rules? | Units, window anchor, prospective inclusion, strict/soft threshold, monetary base, boundaries and scope. | TH, CP, DC |
| Q041 | How does full capacity affect ASAP and custom? | Reject/overflow/next slot, lead cap, calendar/horizon interaction; selected time vs preparation interval. | TH, CP, AT, ST |
| Q042 | How are capacity reservations managed concurrently? | Quote/validate/submit, release on fail/cancel/expiry, reschedule, duplicate request and exact-once policy. | TH, CP, TV, X |

### Delivery time

| ID | Question | Required answer detail | Candidate groups |
| --- | --- | --- | --- |
| Q043 | What is delivery time semantically and how is it calculated? | Pure transit vs end-to-end quote, courier overlap/residual wait, source, configuration and fallback. | DT, AT |
| Q044 | How does delivery time interact with kitchen, pickup and delivery schedules? | Customer target backward feasibility, readiness and delivery windows, closing/midnight and cutoff. | DT, ST, FT |
| Q045 | How do address, zone, mode, quote TTL and provider errors change feasibility? | Boundary, quote binding, expiry, unavailability, changed duration and revalidation; no double count. | DT, OV |

### Validation, lifecycle and auditability

| ID | Question | Required answer detail | Candidate groups |
| --- | --- | --- | --- |
| Q046 | Which validations run at build, calculate, list times, validate and submit, and in what order? | Rule ownership, fail-fast/aggregate, error shape, invalid nested context, unsupported input and side effects. | OV, TV |
| Q047 | What changes invalidate quotes and reservations between operations? | Time drift, menu availability, composition, schedule, throttle, delivery, discount and gift config; preserve/reject/requote. | OV, TV, X |
| Q048 | What order states and transitions are relevant to ordering? | Creation, acceptance, modification, cancellation, terminal transitions, retries and persisted fields; downstream only when relevant. | O, X |
| Q049 | What invariants and concurrency guarantees are promised? | No duplicate order, no partial effects, capacity/entitlement consistency, conflict policy and recovery. | O, X, TV |
| Q050 | How can tests control clock, configuration, menu fixtures, capacity and dependencies? | Available test layers, platform IDs, setup/cleanup, environment limitations and repeatability. | C, OV, TV |

### Optional deferred tracks

| ID | Question | Required answer detail | Candidate groups |
| --- | --- | --- | --- |
| Q051 | What menu publication/sync behavior must be in scope if explicitly requested? | Only record relevant discovery; do not expand replication/cache audit by default. | M, X |
| Q052 | What payment boundary invariants are necessary for order correctness? | Amount/currency consistency, no duplicate charge/order, cancellation compensation; no payment processor coverage expansion. | P |

## Example: question to local coverage

Synthetic only, not a corporate finding. Q013 could establish that a gift costs
one minor unit per reward instance and that paid extras are separate, using
approved local configuration and contract. This yields distinct obligations
for price per gift, quantity and extras, related to GP candidates. Tests must
assert exact effective amounts and totals, not just successful order creation.
If that policy is absent or contradicted, do not adopt the example.

## Deliverables and traceability

Filled questionnaire → local requirement ID → atomic partitions → specific
reference candidate IDs → existing test IDs/assertions → gaps → new tests →
execution evidence. Keep local-only requirements and unresolved reference
leads visible. The catalog is a discovery aid, never a mandatory feature list.

## Migration baseline and target architecture

| ID | Stage | Question | Required answer detail | Candidate groups |
| --- | --- | --- | --- | --- |
| Q053 | monolith_baseline | What exact monolith revision, configuration and runtime are the migration baseline? | Commit/build, API version, flags, region, store and channel variants; approved non-production environment, baseline capture date and data snapshot. | O, X, OV |
| Q054 | monolith_baseline | Which observable behaviors must be preserved, and which intentional changes are approved? | External contracts, client expectations, known defects, compatibility commitments, owner-approved exceptions with expected new behavior. | O, X, OV |
| Q055 | monolith_baseline | How can equivalent data, time and dependency responses be established for both implementations? | Deterministic clock, time zone, logical IDs, menu/config/stock snapshots, promo entitlement, capacity and provider stubs; reset/isolation strategy. | FT, AT, ST, CP, KP, DT, GF, DV |
| Q056 | monolith_baseline | Which existing tests can run through a stable business API on either target? | Test platform IDs, fixtures, assertions, adapter requirements, reusable scenario definitions, execution limits; distinguish monolith internals. | OC, OV, O, TV |
| Q057 | monolith_baseline | How are monolith observations captured without treating existing bugs as requirements? | Approved rule vs actual result, repeatability, observation evidence, defect/exception disposition; record unavailable evidence. | OV, O, X |
| Q058 | target_discovery | Which capabilities and data owners move into which services, and what are their boundary contracts? | Monolith operation to target service map; API/event version, dependency, data authority and transaction boundaries; confirm actual design. | O, X, OV |
| Q059 | target_discovery | Which operations now span transactions or asynchronous steps? | Commit points, accepted/pending/terminal semantics, message guarantees, retries, compensation, reconciliation, visibility and bounded consistency. | X, O, CP, DV, GF |
| Q060 | target_discovery | How do clients route between legacy and new paths during rollout and rollback? | If applicable, routing granularity, sticky ownership, version compatibility, in-flight orders, feature flags, rollback/replay behavior and data ownership. | X, O, OV |
| Q061 | target_discovery | What are the allowed observable differences and comparison tolerances? | Field-level exact/normalized/tolerant/ignored rules, IDs, clocks, ordering, latency and eventual-state deadlines; explicit business approval. | O, OV, TV, AT, ST |
| Q062 | target_discovery | What failures, concurrency and performance risks are introduced by the actual target design? | Dependency graph, failure modes, timeout/retry budget, message ordering/duplicates, contention, latency/load SLO and safe test environment. | X, CP, TV, O |
| Q063 | target_discovery | How will migration acceptance, monitoring and rollback be decided? | Owner-approved critical scenario set, unresolved mismatches, independent evidence, cutover metrics, thresholds, stop/rollback rules; no invented SLA. | O, X, OV |
