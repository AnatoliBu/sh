# Digital Ordering — public requirements and QA coverage inventory

Checked: 2026-12-06. Status: research / candidate requirements, not an adopted product specification.

Scope: restaurant/QSR ordering, menu/catalog, cart, pricing, order lifecycle,
POS integration and distributed consistency. Payment processing is excluded
except for the boundary between checkout and order creation/cancellation.
Menu synchronization is a separate deferred track; its obligations are retained
but are not part of the default business-coverage audit. Focus expansion on
menu semantics, cart validation/pricing, and the order lifecycle.

## How to use

Each row has a stable ID, a concise normalized coverage target, a source ID
and an evidence class. A row is a coverage obligation to evaluate, not
necessarily a single test.

- **R**: documented vendor requirement or contractual behavior in the cited scope.
- **F**: documented feature or recommendation, conditional on product support.
- **D**: proposed QA obligation derived from the feature/risk, not a vendor mandate.
- **P0/P1/P2**: suggested priority within an applicable track, not a vendor priority.
- Deferred tracks are opt-in even when their internal risk priority is P0.
  Do not include them in default coverage denominators.
- Treat vendor-specific rules as examples, never as the expected result for a
  different product. Obtain the local contract before creating assertions.
- A source may document the consumer, middleware or POS side of a contract;
  ownership is part of applicability. No claim is made about internal test suites.

## Source register

| ID | Authority and scope | Primary source |
| --- | --- | --- |
| DD1 | DoorDash partner certification, menu/availability/order | [Integration requirements](https://developer.doordash.com/en-US/docs/marketplace/overview/getting_started/integration_requirements_new/) |
| DD2 | DoorDash cart validation; role-dependent obligations | [Order Cart Validation](https://developer.doordash.com/en-US/docs/marketplace/how_to/order_cart_validation/) |
| DD3 | DoorDash menu push/pull | [Menu integration](https://developer.doordash.com/en-US/docs/marketplace/how_to/menu_integration/) |
| DD4 | DoorDash rejection taxonomy | [Detailed error spec](https://developer.doordash.com/en-US/docs/marketplace/how_to/detailed_error_spec/) |
| DD5 | DoorDash channel-specific menus | [Channel-based menus](https://developer.doordash.com/en-US/docs/marketplace/how_to/support_channel_based_menus/) |
| DD6 | DoorDash partner tiers; OCV rollout | [Partner program](https://developer.doordash.com/en-US/docs/marketplace/overview/preferred_integrations/) |
| UE1 | Uber Eats partner requirements and quality targets | [Quality and performance](https://developer.uber.com/docs/eats/quality-and-performance) |
| UE2 | Uber Eats order flow | [Order integration](https://developer.uber.com/docs/eats/guides/order-integration) |
| UE3 | Uber Eats menu semantics | [Menu integration](https://developer.uber.com/docs/eats/guides/menu-integration) |
| UE4 | Uber Eats menu schema and constraints | [Upload menu](https://developer.uber.com/docs/eats/references/api/v2/put-eats-stores-storeid-menu) |
| UE5 | Uber Eats nested modifiers and menu fixtures | [Example menus](https://developer.uber.com/docs/eats/references/api/v2/example-menu-payloads) |
| UE6 | Uber Eats order changes/substitution | [Patch cart](https://developer.uber.com/docs/eats/references/api/v2/patch-eats-orders-orderid-cart) |
| UE7 | Uber Eats order payload | [Get order](https://developer.uber.com/docs/eats/references/api/v2/get-eats-order-orderid) |
| UE8 | Uber Eats event delivery | [Webhooks](https://developer.uber.com/docs/eats/guides/webhooks) |
| T1 | Toast ordering integration checklist | [Online ordering integration](https://doc.toasttab.com/doc/cookbook/apiIntegrationChecklistOrdering.html) |
| T2 | Toast menu-derived order validation (V2 guide; check V3 for new ordering integrations) | [Construct valid orders](https://doc.toasttab.com/doc/devguide/apiUsingMenusApiDataToSubmitProperlyFormedOrders_V2.html) |
| T3 | Toast item and category association | [First order](https://doc.toasttab.com/doc/devguide/apiOrdersFirstOrder.html) |
| T4 | Toast draft/cart lifecycle | [Creating orders](https://doc.toasttab.com/doc/devguide/apiCreatingOrders.html) |
| T5 | Toast selection identity and additions | [Adding items to a check](https://doc.toasttab.com/doc/devguide/apiAddingItemsToACheck.html) |
| T6 | Toast multistore identifiers | [Multi-location IDs](https://doc.toasttab.com/doc/devguide/apiUsingMultiLocationIdsInOrders.html) |
| W1 | Wolt full menu and item/option updates | [Restaurant menu guide](https://developer.wolt.com/docs/menuguide) |
| W2 | Wolt restaurant order flows | [Restaurant order guide](https://developer.wolt.com/docs/orderrestaurantguide) |
| W3 | Wolt restaurant integration scope | [Getting started](https://developer.wolt.com/docs/getting-started/restaurant) |
| W4 | Wolt order operations | [Order API](https://developer.wolt.com/docs/api/order) |
| W5 | Wolt quality target | [Performance standards](https://developer.wolt.com/docs/performancestandards) |
| W6 | Wolt certification test-case index | [Test cases](https://developer.wolt.com/docs/testcases) |
| S1 | Square catalog identity and pricing rules | [Design a catalog](https://developer.squareup.com/docs/catalog-api/design-a-catalog) |
| S2 | Square catalog historical versions | [Retrieve catalog objects](https://developer.squareup.com/docs/catalog-api/retrieve-catalog-objects) |
| S3 | Square order creation and quantities | [Create orders](https://developer.squareup.com/docs/orders-api/create-orders) |
| S4 | Square update/version/idempotency semantics | [Update orders](https://developer.squareup.com/docs/orders-api/manage-orders/update-orders) |
| S5 | Square adjustments and order structure | [Order price adjustments](https://developer.squareup.com/docs/orders-api/price-adjustments) |
| S6 | Square discount calculation order | [Order discounts](https://developer.squareup.com/docs/orders-api/discounts) |
| S7 | Square tax scope | [Order taxes](https://developer.squareup.com/docs/orders-api/taxes) |
| S8 | Square fulfillment and inventory | [Orders API](https://developer.squareup.com/docs/orders-api/what-it-does) |
| SH1 | Shopify cart operations and price context | [Manage a cart](https://shopify.dev/docs/storefronts/headless/building-with-the-storefront-api/cart/manage) |
| SH2 | Shopify server-side validation | [Checkout validation](https://shopify.dev/docs/apps/build/checkout/cart-checkout-validation) |
| SH3 | Shopify structured warning semantics | [CartWarning](https://shopify.dev/docs/api/storefront/latest/objects/cartwarning) |
| SH4 | Shopify cart line updates | [cartLinesUpdate, 2026-07](https://shopify.dev/docs/api/storefront/2026-07/mutations/cartLinesUpdate) |
| SH5 | Shopify bundle/line transforms | [Cart transform](https://shopify.dev/docs/api/functions/latest/cart-transform) |
| SH6 | Shopify estimated total fields | [CartCost, 2026-07](https://shopify.dev/docs/api/storefront/2026-07/objects/CartCost) |
| G1 | Grab official SDK, API surface only | [GrabFood Java SDK](https://github.com/grab/grabfood-api-sdk-java) |
| O1 | Olo official integration capability overview, not full contract | [OloCloud](https://olosupport.zendesk.com/hc/en-us/articles/115005674526-What-is-OloCloud) |

Official developer contracts are primary evidence of their own platforms.
Vendor SDK operation names demonstrate supported surfaces but not complete
business semantics. Olo and Grab remain lower-detail leads.

## Menu and catalog — business semantics

Publication and replication obligations are in the deferred track below.
Keep effective availability, channel-specific selection, pricing and modifier
constraints in scope regardless of how menu data reaches the ordering service.

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| M009 | Category membership required for customer visibility | R W1 | P0 |
| M010 | Item belongs to the requested group when submitted | R T3 | P0 |
| M011 | Map store-specific and multi-location identities | F T6, UE3 | P0 |
| M012 | Unique stable IDs for items and options; collision handling | F W1; D collision | P0 |
| M013 | Resolve variant and its catalog references | F S1, S3 | P0 |
| M014 | Historical catalog version resolves original item data | F S2 | P0 |
| M015 | Regular opening schedule | R DD1 | P0 |
| M016 | Exceptional/holiday schedule overrides regular schedule | R DD1 | P0 |
| M018 | Restricted-product flag propagated | R DD1 | P1 |
| M019 | Nutritional information and dietary labels | F DD1 | P2 |
| M020 | Separate pickup and delivery price | R DD1 | P0 |
| M021 | Channel-specific menu selection when supported | F DD5, UE4 | P0 |
| M022 | Temporary item availability change, distinct from permanent deletion | R DD1, W1 | P0 |
| M023 | Temporary option availability change | R DD1, W1 | P0 |
| M024 | Temporarily disable and restore ordering at a store | R DD1, UE1 | P0 |
| M026 | Stock check at submission, not merely at menu load | R T1 | P0 |
| M029 | Shared option group referenced by several items | F W1 | P1 |
| M030 | Invalid or cyclic hierarchy cannot hang traversal | F T1; D test | P0 |
| M031 | Menu minimum modifier selections | R T2, UE4 | P0 |
| M032 | Menu maximum modifier selections | R T2, UE4 | P0 |
| M033 | Required modifier group cannot be omitted | R T2 | P0 |
| M034 | Single-select group disallows multiple distinct selections | R T2 | P0 |
| M035 | Default modifier preselection and customer removal | F T2 | P0 |
| M036 | Nested modifiers preserve parent association and constraints | F UE5, T1 | P0 |
| M037 | Vendor nesting depth: test documented boundary and boundary+1 | D UE5, T1 | P1 |
| M038 | Pre-modifiers such as extra/no/on-side | F T1 | P1 |
| M039 | Fixed bundle components distinguished from selectable options | F UE3 | P1 |
| M040 | Correctly advertise instruction support at item/order level | R UE1 | P0 |
| M041 | Menu tax category and applicable store tax area | R UE1 | P0 |
| M042 | Preserve visibility and price rules per store/channel | D W1, DD5 | P0 |

## Cart and checkout

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| C001 | Create/read cart with variant, quantity and attributes | F SH1, T4 | P0 |
| C002 | Add/update/remove distinct line items | F SH1, SH4, S4 | P0 |
| C003 | Stable line identity for repeated product variants | F UE7, SH4; D collision | P0 |
| C004 | Guest and authenticated cart identity/preference handling | F SH1 | P1 |
| C005 | Cart identifier including required secret; reject unauthorized access | R SH1; D negative | P0 |
| C006 | Server-side checkout rules cannot be bypassed via direct API | R SH2 | P0 |
| C007 | Item availability against authoritative menu at checkout | R DD2, T1 | P0 |
| C008 | Store acceptance/availability at checkout | R DD2 (direct POS) | P0 |
| C009 | Identify invalid cart lines in error payload | R DD2 | P0 |
| C010 | POS validation beyond middleware cache when applicable | F DD2 | P0 |
| C011 | Every integrated order traverses OCV once OCV is implemented | R DD2 | P0 |
| C012 | Price mismatch validation if POS would reject | F DD2 | P0 |
| C013 | Modifier mismatch validation if POS would reject | F DD2 | P0 |
| C014 | Validation timeout and POS unavailability | F DD2, DD4 | P0 |
| C015 | Temporary closure, capacity throttling, ordering disabled | F DD2 | P0 |
| C016 | Invalid delivery address or unavailable fulfillment slot | F DD2 | P0 |
| C017 | Expired validation / stale selected fulfillment time | F DD2; D expiration boundary | P0 |
| C018 | Quantity constraints: zero, negative, min/max and integer/fractional policy | D UE4, S3 | P0 |
| C019 | Wrong item, category, modifier group or option relationship | D T3, UE6 | P0 |
| C020 | Validate nested constraints recursively per selected parent | D UE5, T2 | P0 |
| C021 | Same product with different modifiers or notes: preserve distinct configurations | D UE7, T1 | P0 |
| C022 | Default option removal is not silently reverted | D T2 | P1 |
| C023 | Update cart item after menu availability changes | D DD2, T1 | P0 |
| C024 | Cart price may be estimated; final price can differ | F SH1, SH6 | P0 |
| C025 | Country/customer price context and delivery address alignment | F SH1 | P1 |
| C026 | Base/size/menu-specific pricing | F T1 | P0 |
| C027 | Time-dependent pricing and boundary transitions | F T1; D boundaries | P1 |
| C028 | Modifier sequence pricing and size-dependent pricing | F T1 | P1 |
| C029 | Open-priced item requires supplied price in supported flow | R T2 | P1 |
| C030 | Non-discountable item excluded from discount | R T2 | P0 |
| C031 | Item-level and order-level adjustment scope | F S5, S7 | P0 |
| C032 | Fixed/percentage discount interaction and application sequence | F S6; D combination | P0 |
| C033 | Tax scope and taxable fee inclusion per local policy | F S5, S7 | P0 |
| C034 | Fees and service charges included in totals | F S5, T1 | P0 |
| C035 | Multiple promotion funding/stacking metadata and totals | R DD1 | P0 |
| C036 | Invalid, expired or ineligible promotions; quantity/spend thresholds | F SH3 | P0 |
| C037 | Customer and global promotion usage limits | F SH3 | P0 |
| C038 | Product unavailable in buyer location or insufficient stock | F SH3 | P0 |
| C039 | Nonblocking warnings distinct from blocking validation failures | F SH3 | P0 |
| C040 | Warnings contain target identity for corrective action | F SH3 | P1 |
| C041 | Bundle expansion/merge preserves intended pricing and components | F SH5; D invariant | P1 |
| C042 | Server recomputes or protects authoritative totals from client tampering | D SH2, S4 | P0 |
| C043 | Item/order notes, allergens and disposable packaging selections | F UE1, T1 | P1 |
| C044 | Cross-store/channel switch revalidates existing selections | D DD5, DD2 | P0 |
| C045 | Empty cart cannot create a normal order unless explicitly allowed | D T4 | P0 |
| C046 | Price/discount/tax rounding and allocation residuals | D S5, S6, S7 | P0 |
| C047 | Mutation warnings and resulting cart state are inspected, not only HTTP status | D SH3, SH4 | P0 |
| C048 | Parallel mutations and checkout against a changing cart | D SH4, S4 | P0 |
| C049 | Cart-level validation against fresh stock, not stale snapshot only | D DD2, W1 | P0 |
| C050 | Checkout URL refers to intended cart and buyer context | F SH1; D isolation | P1 |

## Orders and fulfillment

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| O001 | Submit order from draft cart, retrieve resulting order | F T4, S3 | P0 |
| O002 | Receive and confirm order end-to-end | R DD1, UE2 | P0 |
| O003 | Explicitly reject incoming order with structured reason | R DD1, UE1 | P0 |
| O004 | Acknowledge webhook receipt independently of business acceptance | R UE2 | P0 |
| O005 | Handle order failure events | R UE1 | P0 |
| O006 | External cancellation updates merchant order | R DD1 | P0 |
| O007 | Merchant cancellation updates external order | R DD1 | P0 |
| O008 | Readiness signal is delivered downstream | R DD1 | P0 |
| O009 | Order source/channel survives downstream propagation | R DD1 | P1 |
| O010 | Merchant tip value preserved | R DD1 | P1 |
| O011 | Item and order special instructions relayed or rejection if unsupported | R UE1 | P0 |
| O012 | Separate pickup, instant delivery, merchant delivery flows | F W2 | P0 |
| O013 | Scheduled order confirmation differs from production acceptance | R W2 | P0 |
| O014 | Pickup completion tracked for takeaway | R W3 | P0 |
| O015 | Rejection only in allowed pre-acceptance state | R W3 | P0 |
| O016 | Courier and delivery status operations according to fulfillment type | F W4 | P1 |
| O017 | Different delivery modes enforce their required fields | R T1 | P0 |
| O018 | Dine-in table identification | R T1 | P1 |
| O019 | Curbside transport details | R T1 | P1 |
| O020 | Fulfillment scheduling uses store policy/horizon | F T1, W2 | P0 |
| O021 | Future-order promised/opened timestamps meet vendor contract | R T1 | P0 |
| O022 | Daylight-saving, time zone and midnight scheduling | F T1; D boundary | P0 |
| O023 | POS accepting a request is not proof of restaurant open status | R T1 | P0 |
| O024 | Explicit merchant preparation time update | R UE1 | P1 |
| O025 | Cancellation/failure reason differentiates unavailable item, mismatch and outage | F DD4 | P0 |
| O026 | Substitution item exists and is available | R UE6 | P1 |
| O027 | Substitute quantity and instance ID valid | R UE6 | P1 |
| O028 | Substitute aggregate price respects permitted ceiling | R UE6 (vendor-specific) | P1 |
| O029 | Substitute obeys buyer preferences | R UE6 | P1 |
| O030 | Replacement modifiers valid for replacement item | R UE6 | P1 |
| O031 | Partial availability reduces quantity through supported flow | F UE6 | P1 |
| O032 | Repeated modifications only while allowed in lifecycle | F UE6; D late mutation | P1 |
| O033 | Modifier-only edit preserves rest of item during replacement | R UE6 | P1 |
| O034 | Order-level version prevents overwriting concurrent updates | R S4 | P0 |
| O035 | New mutation uses new idempotency key | R S4 | P0 |
| O036 | Retried same logical creation does not create duplicate business order | D S3, S4 | P0 |
| O037 | Sparse updates preserve fields not requested for modification | R S4 | P0 |
| O038 | Explicit clear/remove differs from omission | R S4 | P0 |
| O039 | Calculated/read-only fields cannot be overridden | R S4 | P0 |
| O040 | Successful HTTP response may not mean effective state change | R S4 | P0 |
| O041 | Reject duplicate selection external IDs where required | R T5 | P0 |
| O042 | Add items to existing check where supported | F T5 | P1 |
| O043 | Inventory side effect at documented completion stage | F S8 | P0 |
| O044 | Retrieve order using correct store and catalog version | F S2, S8; D isolation | P0 |
| O045 | Order snapshot stable after later catalog changes where contract requires | D S2 | P0 |
| O046 | Verify complete order data: nested selections, prices, notes and quantities | D UE7, S3 | P0 |
| O047 | Unknown response properties and JSON field order tolerated | R UE1 | P1 |
| O048 | Order acceptance deadline and automatic rejection | R W5 | P0 |
| O049 | Measure injection success against vendor's applicable target | R UE1 | P1 |
| O050 | Invalid order must not leave partially created downstream state | D DD4, UE2 | P0 |
| O051 | Self-delivery and courier delivery do not use the wrong state flow | D W2, W4 | P0 |
| O052 | Cancellation races with acceptance/readiness/fulfillment | D DD1, W2 | P0 |
| O053 | Retry after ambiguous timeout resolves original outcome | D S4, UE2 | P0 |
| O054 | Prevent invalid transitions and repeated terminal-state effects | D W2, S4 | P0 |
| O055 | Check order edits and removal against actual state, not only acknowledgement | D S4, UE6 | P0 |

## Cross-service risks (derived, not vendor requirements)

These are additional system properties to confirm against local architecture.
The cited sources motivate the risk; they do not specify a database/cache/broker
implementation or an exact consistency guarantee.

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| X010 | Store or tenant scope enforced in menu/cart/order lookup and update | D UE3, T6, SH1 | P0 |
| X011 | Lost order webhook recovered through documented reconciliation path | D UE8, W4 | P0 |
| X012 | Duplicate order event does not create duplicate order or kitchen ticket | D UE2, S4 | P0 |
| X013 | Out-of-order order events cannot regress terminal state | D W2, UE8 | P0 |
| X014 | Consumer failure after commit but before acknowledgement | D UE8, S4 | P0 |
| X015 | Order persistence failure after downstream acceptance; reconcile ambiguity | D UE2, S4 | P0 |
| X016 | Retry policy distinguishes transient from permanent business rejection | D DD4, UE2 | P0 |
| X017 | Retry exhaustion observable and recoverable by defined process | D DD4, UE8 | P1 |
| X018 | Last-stock item contested by concurrent customers | D DD2, T1 | P0 |
| X019 | Checkout vs price/stock/revision/slot change; enforce documented snapshot or revalidation policy | D DD2, SH1, S2 | P0 |
| X020 | Concurrent coupon limit consumption respects permitted count | D SH3 | P0 |
| X021 | Invalid nested structures and large/deep payloads fail safely | D T1, UE5 | P1 |
| X022 | Correlation across menu publication, cart validation and order injection | D DD1, DD2 | P1 |
| X024 | Replaying an event with same ID but changed content follows defined conflict policy | D S4, UE8 | P0 |
| X025 | API evolution preserves old consumers or versioned compatibility | D UE1 | P1 |

## Deferred track — menu synchronization and replication

Keep this track separate from functional menu/cart/order coverage. Do not
expand it by default. Original IDs and within-track risk priorities are
preserved for future traceability. This includes publication, push/pull,
propagation, cache/revision coherence and synchronization recovery; it does not
exclude checkout revalidation or tests of effective menu business rules.

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| M001 | Initial publication of a complete menu; verify downstream representation | R DD1, W1 | P0 |
| M002 | Update published item content without losing unaffected entries | R DD1; D preservation | P0 |
| M003 | Full replacement semantics, including removal of omitted objects | R W1, UE4 | P0 |
| M004 | Pull initial and refreshed menu | R DD1 | P0 |
| M005 | Async publication result and actionable rejection details | R DD1 | P0 |
| M006 | Track menu synchronization status independently of submission | F G1 | P1 |
| M007 | Remove and restore item/option through configured mechanism | R DD1 | P0 |
| M008 | Disable and re-enable whole menu | R DD1 | P0 |
| M017 | Item image update reaches display; allow documented processing delay | R DD1; F UE3 | P2 |
| M025 | Polling reconciles missed availability events | R DD1; F T1 | P0 |
| M027 | Update price independently of full menu | R W1 | P0 |
| M028 | Apply option price changes independently | R W1 | P0 |
| M043 | Real-time updates and daily refresh capability | R DD1 | P1 |
| M044 | Configuration removal detected by integration | F T1 | P1 |
| M045 | Stale menu data is detected and refreshed | F T1, W1 | P0 |
| X001 | Published menu revision corresponds to coherent payload | D W1, S2 | P0 |
| X002 | Reader sees complete previous or complete new menu, not mixed revision, if atomic publication promised | D W1 | P0 |
| X003 | Late old menu update cannot roll back newer committed state | D W1, S4 | P0 |
| X004 | Concurrent item patch and full-menu publish resolve according to conflict policy | D W1, DD3 | P0 |
| X005 | Menu update success but lost invalidation; recovery by reconciliation | D DD1, T1 | P0 |
| X006 | Revision/payload cache mismatch and cache rebuild after source recovery | D W1, S2 | P0 |
| X007 | Duplicate menu/stock events cause no extra side effects | D DD1, W1 | P0 |
| X008 | Out-of-order stock events converge to intended current state | D DD1, W1 | P0 |
| X009 | Failed publication does not replace last valid published menu | D DD1 | P0 |
| X023 | Cross-channel stale data and refresh delay bounded by local SLO | D DD5, W1 | P1 |

## Minimal payment boundary

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| P001 | Amount passed to payment matches authoritative checkout amount and currency | R T1; D currency comparison | P0 |
| P002 | Rejected checkout does not accidentally produce an order/payment side effect | D DD2, SH2 | P0 |
| P003 | Retry of order/payment handoff cannot duplicate the business transaction | D S4 | P0 |
| P004 | Cancellation invokes the locally required compensation or refund flow at most once | D DD1, W4 | P0 |
| P005 | Payment outcome and order state reconcile after ambiguous response | D S8, UE2 | P0 |

No card security, processor-specific authorization/capture permutations,
3DS, settlement, chargebacks or full refund matrix in this inventory.

## Test design — local adaptation

Do not use the number of rows as a percentage of tested requirements.
A single row may need dozens of partitions; one test may cover several rows.
Report main functional scope, deferred menu synchronization and minimal payment
boundary separately. Do not count deferred rows as missing business coverage.

| Technique | Useful coverage dimensions |
| --- | --- |
| Equivalence classes and boundaries | quantity, min/max selections, nesting, pricing precision, opening/slot times, promo usage |
| Decision tables | item availability x store x channel x schedule; required/default/repeatable modifiers; promotion eligibility and stacking |
| State transition | all legal transitions, illegal transitions, terminal replays, timeout and cancellation races |
| Combinatorial | menu type x fulfillment x item type x modifiers x price model x promotion x region |
| Property/invariant tests | price allocation, quantity conservation where applicable, snapshot consistency, ID isolation |
| Contract tests | required/optional fields, enum evolution, error code and correlation, schema/version mismatch |
| Fault injection | delayed/duplicate/reordered events, cache misses, downstream timeout, ambiguous commit and retry |

Suggested evidence fields for local audit:
`requirement_id, applicability, local_contract_ref, expected_result,
test_id, test_layer, test_data, oracle, execution_evidence, status, gap_owner`.

Use statuses `unknown / not_applicable / applicable_uncovered /
partially_covered / covered / disputed`. Initial status is unknown.
Suggested priorities are risk-based proposals and must be adjusted locally.

Important vendor distinctions:

- Toast's order API leaves several rules to the client integration; a successful
  order submission is therefore not sufficient proof of a valid menu/cart.
- DoorDash OCV requirements depend on the integration role; downstream POS
  checks are not universally mandatory for middleware. The partner program
  identifies OCV as a new 2027 requirement at relevant tiers; do not backdate it.
- Uber and Toast use different nested modifier support thresholds; use the
  current contract for the relevant channel instead of one universal depth.
- Wolt full replacement and asynchronous processing are explicit, not a
  universal requirement for incremental menu APIs.
- Shopify cart estimates may change at checkout; do not enforce equality
  without checking context and the final-price contract.
- Square's update semantics are a useful reference for conflict and retry
  testing, not a requirement to use the same HTTP statuses or version counter.

## Coverage limits and follow-up sources

- Wolt publishes a restaurant solution-scope spreadsheet via W6, but the
  linked XLSX was inaccessible through the retrieval tool; individual
  certification rows from that workbook are not claimed here.
- Grab SDK and OloCloud establish capabilities only. Full partner
  certification requirements and contract restrictions were not retrieved.
- No verified internal test suite or measured coverage percentage is available
  from the vendors. Private product contracts take precedence.
- Delivery Hero, Deliveroo and other QSR-specific platforms remain open
  research targets for additional public contracts.
- This is a staging research artifact. No installable skill or generated
  plugin is modified; promotion into the Java QA domain requires applicability
  review and the repository's normal validation/build gates.
