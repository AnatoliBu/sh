# Order discounts — eligibility, calculation and lifecycle

Status: derived discovery targets. Order-level amount-off discounts are a
first-class ordering feature. Item-level, gift, shipping and service-charge
discounts are included only where they interact with order-level rules.
Do not infer that a listed condition is supported by the local product.

## Verified reference leads

- [Square Order Discounts](https://developer.squareup.com/docs/orders-api/discounts):
  supports percentage and fixed discounts at order or line scope. Its published
  sequence is item percentage, order percentage, order fixed, item fixed.
  Order adjustments are apportioned to lines. A prior order discount can limit
  a later item discount. See S6.
- [Toast Working with order discounts](https://doc.toasttab.com/doc/devguide/apiDiscountingOrders.html):
  distinguishes fixed, open, BOGO and combo discounts. Fractional cents from
  percent discounts use half-even rounding; API support for open amount differs
  from open percent. See CG3.
- [Shopify Amount off discounts](https://help.shopify.com/en/manual/discounts/discount-types/percentage-fixed-amount):
  percentage and fixed order discounts exclude shipping; allocation and a
  zero-value floor are documented. Minimum purchase criteria for order-level
  discounts include two subtotal checks (before and after product discounts,
  with different inclusion rules); other order discounts do not reduce that
  qualification subtotal. Activation times depend on store time zone. See DS1.
- [Shopify Combining discounts](https://help.shopify.com/en/manual/discounts/discount-combinations):
  compatibility must be enabled on both participating discounts, subject to
  platform exceptions; product discounts precede order discounts and shipping
  discounts. See CG6.

These four official pages were opened on 2026-12-06. Exact vendor behavior is
not a local requirement. All new rows are D (derived checks). Confirm each
rule from internal contracts, configuration and product decisions. A local
implementation can legitimately differ in eligibility, ordering or rounding.

## Policy decomposition

Keep eligibility predicate, discount value, monetary allocation and
redemption lifecycle separate. A rule can qualify on a gross subtotal while
calculating a discount on a smaller eligible net base. Determine the actual
time axis, threshold inclusivity, currencies, selected object contexts and
the treatment of tax, tip, fees, modifiers and gift floors. Do not conflate
coupon/discount identity with a payment instrument or with gift entitlement.

## Candidate checks

### Order discount eligibility

| ID | Coverage target | Reference leads |
| --- | --- | --- |
| DE001 | Identify configured discount ID/code, automatic/manual mechanism, scope, active state and authorization | DS1 CG3 |
| DE002 | Fixed amount vs percentage; distinguish configured value from user-supplied open discount if supported | DS1 CG3 |
| DE003 | Minimum eligible spend before/equal/after threshold at currency precision; maximum if supported | DS1 |
| DE004 | Qualification basis gross vs net; item promotions before order discount; exclude/include other order discounts per policy | DS1 |
| DE005 | Threshold basis for regular items, combos, item gifts, combo gifts and paid modifiers; zero and nominal price | DS1 GP1 |
| DE006 | Minimum/maximum qualifying quantity; physical units vs top-level lines vs distinct products | DS1 |
| DE007 | Required products/categories/combos; excluded products, modifiers and non-discountable items | DS1 CG3 |
| DE008 | Eligibility scope differs from discountable amount scope; qualifying item need not receive discount | DS1 CG3 |
| DE009 | Restaurant, brand, market, currency, channel, fulfillment and order type restrictions | DS1 CG6 |
| DE010 | Activation/expiration boundaries using configured time zone and actual rule precision | DS1 FT2 |
| DE011 | ASAP vs custom: compare submission time, promised time or other applicable temporal axis; no assumed policy | DS1 FT13 |
| DE012 | Weekly time windows, overnight interval, holiday override and DST if supported | DS1 FT2 |
| DE013 | Customer segment, first order, loyalty status and guest vs authenticated identity if supported | DS1 |
| DE014 | Per-customer, global and per-order usage caps; boundary and repeat application | DS1 |
| DE015 | Combination of AND/OR conditions, precedence, missing attributes and empty eligibility scope | DS1 CG6 |
| DE016 | Unknown, inactive, expired, case/whitespace normalization of code as local contract defines | DS1 CG6 |
| DE017 | Automatic and code-based eligibility agree only when their rules are equivalent | DS1 CG6 |
| DE018 | Removing qualifying item, reducing quantity, changing store/mode/time or applying gift invalidates eligibility when required | DS1 DD2 |
| DE019 | Available-discount discovery versus application: offered discount must be eligible under identical context if contract promises this | DS1 CG3 |
| DE020 | Forged eligibility, discount ID from another store, arbitrary percentage or amount: server independently validates | DS1 DD2 |

### Order discount calculation and allocation

| ID | Coverage target | Reference leads |
| --- | --- | --- |
| DC001 | Percentage calculated on locally defined eligible base; zero, fractional, 100%, negative and above-max percentage | S6 CG3 |
| DC002 | Fixed discount in major/minor currency units; negative, zero, exact subtotal and exceeding subtotal | S6 DS1 |
| DC003 | Cap, reject or other documented policy when discount exceeds eligible base; no unauthorized negative payable | S6 DS1 |
| DC004 | Maximum monetary saving for percentage discount, minimum discount and threshold boundaries if supported | S6 |
| DC005 | Rounding mode and phase: half-even vs half-up, line vs aggregate; exact tie cases | CG3 S6 |
| DC006 | Order-level discount allocated to lines by documented algorithm; proportional vs equal vs other | S6 DS1 |
| DC007 | Allocation sum equals effective discount, subject to local currency rounding; deterministic residue handling | S6 DS1 |
| DC008 | Allocation on unequal lines, tiny values, quantity >1, split/merge and excluded lines | S6 DS1 |
| DC009 | No allocation beyond eligible line capacity or below applicable fiscal floor; redistribute unused amount per contract | S6 DS1 |
| DC010 | Combo parent discount vs child allocation; no double reduction in flattened representation | CG3 GP2 |
| DC011 | Item gift and combo gift at 0, minor/major unit and paid extras: discountability and floor independent of gift eligibility | GP1 GP2 CG4 |
| DC012 | Discounts on paid modifiers, upgrades and extras: include/exclude and allocation per parent | S6 CG3 |
| DC013 | Order vs item discounts and fixed vs percentage ordering; order of operations verified by noncommutative example | S6 CG6 |
| DC014 | Multiple order discounts percentage+percentage: same base additive vs sequential compounding vs exclusive | CG6 |
| DC015 | Multiple fixed discounts or fixed+percent: limits, sequence, duplicate ID and combination configuration | CG6 S6 |
| DC016 | Incompatible discounts: reject, keep existing, choose best or other configured resolution; deterministic tie | CG6 |
| DC017 | Compatibility direction: A allows B but B excludes A; automatic versus explicit priority | CG6 |
| DC018 | Pre-/post-tax discounts, inclusive/exclusive tax and mixed tax rates; verify rounding and allocation | S7 GP3 |
| DC019 | Tip base before/after order discount; fixed tip vs percentage recomputation | TP1 DS1 |
| DC020 | Delivery fee, service charge and shipping discounts separate from merchandise discount unless local contract includes them | DS1 CG6 |
| DC021 | Monetary throttling and minimum-order/free-delivery thresholds before/after discount; physical workload unaffected absent special policy | GP1 FT8 |
| DC022 | Currency conversion or mismatch, zero/two/three decimal scales, overflow and serialization precision | DS1 S6 |

### Order discount validation and lifecycle

| ID | Coverage target | Reference leads |
| --- | --- | --- |
| DV001 | Price/validate/submit under identical snapshot return coherent effective discount, base and payable | DD2 DS1 |
| DV002 | Discount becomes expired between quote and submit; reject/recompute/confirm per contract | DD2 DS1 |
| DV003 | Subtotal crosses eligibility threshold after quantity, modifier, combo or gift edit; no stale discount | DD2 DS1 |
| DV004 | Promotion configuration changes after quote: version/snapshot semantics and error cause | DD2 DS1 |
| DV005 | Applying/removing one discount changes eligibility or compatibility of another; recompute whole dependency set | DD2 CG6 |
| DV006 | Discount and gift qualification dependency; avoid circular evaluation or unstable oscillation | DS1 CG4 |
| DV007 | Same discount code applied twice or retry after ambiguous result; no duplicate reduction | DD2 DS1 |
| DV008 | Concurrent redemption of final usage slot: atomic limit or documented eventual policy | DS1 S4 |
| DV009 | Reserve/consume/release coupon on quote, validation, submit, failure, expiration and cancel per contract | DS1 S4 |
| DV010 | Persist original/effective discount, per-line allocation, IDs and calculation basis where required | S6 S7 |
| DV011 | Partial cancellation/refund: allocation retained or recalculated per contract; never refund uncharged amount | S6 S7 |
| DV012 | Invalid discount cannot create unintended order, consume entitlement or reserve capacity | DD2 DS1 |
| DV013 | Report ineligible reason and accepted/rejected promotion set; verify field-level assertions beyond HTTP status | DD2 CG6 |
| DV014 | Audit exact selected rule and monetary outputs across all four object contexts and mixed orders | DS1 CG6 |

## Independent arithmetic and decision fixtures

All monetary examples are synthetic, two decimal places. Unless otherwise
noted: no tax, tip or fees; eligible subtotal 100.00; configured fixed
discount 15.00, percentage 10%; no fiscal floor except zero; rounding
half-up at final amount. Do not use these as local expected results until
policy matches.

| ID | Scenario | Expected under stated policy |
| --- | --- | --- |
| DX01 | Minimum qualifying amount 100.00; basis 99.99 | Ineligible |
| DX02 | Same threshold, inclusive; basis 100.00 | Eligible |
| DX03 | Same threshold; basis 100.01 | Eligible |
| DX04 | 10% of 100.00 | Discount 10.00; subtotal 90.00 |
| DX05 | Fixed 15.00 on 100.00 | Discount 15.00; subtotal 85.00 |
| DX06 | 10% then 15.00 | Discount 25.00; subtotal 75.00 |
| DX07 | 15.00 then 10% of remaining 85.00 | Discount 23.50; subtotal 76.50 |
| DX08 | 10% and 20% both calculated from original base | Discount 30.00; subtotal 70.00 |
| DX09 | 10% then 20% of remaining 90.00 | Discount 28.00; subtotal 72.00 |
| DX10 | 15.00 fixed on 10.00 with cap at eligible base | Discount 10.00; subtotal 0.00 |
| DX11 | 5% of 0.50; half-even vs half-up | Discount 0.02 vs 0.03 |
| DX12 | 10.00 proportional discount on lines 30.00/70.00 | Allocations 3.00/7.00 |
| DX13 | 0.01 proportional allocation over three equal eligible lines | Sum 0.01; exactly one receives 0.01; tie-break per contract |
| DX14 | 100.00 paid subtotal + 1.00 gift excluded from discount; 10% | Discount 10.00; total 91.00 |
| DX15 | Same gift included, no gift floor; 10% | Discount 10.10; total 90.90 |
| DX16 | 100.00 subtotal; discount 10.00; tip 10% on net | Tip 9.00; total 99.00 |
| DX17 | Same but tip based on gross subtotal | Tip 10.00; total 100.00 |
| DX18 | 100.00 minimum gross vs net, cart 110.00 less item discount 15.00 | Gross-only qualifies; net-only does not |
| DX19 | Two consumers, one redemption left, strict atomic policy | At most one successful consumption |
| DX20 | Discount expires at 18:00 exclusive; quote 17:59, submit 18:00 | Revalidation rejects if submit time is controlling axis |

DX14/DX15 deliberately vary gift inclusion and price-floor assumptions. If
a nominal fiscal price must be preserved, DX15 may violate local policy.
DX13 requires explicit tie-break and allocation rules, not an assumed recipient.
DX19 and DX20 use synthetic policies, not vendor guarantees.

## High-risk combination matrix

| Dimension | Values or partitions |
| --- | --- |
| Discount | None, percentage, fixed, multiple compatible/incompatible |
| Eligibility | Valid, below/equal/above threshold, expired, wrong customer/store/channel |
| Composition | Regular item, combo, item gift, combo gift, all four, paid modifiers |
| Gift price | Zero, minor unit, major unit, extras and fiscal floor |
| Time | ASAP/custom, open/closed, promotion boundary, quote-to-submit drift |
| Money | Tax, rounding, tip, delivery/service fee, minimum order |
| Capacity | Physical unit model vs monetary threshold model |
| Lifecycle | Apply, replace, remove, validate, submit, retry, cancel |

Use pairwise where factors are independent. Explicitly test the higher-order
interactions: gift price + order discount + fiscal floor; threshold + item
discount + gift qualification; order discount + percentage tip + tax basis;
multiple discounts + allocation + partial cancellation; promo expiry + custom
time + revalidation; monetary throttling + discounted order value. Verify
the smallest layer that can prove each rule and an appropriate integration
path for persisted results.

The corporate agent should reconstruct a discount decision table from
actual policy/configuration, and compare existing assertions with these
partitions. Calculate expected results independently using integer minor
units or exact decimal arithmetic and explicit rounding. Do not use the
production pricing service as the only oracle for itself.
