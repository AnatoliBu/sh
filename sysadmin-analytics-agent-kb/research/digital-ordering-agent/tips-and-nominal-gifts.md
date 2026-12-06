# Tips and nominal-price gifts — coverage extension

Status: derived discovery targets for a corporate QA agent, not adopted
requirements. Tipping is a first-class ordering feature. Payment processing
remains out of scope except for total reconciliation, cancellation and refund
at the order boundary. A gift is a reward object, not necessarily a zero-price
line. Support both item gifts and combo gifts independently.

## Evidence and local policy

Shopify supports percentage and custom tips, calculates its suggested percentage
on subtotal before tax and shipping, and imposes platform-specific limits.
Toast distinguishes optional tipping from mandatory gratuity and service
charges and supports configured tip presets. These behaviors motivate checks,
not universal assertions. See [Shopify tips](https://help.shopify.com/en/manual/checkout-settings/tips),
[Toast service charges](https://support.toasttab.com/en/article/Compliant-Service-Charges-Overview)
and [Toast tip options](https://support.toasttab.com/en/article/Setting-Up-Troubleshooting-Tip-Options-for-Online-Ordering).

Olo supports a configured lower promotional item price instead of a free item;
Toast supports a fixed total price for eligible combo items. See
[Olo promotional pricing](https://olosupport.zendesk.com/hc/en-us/articles/46353410957083-Example-Offers-Item-Group)
and [Toast combo discounts](https://doc.toasttab.com/doc/devguide/apiDiscountingOrders.html).
These are analogues for price models, not proof of a fiscal gift-price mandate.

Fiscal restrictions are jurisdiction-, transaction- and configuration-specific.
Do not infer a universal ban on zero-price gifts or a legally mandated price
of one currency unit. Russian fiscal guidance on bonuses and secondary
guidance on promotional gifts show why zero-price treatment must be verified
locally. See [FNS bonus receipt guidance](https://www.consultant.ru/document/cons_doc_LAW_484498/)
and [fiscal operator explanation](https://platformaofd.ru/articles/kak-pravilno-provesti-po-kasse-promo-tovar-v-podarok/).
Obtain approved internal fiscal requirements, applicable jurisdiction and
effective version; distinguish tax law, receipt schema, POS restrictions and
business promotion configuration. These may impose different constraints.
Do not make legal conclusions from this catalog.

## Candidate checks

### Tips and gratuity

| ID | Coverage target | Reference leads |
| --- | --- | --- |
| TP001 | Discover feature flag and availability per store, order channel, fulfillment and payment mode | TP1 TP3 |
| TP002 | Omitted/null, explicit zero, preset percentage and custom amount; local defaults and semantics | TP1 |
| TP003 | Switch percentage to fixed or vice versa; edit/remove/reset; replace rather than accumulate | TP1 |
| TP004 | Validate negative, malformed, excessive, fractional minor-unit amounts and currency mismatch | TP1 |
| TP005 | Percentage and fixed amount limits: just below, equal, just above; simultaneous constraints | TP1 |
| TP006 | Resolve percentage base: gross/net subtotal, discounts, tax, fees, delivery and mandatory gratuity | TP1 TP2 |
| TP007 | Tip base contribution of regular item, combo, item gift, combo gift, priced modifiers and nominal gift prices | TP1 GP1 GP2 |
| TP008 | Zero eligible subtotal, gift-only or fully discounted order: permitted tip modes and division by zero | TP1 |
| TP009 | Rounding at currency precision and correct decimal/minor-unit conversion | TP1 |
| TP010 | Quantity, product, modifier, combo and gift changes: percentage recompute vs fixed tip preservation per contract | TP1 |
| TP011 | Change discount, gift price policy, tax, delivery fee or fulfillment; revalidate tip and total | TP1 |
| TP012 | Change restaurant/channel or unsupported payment mode: preserve, reject or remove tip as specified | TP1 TP3 |
| TP013 | Voluntary tip versus mandatory gratuity, service charge and delivery fee: independent accounting and no duplicate charge | TP2 |
| TP014 | Restaurant/staff tip vs courier tip; distinct recipient and allocation if supported | TP2 DD1 |
| TP015 | Builder/price/validate/submit/retrieve/receipt preserve tip type, amount, currency and recipient where applicable | TP1 DD1 |
| TP016 | Total reconciliation: tip included exactly once in payable total, with local tax treatment | TP1 |
| TP017 | Client-tampered tip percentage, amount or total; server validation and no unauthorized side effects | TP1 |
| TP018 | Stale quote after order modification or tip setting change: recompute, reject or require confirmation as specified | TP1 |
| TP019 | Retry/idempotency must not duplicate tip or alter the original accepted amount | TP1 |
| TP020 | Cancellation/partial/full refund: verify tip retention or refund and amount reconciliation at order/payment boundary only | TP1 |
| TP021 | Tip changes must not alter physical kitchen load unless explicitly configured; verify monetary throttling base separately | TP1 FT8 |
| TP022 | Tips contribution to minimum purchase, gift eligibility and promotion thresholds is an explicit policy, not assumed | TP1 CG4 |

### Nominal-price gifts and fiscal pricing

| ID | Coverage target | Reference leads |
| --- | --- | --- |
| GP001 | Discover zero-price, fixed promotional price, minimum price floor or other fiscal pricing strategies; distinguish gift identity from payable amount | GP1 GP2 CG4 |
| GP002 | Identify configuration source and scope: market, fiscal regime, currency, restaurant, channel, promotion, POS; resolve precedence and defaults | GP1 GP4 |
| GP003 | Distinguish one minor unit from one major unit (e.g. 0.01 vs 1.00 in two-decimal currency); do not hardcode cents | GP1 GP4 |
| GP004 | Apply price strategy independently to item gift and combo gift; mixed cart may contain both | GP1 GP2 |
| GP005 | Validate configured nominal amount: zero, negative, one minor unit, one major unit, amount above normal price, unsupported precision | GP1 |
| GP006 | Separate price per unit, per reward instance, per gift line and per order; quantity 1 and multiple | GP1 CG4 |
| GP007 | Combo gift nominal price at parent vs constituent allocations: distinguish total nominal price from per-child minimum | GP2 |
| GP008 | Allocate nominal combo amount to child items with different tax categories, including rounding remainder; sum agrees with parent where required | GP2 GP3 |
| GP009 | If mandatory minimum applies per fiscal line, handle total too small for every component; explicit error or permitted allocation policy | GP2 GP3 |
| GP010 | Gift base price with free/paid modifiers and paid combo upgrades; determine whether nominal price covers base or full selection | GP1 CG4 |
| GP011 | Preserve original list price, effective gift price, discount amount and reward identity; no double charge or double discount | GP1 CG4 |
| GP012 | Paid and gift copies of same underlying item or combo retain separate prices and modifier selections | GP1 CG4 |
| GP013 | Additional discounts and stacking: respect configured fiscal floor if one exists, including 100% discount | GP1 CG6 |
| GP014 | Nominal gift contributes to eligible spend, minimum order, delivery threshold and promotion calculation only as specified | GP1 CG4 |
| GP015 | Tip percentage base includes or excludes nominal gift and gift extras according to local rules | GP1 TP1 |
| GP016 | Tax base: effective price, pre-discount amount or other approved fiscal basis; tax inclusive/exclusive, zero-rated and mixed rates | GP3 GP4 GP5 |
| GP017 | Calculate tax and allocate rounding at local line/order precision; preserve payable and receipt sum invariants | GP3 GP4 |
| GP018 | Currency with zero, two or three decimal places; validate nominal unit conversion and serialization | GP1 GP4 |
| GP019 | Fiscal receipt representation: item and combo line(s), quantity, effective unit price, discount, tax; reconcile order and fiscal totals without presuming receipt schema | GP4 GP5 |
| GP020 | Market/store policy changes between quote and submit; revalidate, preserve or require confirmation according to versioned contract | GP1 GP4 |
| GP021 | Gift price missing, invalid or unavailable from configuration: explicit fallback or validation error; do not silently choose zero or one | GP1 CG4 |
| GP022 | Gift revoked or replaced after cart change: remove/recalculate nominal charge and entitlement exactly once | GP1 CG4 |
| GP023 | Changing only gift price must preserve physical workload under physical capacity policies; evaluate monetary threshold separately | GP1 FT7 FT8 |
| GP024 | Negative direct API attempts: forged zero-price gift, bypass floor, forged nominal price or wrong currency | GP1 DD2 |
| GP025 | Price/validate/submit/retrieve/receipt/payment boundary: same effective price and total under same snapshot | GP1 GP2 |
| GP026 | Cancellation and partial refund of nominal gift or combo component: local refundable amount/allocation; never assume retail price refund | GP1 GP3 |
| GP027 | Retry and duplicate submission: one nominal charge and one entitlement consumption; rejected order leaves no unauthorized effects | GP1 GP4 |

## Monetary policy decision matrix

| Dimension | Alternatives to establish |
| --- | --- |
| Gift price | Zero; fixed nominal price; minimum floor; other supported model |
| Currency unit | Minor unit vs major unit; scale and rounding |
| Gift quantity | Per physical unit, reward instance, line or order |
| Combo | Parent total vs child allocation; per-child floor where required |
| Extras | Included, separately charged or discounted |
| Tax | Pre/post-discount basis; inclusive/exclusive; item tax classes |
| Tip | None, preset percentage, custom amount; fixed/percentage recompute |
| Tip base | Eligible gross/net subtotal, tax, fee, nominal gift, modifier inclusion |
| Thresholds | Minimum purchase, promotion, free delivery, monetary throttling |
| Receipt | Line identity, quantity, price, tax, discount and total mapping |

## Synthetic arithmetic fixtures

For illustration only: currency with two decimal places; paid order subtotal
100.00, one gift with base catalog price 30.00, two gift units if indicated.
The tip is 10% of net merchandise subtotal including gift effective price,
excluding tax and delivery, rounded half-up to 0.01. Ignore taxes and fees.
This is not a vendor rule or a claim about the local product.

| ID | Scenario | Net merchandise | Tip | Payable |
| --- | --- | --- | --- | --- |
| PX01 | Free gift | 100.00 | 10.00 | 110.00 |
| PX02 | Gift at one minor unit (0.01) | 100.01 | 10.00 | 110.01 |
| PX03 | Gift at one major unit (1.00) | 101.00 | 10.10 | 111.10 |
| PX04 | Two gifts at 0.01 each | 100.02 | 10.00 | 110.02 |
| PX05 | Two gifts at 1.00 each | 102.00 | 10.20 | 112.20 |
| PX06 | Gift at 1.00 with separately priced 2.50 modifier | 103.50 | 10.35 | 113.85 |
| PX07 | Combo gift priced 0.01 total, three child items, no paid extras | 100.01 | 10.00 | 110.01 |
| PX08 | Same combo with independent configured 0.01 per child instead | 100.03 | 10.00 | 110.03 |
| PX09 | Gift at 1.00 excluded from tip base | 101.00 | 10.00 | 111.00 |
| PX10 | Gift at 1.00, fixed tip 5.00 | 101.00 | 5.00 | 106.00 |

PX07 and PX08 intentionally represent different policies, not interchangeable
outcomes. If three fiscal lines must each cost at least 0.01, a 0.01 total
cannot satisfy all three simultaneously. The local contract must define whether
the combo is a single fiscal line, the price is increased, or the request is
invalid. Do not manufacture a balancing allocation that violates the floor.

Test all four object contexts in a mixed order, with gifts at zero and positive
nominal prices where supported, and with fixed and percentage tips. Derive
threshold and rounding cases from actual local monetary policy. Include
interactions with order validation, time calculation, physical and monetary
throttling, entitlement and receipt reconciliation. Keep physical quantity
independent of monetary value; do not equate a gift with a zero-price line.
