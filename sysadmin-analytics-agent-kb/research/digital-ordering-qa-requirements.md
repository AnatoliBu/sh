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
| FT1 | Toast wait-time calculation | [Calculating order wait time](https://doc.toasttab.com/doc/devguide/calculatingOrderWaitTime.html) |
| FT2 | Toast schedule, exceptions and cutoff modes | [Online ordering schedules](https://doc.toasttab.com/doc/devguide/apiGettingOnlineOrderingSchedules.html) |
| FT3 | Toast scheduled order timestamps | [Scheduling future orders](https://doc.toasttab.com/doc/devguide/orders_api_future_orders.html) |
| FT4 | Deliverect independent scheduling options | [Ordering slots](https://help.deliverect.com/en/articles/16596543-online-ordering-adjust-ordering-slots) |
| FT5 | Flipdish pre-order rules | [Configure pre-ordering](https://help.flipdish.com/en/articles/9585385-configure-pre-ordering) |
| FT6 | Olo lead time and capacity strategies | [Lead time vs throttling](https://olosupport.zendesk.com/hc/en-us/articles/360059275831-Lead-Time-Strategies-vs-Order-Throttling-Strategies) |
| FT7 | Olo category/quantity make time | [Estimated make time](https://olosupport.zendesk.com/hc/en-us/articles/115001590006-Estimated-Make-Time) |
| FT8 | Olo slot-based capacity | [Make time minutes per period](https://olosupport.zendesk.com/hc/en-us/articles/360039749451-Make-Time-Minutes-Per-Period-Throttling-Strategy) |
| FT9 | Olo rolling capacity | [Orders-in-progress limits](https://olosupport.zendesk.com/hc/en-us/articles/13294124769179-Orders-in-Progress-Limits-Throttling-Strategy) |
| FT10 | Olo temporary lead-time extension | [Lead time extension](https://olosupport.zendesk.com/hc/en-us/articles/360054839092-Lead-Time-Extension-Tool) |
| FT11 | Wix current slot endpoint | [Calculate slots for date](https://dev.wix.com/docs/api-reference/business-solutions/restaurants/online-orders/operations/calculate-available-time-slots-for-date) |
| FT12 | Wix current first slot per menu endpoint | [Calculate first slots per menu](https://dev.wix.com/docs/api-reference/business-solutions/restaurants/online-orders/operations/calculate-first-available-time-slots-per-menu) |
| FT13 | Uber Eats scheduled menu availability | [Scheduled orders](https://help.uber.com/merchants-and-restaurants/article/what-are-scheduled-orders?nodeId=e8995860-3492-4ab4-95a1-38879ac71449) |
| FT14 | DoorDash scheduled order dispatch | [Orders FAQ](https://developer.doordash.com/en-US/docs/marketplace/faq/order/) |
| FT15 | Olo count-based slot capacity | [Orders per window](https://olosupport.zendesk.com/hc/en-us/articles/360039750371-Orders-Per-Window-Throttling-Strategy) |
| FT16 | Uber Direct pickup and delivery windows | [Delivery windows](https://developer.uber.com/docs/deliveries/guides/delivery-window) |
| OT1 | Olo throttling strategy overview | [Official documentation](https://olosupport.zendesk.com/hc/en-us/articles/115002752386-Order-Throttling-Strategies-Overview) |
| OT2 | Olo ASAP overflow feature | [Official documentation](https://olosupport.zendesk.com/hc/en-us/articles/360051887552-ASAP-Order-Throttling) |
| OT3 | Deliverect dynamic, scheduled and order-level throttling | [Official documentation](https://help.deliverect.com/en/articles/14622721-configure-order-throttling) |
| OT4 | Toast fire-time semantics | [Official documentation](https://doc.toasttab.com/doc/platformguide/adminFiringToastOnlineOrders.html) |
| OT5 | Toast quote time strategies | [Official documentation](https://doc.toasttab.com/doc/platformguide/adminQuoteTimeStrategyOverview.html) |
| OT6 | Toast preparation and delay data definitions | [Official documentation](https://doc.toasttab.com/openapi/restaurants/tag/Data-definitions/schema/PrepTimes/) |
| OT7 | Toast order timestamp semantics | [Official documentation](https://doc.toasttab.com/doc/devguide/apiOrdersOrderObjectSummary.html) |
| OT8 | Uber Direct quote and total duration semantics | [Official documentation](https://developer.uber.com/docs/deliveries/get-started) |
| OT9 | Uber Direct time-specific delivery estimates | [Official documentation](https://developer.uber.com/docs/deliveries/direct/api/v1/post-eats-deliveries-estimates) |
| OT10 | Olo dine-in throttling exception | [Official documentation](https://olosupport.zendesk.com/hc/en-us/articles/360050334652-How-to-Enable-Dine-In) |
| OT11 | Toast preparation override in order price request | [Official documentation](https://doc.toasttab.com/openapi/orders/operation/pricesPost/) |
| OT12 | Deliverect manual busy mode | [Official documentation](https://help.deliverect.com/en/articles/7978972-use-busy-mode-to-temporarily-delay-orders-or-close-a-location) |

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

## Priority expansion — composition, fulfillment time and validation

This is the primary research focus, ahead of integration and downstream order
status coverage. Detailed IDs refine earlier M/C/O/X targets; they are not
independent requirements for a coverage-percentage denominator. Evidence class
R/F refers only to the named vendor; D is a proposed test partition. Payment
and menu synchronization are not expanded here.

### Order composition and configuration

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| OC001 | Required group present; min-1, min, max, max+1 choices per parent | R T2 | P0 |
| OC002 | Single-select group: zero/one/two distinct choices according to required mode | R T2 | P0 |
| OC003 | Repeatable option quantity vs distinct option count: verify contract independently | D T2 UE5 | P0 |
| OC004 | Parent quantity >1: modifier count per unit versus total line count | D T2 UE5 | P0 |
| OC005 | Same modifier reused under distinct groups: validate by full path | D T2 UE5 | P0 |
| OC006 | Child modifier without selected parent; wrong ancestor; missing nested required group | D T2 UE5 | P0 |
| OC007 | Nested constraints apply independently to each selected parent instance | D T2 UE5 | P0 |
| OC008 | Default included initially and explicitly removable when allowed | F T2 | P0 |
| OC009 | Removing default may violate minimum; validate final selection rather than initial defaults | D T2 | P0 |
| OC010 | Change size or variant: revalidate retained modifiers; no silent invalid option | D T2 UE5 | P0 |
| OC011 | Combo required component missing, excess component, invalid replacement or size | D UE3 UE5 | P0 |
| OC012 | Merge only equivalent lines per contract; preserve notes and modifier trees | D UE7 T5 | P0 |
| OC013 | Split/merge quantity conserves intended selected configuration | D UE7 T5 | P0 |
| OC014 | Reject foreign store/menu/group/item identity even when ID exists elsewhere | D T3 T6 | P0 |
| OC015 | Quantity zero/negative/fractional/overflow and per-product limits | D T2 S3 | P0 |
| OC016 | Open/size/sequence pricing and default option price rules | F T1 T2 | P0 |
| OC017 | Recalculate total on quantity/size/option replacement and deletion | D T2 S5 | P0 |
| OC018 | Recalculate make time on quantity/category additions and removal | D FT7 | P0 |
| OC019 | Change requested time: revalidate every existing line, not only newly added line | D FT13 DD2 | P0 |
| OC020 | Change delivery/pickup or address: revalidate available times, prices and composition | D DD2 FT11 | P0 |
| OC021 | Hidden or sold-out item/option cannot be injected directly where contract disallows | D T2 DD2 | P0 |
| OC022 | Invalid payload via direct API must not bypass business validation | D SH2 DD2 | P0 |

### Calendar, service hours and ordering policy

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| FT001 | Separate restaurant open hours from online order acceptance hours | F FT2 FT1 | P0 |
| FT002 | Separate pickup, delivery and other configured service schedules | F FT2 FT4 | P0 |
| FT003 | Weekly schedule with per-date overrides | F FT2 | P0 |
| FT004 | Fully closed day; empty schedule; unconfigured vs explicitly closed | D FT2 | P0 |
| FT005 | Special closure/holiday overrides ordinary opening | D FT2 | P0 |
| FT006 | Special extended opening; precedence when multiple overrides overlap | D FT2 | P0 |
| FT007 | Multiple daily service windows; reject or skip lunch break | D FT2 | P0 |
| FT008 | Overnight interval 18:00–02:00 belongs to correct local date | D FT1 FT2 | P0 |
| FT009 | Adjacent/overlapping windows: no duplicate time slots; gaps preserved | D FT1 FT2 | P0 |
| FT010 | Opening and closing boundaries at one clock tick before, equal and after | D FT2 | P0 |
| FT011 | Store-local time zone used rather than client or server time zone | D FT2 | P0 |
| FT012 | DST skipped hour: no nonexistent instants; repeated hour disambiguated | D FT2 | P0 |
| FT013 | Month/year rollover, leap day and weekday after midnight | D FT2 | P0 |
| FT014 | Accept-until-close vs preparation-time cutoff configuration | F FT2 | P0 |
| FT015 | Evaluate last order cutoff boundary separately from fulfillment closing | D FT2 | P0 |
| FT016 | ASAP, same-day and advance-order settings evaluated independently | F FT4 FT5 | P0 |
| FT017 | Outside-hours preordering enabled vs disabled; do not equate closed with unavailable | F FT5 | P0 |
| FT018 | Require explicit scheduled slot when configured | F FT5 | P0 |
| FT019 | Same-day cutoff may move earliest date to tomorrow | F FT5 | P0 |
| FT020 | Tomorrow closed after cutoff: search next eligible day within horizon | D FT4 FT5 | P0 |
| FT021 | Location-specific setting overrides default; isolate other locations | F FT4 FT5 | P0 |
| FT022 | Paused or exceptional unavailable period overrides base availability | D FT2 FT4 | P0 |
| FT023 | All fulfillment options unavailable: explicit empty result | D FT2 FT4 | P0 |

### ASAP calculation and preparation

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| AT001 | Toast ASAP when promised time omitted; scheduled request when present | R FT3 | P0 |
| AT002 | Mode-specific quote plus active delay | F FT1 | P0 |
| AT003 | Where allowed, before-open wait includes time until applicable service starts | R FT1 | P0 |
| AT004 | ASAP when closed: explicit reject vs next-opening quote policy | D FT1 FT5 | P0 |
| AT005 | ASAP just before close when preparation finishes after close | D FT1 FT2 | P0 |
| AT006 | Exact cutoff boundary and rounding before/after cutoff | D FT1 FT2 | P0 |
| AT007 | Preparation duration crosses a service gap: prohibit, defer or allow according to policy | D FT1 FT2 | P0 |
| AT008 | Preparation longer than entire service window; no infinite search | D FT1 FT2 | P0 |
| AT009 | Fixed quote time independent of order size | F FT6 | P0 |
| AT010 | Estimated make time derived from category and quantity | F FT7 | P0 |
| AT011 | Quantity 1, 5, 6 and large order extrapolation; equal calibration values | D FT7 | P0 |
| AT012 | Multi-category calculation uses largest category estimate plus configured/documented uplift | F FT7 | P0 |
| AT013 | Tie between categories, order of lines, repeated category and rounding | D FT7 | P0 |
| AT014 | Temporary lead-time extension affects estimates while applicable | F FT10 | P0 |
| AT015 | Extension start/end boundary; extension not leaked to other stores or dates | D FT10 | P0 |
| AT016 | Delay increase/decrease between quote and submission | D FT1 FT10 | P0 |
| AT017 | Pickup-ready vs customer delivery ETA; do not double-count transit | D FT1 FT16 | P0 |
| AT018 | ASAP result agrees with earliest feasible option under same snapshot and policy | D FT1 FT11 | P0 |
| AT019 | If no feasible immediate capacity: wait/alternate slot/reject as configured | D FT1 FT9 | P0 |
| AT020 | Estimate computed from authoritative clock; reject negative or malformed duration | D FT1 | P0 |

### Custom time, scheduled slots and availability

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| ST001 | Slot length and selection interval can be different policy concepts | F FT4 FT5 | P0 |
| ST002 | Minimum advance duration excludes too-early slots | F FT4 | P0 |
| ST003 | Maximum booking horizon by configured future days | F FT4 FT2 | P0 |
| ST004 | Past, now, min lead minus tick, exact min, min plus tick | D FT4 | P0 |
| ST005 | Max horizon minus tick, exact boundary, plus tick; calendar vs rolling semantics | D FT4 | P0 |
| ST006 | First slot grid alignment: opening-relative vs fixed clock grid per contract | D FT4 FT11 | P0 |
| ST007 | Last partial slot and exact closing; full-window vs point eligibility | D FT4 FT11 | P0 |
| ST008 | Slot start/end semantics; overlap, duplicates and stable sort | D FT4 FT11 | P0 |
| ST009 | Wix date slot list latest-first and address-dependent delivery eligibility | R FT11 | P0 |
| ST010 | First available slot calculated per menu where supported | F FT12 | P0 |
| ST011 | Menu eligibility at scheduled pickup time, not merely order creation time | R FT13 | P0 |
| ST012 | Breakfast ends before lunch begins: cart of both may have no common time | D FT13 | P0 |
| ST013 | Menu/section/item/modifier effective schedules intersect per actual local rule | D FT13 | P0 |
| ST014 | Item available now but not at selected future time; inverse case | D FT13 FT1 | P0 |
| ST015 | Item window starts/ends during preparation; fulfillment vs preparation policy | D FT13 FT1 | P0 |
| ST016 | Restaurant open but menu unavailable; menu open but restaurant closed | D FT2 FT13 | P0 |
| ST017 | Same-day later, next-day, several days ahead and outside horizon | D FT4 FT13 | P0 |
| ST018 | ASAP disabled but custom enabled, and inverse; both disabled | D FT4 FT5 | P0 |
| ST019 | First slot equals first chronological candidate from date range under same scope | D FT11 FT12 | P0 |
| ST020 | Empty date result consistent with no available slots for that date | D FT11 FT12 | P0 |
| ST021 | Change address inside/outside delivery zone; pickup unaffected unless configured | D FT11 | P0 |
| ST022 | Pickup time vs delivery time; validate ordering of windows and feasible transit | D FT16 | P0 |
| ST023 | Requested handoff, preparation/fire time and creation time distinct | D FT3 FT14 | P0 |
| ST024 | Toast future order uses promisedDate; openedDate matching is recommended for business date | R FT3 | P0 |
| ST025 | API permits/normalizes or rejects missing, contradictory or past scheduled timestamps | D FT3 | P0 |
| ST026 | Order selected in window becomes invalid after schedule change; no silent substitution | D FT4 FT13 | P0 |

### Capacity and slot contention

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| CP001 | Separate quantity-of-orders capacity from sum-of-make-time capacity | F FT8 FT15 | P0 |
| CP002 | Olo fixed 15-minute capacity bucket and per-store weekday configuration | F FT8 | P0 |
| CP003 | Capacity just below/equal/above threshold; crossing order policy explicitly verified | D FT8 | P0 |
| CP004 | Olo may admit an order that crosses threshold then close the bucket | F FT8 | P0 |
| CP005 | Full slot: ASAP rejection or next feasible time depending on configured strategy | F FT8 FT9 | P0 |
| CP006 | Scheduled request for full slot rejected; alternative may be chosen | F FT8 FT9 | P0 |
| CP007 | In-progress capacity applies over entire preparation interval | F FT9 | P0 |
| CP008 | Maximum allowed total ASAP lead time | F FT9 | P0 |
| CP009 | Scheduled and ASAP orders compete for overlapping preparation capacity | D FT9 | P0 |
| CP010 | Two concurrent checkouts for final capacity follow reservation policy | D FT8 FT9 | P0 |
| CP011 | Cancellation/expiration/failure releases reservation where promised | D FT8 FT9 | P0 |
| CP012 | Retry does not consume capacity twice; distinguish quote vs reservation | D FT8 FT9 | P0 |
| CP013 | Change quantity/custom time after quote: recalculate capacity consumption | D FT8 FT9 | P0 |
| CP014 | Next bucket full or closed; search beyond it only within allowed horizon | D FT8 FT9 | P0 |
| CP015 | Capacity reduction between quote and submit; no false successful reservation | D FT8 FT9 | P0 |

### Order validation and checkout coherence

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| OV001 | Run applicable store/cart validation and report actionable errors | R DD2 | P0 |
| OV002 | Invalid requested time produces specific time-related failure | F DD2 | P0 |
| OV003 | DoorDash revalidates stale checkout; same cart identifier retained | R DD2 | P0 |
| OV004 | Revalidate exactly at local TTL boundary; distinguish expiration and transient error | D DD2 | P0 |
| OV005 | Check selected time after menu availability changes | D DD2 FT13 | P0 |
| OV006 | Check selected time after opening/closure/override changes | D DD2 FT2 | P0 |
| OV007 | Check ASAP after time advances beyond latest order cutoff | D DD2 FT1 | P0 |
| OV008 | Check slot after concurrent capacity consumption | D DD2 FT9 | P0 |
| OV009 | Check time after cart composition or quantity changes | D DD2 FT7 | P0 |
| OV010 | Submit direct forged/custom time that never appeared in available slots | D DD2 SH2 | P0 |
| OV011 | Submit stale quote, another cart's quote or quote for different mode/store/address | D DD2 SH2 | P0 |
| OV012 | Validate all errors according to local aggregation or fail-fast policy | D DD2 SH2 | P0 |
| OV013 | Validation success is not proof of submit success after a state change | D DD2 SH2 | P0 |
| OV014 | Timeout policy fail-open/fail-closed must match local explicit contract | D DD2 | P0 |
| OV015 | Do not silently transform rejected custom time into ASAP | D DD2 FT3 | P0 |
| OV016 | ASAP time drift: recalculate or preserve quote per documented policy | D DD2 FT1 | P0 |
| OV017 | Rejected submission creates no partial order or leaked reservation | D DD2 SH2 | P0 |
| OV018 | Identical input and same effective clock/config/state yield deterministic validation | D DD2 SH2 | P0 |
| OV019 | Validate order fields against selected handoff time, not server receive time | D DD2 FT13 | P0 |
| OV020 | Returned next available option is itself valid when evaluated under same snapshot | D DD2 FT11 | P0 |

### Temporal reference model (illustrative, not a vendor algorithm)

Keep four time axes distinct:

- (t_order): customer submission/validation instant.
- (t_start): earliest feasible preparation start.
- (t_ready): pickup/handoff time at restaurant.
- (t_delivery): delivery to customer (if relevant).

Represent all instants unambiguously; resolve weekly schedules in the
restaurant's IANA time zone. Separate acceptance, preparation, pickup,
delivery and menu-eligibility calendars. Define interval inclusivity for each.

For a simple policy with no advance preparation, no gaps, no capacity delay
and a fixed 30-minute make time, readiness is preparation start + 30 minutes.
For actual systems calculate the earliest feasible candidate subject to
all applicable constraints, not simply now + lead time.

A scheduled candidate must satisfy the local acceptance policy at submission,
booking horizon, preparation feasibility, menu/fulfillment calendars, slot
grid, capacity, address and order composition constraints. A delivery promise
may also require transit time; do not add it twice if included in the quote.

### Deterministic example fixture

Synthetic policy, not a claim about a named vendor. All times local; fixed
clock; pickup only. Restaurant and fulfillment windows 10:00–14:00,
17:00–22:00. Prep must fit wholly within one window. Handoff at exactly closing
is allowed. Custom grid every 15 minutes aligned to the clock. Lead time 30
minutes, no prep before opening, same-day and future ordering allowed.
ASAP outside open hours is rejected in variant A, deferred to the next
eligible opening in variant B. For custom orders outside hours, advance
acceptance is enabled in this fixture. Unlimited capacity unless noted.

| ID | Now | Request | Expected under fixture |
| --- | --- | --- | --- |
| EX01 | 09:59 | ASAP | A reject; B 10:30 |
| EX02 | 10:00 | ASAP | 10:30 |
| EX03 | 10:01 | ASAP | 10:31; no custom grid applied to ASAP |
| EX04 | 10:01 | first custom | 10:45 |
| EX05 | 13:29 | ASAP | 13:59 |
| EX06 | 13:30 | ASAP | 14:00 |
| EX07 | 13:31 | ASAP | A reject or B 17:30 under no-fit extension below |
| EX08 | 14:00 | ASAP | A reject; B 17:30 |
| EX09 | 16:59 | ASAP | A reject; B 17:30 |
| EX10 | 17:00 | ASAP | 17:30 |
| EX11 | 21:30 | ASAP | 22:00 |
| EX12 | 21:31 | ASAP | A reject or B next eligible opening + 30 min |
| EX13 | 09:00 | custom 10:00 | reject; prep cannot start before 10:00 |
| EX14 | 09:00 | custom 10:30 | valid |
| EX15 | 12:00 | custom 15:00 | reject; gap |
| EX16 | 12:00 | custom 17:00 | reject; prep cannot start during gap |
| EX17 | 12:00 | custom 17:30 | valid |
| EX18 | 12:00 | custom 22:00 | valid |
| EX19 | 12:00 | custom 22:15 | reject |
| EX20 | 12:00 | custom 12:15 | reject; min prep not met |
| EX21 | 12:00 | custom 12:30 | valid |
| EX22 | 12:00 | custom 12:31 | reject; off-grid |
| EX23 | 12:00 | custom tomorrow 10:30 | valid if tomorrow has same hours |
| EX24 | 09:00 | custom 10:30, breakfast only until 10:15 | reject |
| EX25 | 12:00 | custom 12:30, cart grows prep to 45 min | reject on revalidation |

For EX07/EX12, the fixture additionally defines variant B to search future
windows when the current one cannot fit preparation, while A rejects. The
two variants are separate policy configurations, not nondeterministic answers.

Extend fixture variants with a closed next day, holiday override, overnight
window, timezone offset change, pickup/delivery mismatch, limited capacity,
same-day cutoff and both inclusive/exclusive closing policies. Test boundaries
with the smallest supported clock unit, not only minute examples.

### Local policy decision table before automation

| Decision | Alternatives to confirm from local requirements |
| --- | --- |
| Closed now | No ordering; preorders only; ASAP rolls forward |
| Closing | Accept until close; cutoff before close; handoff after close allowed |
| Lead time | Fixed; quantity/category based; dynamic; includes/excludes transit |
| Preparation gaps | Must be continuous; work across gaps; special prep calendar |
| Scheduled horizon | Calendar days; rolling duration; inclusive/exclusive final instant |
| Slot definition | Point; start/end window; anchored grid; arbitrary time |
| Menu timing | Handoff; prep start; entire preparation window; creation time |
| Capacity | No reservation; held quote; atomic checkout reservation; soft/hard limit |
| Time drift | Preserve quote; reprice/requote; reject; explicit customer confirmation |
| Validation | Fail-fast vs aggregate; timeout policy; quote lifetime and binding |

No local product specification was inspected; all illustrative oracles depend
on these decisions. Use an injectable clock, independent reference oracle,
and explicit snapshots of menu, schedule and capacity. Exercise read/quote,
validate and submit under identical snapshots, then change one condition.
Do not use the production time calculator as the only oracle for itself.


## Priority feature tracks — throttling, kitchen preparation and delivery time

These four tracks refine CP/AT/ST/OV rather than adding independent top-level
requirements. Keep feature applicability separate; a restaurant can enable
preparation-time calculation without throttling, and pickup does not require
a delivery duration. The final time calculator composes the enabled policies.
Vendor behaviors below are conditional examples, not local product contracts.

### Order throttling — independent capacity and admission policy

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| TH001 | Feature disabled vs enabled; strategy selection; no accidental capacity limit when disabled | F FT8 FT9 FT15 OT1 | P0 |
| TH002 | Rolling thresholds for orders, item count and monetary value; independently enabled | F OT3 | P0 |
| TH003 | Multiple active dynamic thresholds: any threshold can trigger extension in Deliverect | F OT3 | P0 |
| TH004 | Order total definition for value threshold: discounts, fees, tax, currency, refunds | D OT3 | P0 |
| TH005 | Count quantity vs line count vs modifier units; distinguish applicable definition | D OT3 | P0 |
| TH006 | Window anchor: fixed bucket vs sliding lookback vs preparation overlap; do not conflate | D FT8 FT15 OT3 | P0 |
| TH007 | Rolling boundary: event at now-window minus tick, equal, plus tick; age-out restores capacity | D OT3 | P0 |
| TH008 | Count cap N-1/N/N+1; define whether prospective order is included in check | D FT15 | P0 |
| TH009 | Weighted load cap C-1/C/C+1; hard rejection vs soft threshold crossing | D FT8 | P0 |
| TH010 | Overlap interval: start equal prior completion vs one tick earlier; capacity throughout prep | D FT9 | P0 |
| TH011 | Later scheduled reservation can block earlier ASAP even if kitchen idle now | D FT9 | P0 |
| TH012 | ASAP total lead-time cap, including wait; scheduled slot rejection when infeasible | F FT9 | P0 |
| TH013 | ASAP overflow enabled only for supported strategy; search within configured overflow | F OT2 | P0 |
| TH014 | Overflow limit boundary; multiple full buckets, service break, closed day, horizon exhaustion | D OT2 | P0 |
| TH015 | Scheduled weekday/time windows with independent prep setting; outside windows baseline | F OT3 | P0 |
| TH016 | Manual busy mode and automatic throttling independent; combined delay possible | F OT3 OT12 | P0 |
| TH017 | Override activation/expiry/cancel while quote exists; next order uses correct effective setting | D OT3 OT12 | P0 |
| TH018 | Capacity scope per restaurant, kitchen, channel and fulfillment mode; shared vs isolated pools | D FT9 OT3 | P0 |
| TH019 | Dine-in exemption when configured by platform; do not universally exempt | F OT10 | P0 |
| TH020 | Reservation lifecycle: quote/validate/submit/cancel/expire/fail/complete and exact-once release | D FT9 | P0 |
| TH021 | Atomic competition for last capacity; retries and duplicate events cannot double-count | D FT9 | P0 |
| TH022 | Custom reschedule moves reservation atomically or retains original on failure | D FT9 | P0 |
| TH023 | Changing threshold below already committed load: no unauthorized cancellation or negative capacity | D FT9 OT3 | P0 |
| TH024 | Capacity time basis: promised handoff bucket vs fire interval vs creation-time history | D FT8 FT9 | P0 |
| TH025 | If throttling is already embedded in scheduled fire time, do not add it a second time | D FT9 OT4 | P0 |
| TH026 | Strategy composition: sum/max/precedence and limits; detect conflicting simultaneous rules | D OT3 | P0 |

### Kitchen preparation time — independent workload model

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| KP001 | Separate pickup and delivery preparation configuration; distinguish quote vs pure kitchen duration | F OT5 OT6 | P0 |
| KP002 | Fixed/manual vs dynamic preparation strategy; no size effect under fixed strategy | F FT6 OT5 | P0 |
| KP003 | Olo per-category make-time calibration at one and five items; marginal increment beyond one | F FT7 | P0 |
| KP004 | Verify calibration points, interpolation, extrapolation, equal values and fractional rounding | D FT7 | P0 |
| KP005 | Olo multi-category maximum estimate plus 5% per additional category, rounded down | F FT7 | P0 |
| KP006 | Aggregation stable under line reorder and equivalent quantity split; distinguish category count | D FT7 | P0 |
| KP007 | Order-level fixed, tiered or product-specific preparation extensions | F OT3 | P0 |
| KP008 | Tier thresholds exact boundaries; multiple tiers, mixed items, variants and optional modifiers | D OT3 | P0 |
| KP009 | Removal of slow item and quantity reduction triggers correct recomputation | D OT3 FT7 | P0 |
| KP010 | Zero duration, missing category duration, invalid negative/overflow and explicit fallback | D FT7 OT5 | P0 |
| KP011 | Temporary lead-time extension: existing placed orders unchanged under Olo rules | F FT10 | P0 |
| KP012 | Scheduled Olo orders affected when handoff within extension; fire time moves earlier | F FT10 | P0 |
| KP013 | Olo make-time bucket consumes base plus extension; ASAP overflow can additionally delay | F FT10 | P0 |
| KP014 | Extension expiry boundary depends on relevant time axis (submission/handoff) | D FT10 | P0 |
| KP015 | Explicit required prep duration can override default for scheduled Toast orders | F OT11 | P0 |
| KP016 | Override permission, format, supported range, precedence and absence vs zero | D OT11 | P0 |
| KP017 | Fire immediately with adjusted prep estimate vs defer fire; distinct operational behavior | F OT4 | P0 |
| KP018 | Preserve distinction between creation, fire, preparation start, ready, promised and actual times | D OT4 OT7 | P0 |
| KP019 | Entire prep interval fits kitchen calendar if continuous prep required; advance prep configurable | D FT2 FT7 | P0 |
| KP020 | Menu availability evaluated at defined instant, independent of make-time calculation | D FT7 FT13 | P0 |
| KP021 | Long order increases workload as well as its own lead time when configured | D FT7 FT9 | P0 |
| KP022 | Same base prep under all paths: availability, cart quote, validation and order submission | D OT3 OT5 | P0 |

### Delivery time — independent fulfillment feasibility

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| DT001 | Quote establishes address deliverability, fee and estimated timing | F OT8 | P0 |
| DT002 | Distinguish pickup ETA, pure travel duration and end-to-end dropoff duration | D OT8 | P0 |
| DT003 | Courier travel to restaurant may overlap kitchen prep; only residual wait after readiness is additive | D OT8 FT16 | P0 |
| DT004 | Delivery duration source: fixed, zone/distance, provider estimate; fallback contract explicit | D OT8 | P0 |
| DT005 | Address change within zone, outside zone, boundary and different store; recalculate delivery | D OT8 OT9 | P0 |
| DT006 | Delivery estimate accepts specific ready-for-pickup timestamps; quote expiry currently 15 min in this API | F OT9 | P0 |
| DT007 | Quote TTL minus tick, equal, plus tick; binding to store/address/pickup time/order data where required | D OT9 | P0 |
| DT008 | Uber Direct pickup-ready/deadline and dropoff-ready/deadline constraints checked for applicable mode | R FT16 | P0 |
| DT009 | Window minimum duration, chronological inequalities and lead/horizon limits at exact boundaries | D FT16 | P0 |
| DT010 | Overlapping pickup/dropoff windows are not intrinsically invalid; actual trip feasibility required | D FT16 | P0 |
| DT011 | Delivery crosses restaurant closing; independently evaluate pickup, kitchen and delivery calendars | D FT16 FT2 | P0 |
| DT012 | Delivery crosses midnight/DST or service break; use elapsed duration and local calendar rules | D FT16 FT2 | P0 |
| DT013 | Scheduled delivery backward calculation: customer handoff minus transit, then prep and applicable delay | D FT16 FT10 | P0 |
| DT014 | Capacity evaluated at kitchen interval, not customer dropoff bucket unless explicitly defined | D FT16 FT9 | P0 |
| DT015 | Courier unavailable, quote timeout, no service coverage or unreachable address; explicit error/fallback | D FT16 OT8 | P0 |
| DT016 | Changed delivery estimate invalidates custom slot or changes ASAP; no silent substitution | D FT16 OT8 | P0 |
| DT017 | Switch pickup to delivery and back: remove delivery-only time exactly once | D OT8 | P0 |
| DT018 | No double-counting of delivery component when configured quote already includes it | D OT8 | P0 |
| DT019 | Delivery-only service schedule and customer selected window; early/late delivery policy | D FT16 | P0 |
| DT020 | Provider horizon shorter than restaurant booking horizon; effective intersection | D FT16 OT9 | P0 |
| DT021 | Rounding at customer slot grid: apply correct phase; do not round each component without rule | D OT8 | P0 |
| DT022 | Kitchen ready-time change propagates to delivery estimate and reservation validation | D FT16 OT8 | P0 |

### Combined time calculation and validation

| ID | Coverage target | Evidence | Priority |
| --- | --- | --- | --- |
| TV001 | Cross product ASAP/custom × pickup/delivery × throttling enabled/disabled × open/closed | D FT9 FT16 | P0 |
| TV002 | Recompute after composition grows: longer prep can cross close, consume extra capacity and invalidate time | D FT9 FT7 | P0 |
| TV003 | Valid delivery slot may map backward to impossible kitchen start; reject or find explicit alternative | D FT9 FT16 | P0 |
| TV004 | Manual extension plus automatic queue delay plus delivery: disjoint components counted once | D FT9 FT10 | P0 |
| TV005 | Scheduled order and ASAP competing for kitchen capacity when dropoff times differ | D FT9 FT16 | P0 |
| TV006 | A slot returned by availability must validate under identical clock/config/load snapshot | D FT9 FT16 | P0 |
| TV007 | Time/quote/load changes between availability, validate, submit; independently inject each change | D FT9 OT9 | P0 |
| TV008 | Quote alone does not reserve capacity unless documented; distinguish read vs commit side effects | D FT9 OT9 | P0 |
| TV009 | If custom time remains feasible after reduced duration, preserve promise unless customer requests change | D FT9 FT16 | P0 |
| TV010 | Return distinct reasons: closed, lead too short, throttle full, delivery unavailable, expired quote | D FT9 FT16 | P0 |
| TV011 | No feasible slot within horizon: explicit empty/unavailable, bounded search, no fabricated promise | D FT9 FT16 | P0 |
| TV012 | Compare time oracle against all returned timestamps and persisted order fields, not just status | D FT9 FT16 | P0 |

### Independent oracle and deterministic integration fixtures

For a simplified sequential model, define:

- K: pure kitchen preparation duration, including only configured prep extensions.
- W: wait before starting preparation due to calendar/capacity.
- D: residual time after food ready until customer handoff (delivery only).
- t_start: earliest feasible kitchen start, found from calendar and capacity.
- t_ready = t_start + K.
- t_customer = t_ready + D.

In this model W = t_start - t_order. Courier approach may happen concurrently
with preparation. A provider's end-to-end estimate must be normalized rather
than treated as pure D. If fire-delay and prep extension have different resource
effects, model each separately; do not count the same delay twice.

For custom delivery handoff H, a simple backward model computes ready = H - D
and start = ready - K, then checks that start is reachable after submission,
that the entire prep interval is eligible and that capacity is available.
When the provider supplies delivery windows or variable travel time, feasibility
must use those windows instead of assuming exact subtraction.

Synthetic fixture: store/kitchen/pickup 10:00–14:00 and 17:00–22:00; delivery
10:00–15:00 and 17:00–23:00. Prep is continuous inside one kitchen window;
handoff at closing allowed. One concurrent kitchen order, half-open prep
intervals; no hold on quote; atomic submit reservation. Base K=30 minutes,
delivery D=20 minutes, customer custom grid 15 minutes, ASAP not rounded.
Advance ordering enabled. ASAP searches later openings within a one-day
horizon; a separate max-total-ASAP-limit policy can restrict it. No prep
before order submission; no courier wait unless specified. No load unless noted.

| ID | Clock and scenario | Expected result for fixture |
| --- | --- | --- |
| TX01 | 12:00 ASAP pickup, empty kitchen | start 12:00; ready 12:30 |
| TX02 | 12:00 ASAP delivery, empty kitchen | start 12:00; ready 12:30; delivery 12:50 |
| TX03 | 12:00 ASAP delivery, existing prep 11:50–12:20 | start 12:20; ready 12:50; delivery 13:10 |
| TX04 | 12:00 custom delivery 13:00 | ready 12:40; start 12:10; valid |
| TX05 | TX04 with occupied kitchen 12:00–12:20 | reject; required start 12:10 overlaps |
| TX06 | 13:30 ASAP delivery | ready 14:00; delivered 14:20; valid |
| TX07 | 13:31 ASAP delivery | next prep 17:00; ready 17:30; delivered 17:50 |
| TX08 | 12:00 custom delivery 14:30 | ready 14:10; invalid kitchen calendar |
| TX09 | 12:00 custom delivery 14:15 | ready 13:55; start 13:25; valid |
| TX10 | TX09 with prep extension +15 | start 13:10; valid if capacity free |
| TX11 | 12:00 ASAP delivery with K=45 and load until 12:20 | ready 13:05; delivery 13:25 |
| TX12 | TX11 with maximum total ASAP lead 60 min | unavailable: 85 min exceeds limit |
| TX13 | TX04 after delivery changes to 35 min | ready 12:25; start 11:55; invalid |
| TX14 | TX04 after cart prep grows to 45 min | start 11:55; invalid |
| TX15 | 12:00 ASAP with future prep reservation 12:15–12:45 | start 12:45; ready 13:15 |
| TX16 | Two simultaneous TX01 submits, same snapshot | at most one reserves 12:00–12:30 |
| TX17 | Cancel first reservation before second submits | second can reserve 12:00–12:30 if still feasible |
| TX18 | 12:00 ASAP, provider total duration already 50 min including K | delivery 12:50; not 13:20 |
| TX19 | 12:00 ASAP, courier arrives 12:40, transit 20 min | ready 12:30; delivery 13:00 |
| TX20 | 12:00 ASAP, courier arrives 12:15, transit 20 min | ready 12:30; delivery 12:50 |

TX06 assumes independent delivery hours; another product may prohibit delivery
after restaurant closing. TX12 uses total customer lead time as the limit in
this fixture; some platforms cap only kitchen lead time. TX18 assumes the
provider estimate is feasible and already includes kitchen preparation.
TX19/TX20 introduce explicit courier readiness. All these assumptions must be
mapped to the local product before automating an expected result.

Suggested coverage reporting: separate TH, KP and DT feature applicability,
then report combined TV scenarios. Existing CP/AT/ST/OV entries remain as
parent or overlapping targets. Do not use the combined row count as the number
of independent requirements.

### Strategy-specific numerical oracle fixtures

These fixtures isolate the strategy from the combined TX cases. The numeric
configurations are synthetic; the named vendor rules are scoped to the cited
documentation, not a universal product contract.

| ID | Strategy and input | Expected |
| --- | --- | --- |
| SX01 | Fixed 20-min quote; quantity 1 then 10 | Both 20 min under fixed strategy (FT6) |
| SX02 | Olo estimated make time: one item 15 min, five 35 min; quantity 1 | 15 min (FT7) |
| SX03 | Same calibration; quantity 5 | 35 min |
| SX04 | Same calibration; quantity 12 | 70 min |
| SX05 | Olo two categories with estimates 40 and 20 min | 42 min using 5% uplift (FT7) |
| SX06 | Olo category estimate 37 min plus one category | 38 min after rounding down (FT7) |
| SX07 | Synthetic hard cap 5 orders per fixed bucket; four reservations | One more accepted; following order unavailable in bucket |
| SX08 | Synthetic hard weighted cap 60 make-minutes; consumed 45; candidate 15 | Accepted; remaining 0 |
| SX09 | Same hard weighted cap and consumed load; candidate 16 | Rejected; contrast soft crossing policy |
| SX10 | Synthetic soft crossing cap 60; consumed 45; candidate 16 | Accepted if crossing policy allows; subsequent admission blocked |
| SX11 | Synthetic rolling 15-min count cap 2; orders at 12:00 and 12:10; evaluate 12:15 | With window (now-15m, now], 12:00 ages out; one free |
| SX12 | Same rolling cap at 12:14:59 | Both counted; no free capacity |
| SX13 | Synthetic in-progress cap 2; active intervals 12:00–12:20 and 12:10–12:30; now 12:15; K=15 | Earliest prep 12:20 if no later conflicts; ready 12:35 |
| SX14 | Synthetic overflow cap 30 min; next feasible option exactly 30 min beyond baseline | Accepted if cap inclusive |
| SX15 | Same overflow cap; next feasible option 31 min beyond baseline | Unavailable as ASAP |
| SX16 | Synthetic independent dynamic extension +10 and busy delay +5, base prep 20 | 35 min if additive; assert configured composition, not universal addition |

For the soft-cap case the exact rule for an empty bucket and oversized order,
threshold comparison and load release must be specified locally. Fixed-bucket
load, rolling order history and interval reservations are different data models;
do not implement one generic counter as the independent oracle for all three.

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
