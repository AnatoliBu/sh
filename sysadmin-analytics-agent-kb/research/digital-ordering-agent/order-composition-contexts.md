# Order composition object contexts

Status: candidate test design. Generic object vocabulary, not a disclosure of
internal DTOs or a confirmed contract. The four contexts are distinct even if
all ultimately reference the same menu item. Confirm exact schema, ownership,
cardinalities, discriminator, supported operations and gift mechanism locally.
No gift mechanism or pricing rule is assumed to be implemented.

## Conceptual graph

```text
Order / Cart
  regular item       -> MenuItem -> modifiers
  combo              -> item references -> MenuItem -> modifiers
  item gift          -> MenuItem -> modifiers (where supported)
  combo gift         -> combo reference -> item references -> MenuItem
                                               -> modifiers (where supported)
```

Do not assume gift objects are mere price flags, that combo embeds a copied
item rather than a reference, or that modifiers are allowed on every gift.
Discover definition identity versus selection/instance identity, component
slot, quantity, reward reference and selected modifier path. Use the local
contract to determine how defaults, replacements and expansion work.

## External reference distinctions

- [CG1: Toast customizable combo](https://support.toasttab.com/en/article/How-do-I-create-a-customizable-item-bundle-that-guests-can-order-online): models required meal choices as modifier groups with min=max=1. This is a useful contrast, not evidence that every combo is a modifier group.
- [CG2: Toast modifiers](https://dev.toasttab.com/doc/devguide/apiSpecifyingModifiersAndInstructions.html): documents parent/child quantity constraints; investigate local repeated and nested selections.
- [CG3: Toast discounts](https://doc.toasttab.com/doc/devguide/apiDiscountingOrders.html): BOGO and combo discounts require qualifying selections; order API can reject invalid qualification.
- [CG4: Olo free item offer](https://olosupport.zendesk.com/hc/en-us/articles/46337669299867-Free-Item-Offer): supports basket/item qualification, minimum purchase and a modifier-discount exclusion option. Zero base price need not mean free extras.
- [CG5: Shopify Buy X get Y](https://help.shopify.com/en/manual/discounts/discount-types/buy-x-get-y): the reward item is not automatically added; do not assume automatic insertion locally.
- [CG6: Shopify combining discounts](https://help.shopify.com/en/manual/discounts/discount-combinations): combination behavior depends on promotion configuration and plan.

Checked 2026-12-06 using official public search results. These sources motivate
candidate checks but do not establish a dedicated gift-combo schema or any
local rules. All new rows use evidence class D (derived discovery targets).

## Candidate checks

### Object graph and identity

| ID | Coverage target | Reference leads |
| --- | --- | --- |
| OG001 | Discover separate regular item, combo, item gift and combo gift object schemas and their references | CG1 CG2 T3 |
| OG002 | Validate item ID, combo ID, gift identity and reference context independently; do not conflate equal IDs across namespaces | CG1 T3 |
| OG003 | Resolve combo component item references; missing, foreign, inactive or wrong-type references | CG1 T3 |
| OG004 | Same underlying item standalone and in several combos: independent selected modifier state | CG1 CG2 |
| OG005 | Same item repeated inside one combo: distinguish component position and instance identity | CG1 CG2 |
| OG006 | Paid and gift instances of same item coexist without losing entitlement, pricing or modifier context | CG1 CG4 |
| OG007 | Paid combo and gifted instance of same combo coexist without cross-instance edits | CG1 CG4 |
| OG008 | Round-trip all four shapes through builder, pricing, validation, submission and persisted retrieval | CG1 CG2 |
| OG009 | Reject unsupported graph shapes: nested combos, cycles or gift-in-gift only according to local schema | CG1 CG2 |
| OG010 | Wrong discriminator, missing mandatory fields, null/empty list and incompatible fields per object type | CG1 CG2 |

### Modifier and combo composition

| ID | Coverage target | Reference leads |
| --- | --- | --- |
| MC001 | Required, optional, min/max and default modifiers for regular item vs item gift | CG2 T2 |
| MC002 | Same modifier checks for every item reference in paid combo and combo gift | CG1 CG2 T2 |
| MC003 | Required combo component slot, optional slot, min/max selection and alternative item eligibility | CG1 T2 |
| MC004 | Selected combo variant determines permissible item choices and modifier groups | CG1 CG2 |
| MC005 | Combo quantity >1: per-instance vs shared component configuration and quantity multiplication | CG1 CG2 |
| MC006 | Modifier cardinality per unit vs aggregate quantity, repeated modifier and nested parent association | CG2 T2 |
| MC007 | Same child item in two slots with different modifiers; no unintended collapse | CG1 CG2 |
| MC008 | Replacing component revalidates modifier selections; rejected edit preserves prior configuration if promised | CG1 CG2 |
| MC009 | Removing required component or required modifier rejects invalid final object | CG1 CG2 |
| MC010 | All item contexts: unknown option, option from wrong item/group, unavailable option and nested constraint | CG1 CG2 |
| MC011 | Mixed cart edit, split/merge, quantity changes and deletion preserve object kind and parent association | CG1 CG2 |
| MC012 | One invalid component among many: error points to relevant object and path when supported | CG1 CG2 |

### Gift eligibility, price and lifecycle

| ID | Coverage target | Reference leads |
| --- | --- | --- |
| GF001 | Discover regular gift vs combo gift entitlement source: explicit selection, automatic insertion, coupon, loyalty or other supported rule | CG3 CG4 CG5 |
| GF002 | Eligible and ineligible item gift or combo gift references; wrong reward type and spoofed gift status | CG3 CG4 |
| GF003 | Trigger threshold before/equal/after by quantity or eligible spend; define qualifying subtotal | CG3 CG4 CG5 |
| GF004 | Gift quantity and redemption limit; duplicate entitlement and simultaneous redemption policy | CG3 CG4 CG5 |
| GF005 | Adding/removing qualifying purchase recalculates gift eligibility according to contract | CG4 CG5 |
| GF006 | Expiry, customer/location/channel restrictions and selected fulfillment time vs redemption time | CG4 CG5 |
| GF007 | Free base item with priced required/optional modifier: base-only waiver vs total waiver | CG4 CG2 |
| GF008 | Gift combo base price vs component upgrades, extra modifiers and surcharges; independently verify policy | CG1 CG4 |
| GF009 | Gift item also purchased normally: correct eligible quantity allocation, not all instances free | CG3 CG4 |
| GF010 | Paid combo plus gifted combo: allocation and promotion stacking; avoid double discount | CG3 CG4 CG6 |
| GF011 | Gift-only order, multiple distinct gifts, item gift plus combo gift: eligibility and minimum order policy | CG3 CG4 CG6 |
| GF012 | Server rejects forged gift amount, wrong reference, missing entitlement or replay according to contract | CG3 CG4 |
| GF013 | Removing or replacing gift item/child invalidates entitlement or preserves it according to allowed choice set | CG3 CG4 |
| GF014 | Gift tax, rounding, subtotal, fees and minimum spend derived from local monetary policy | CG3 CG4 |
| GF015 | Checkout revalidates gift eligibility after price, composition, schedule or promotion changes | CG3 CG4 |
| GF016 | Failed submit, cancel, retry and reschedule do not consume or release entitlement more than intended | CG3 CG4 |

### Composition × time, capacity and validation

| ID | Coverage target | Reference leads |
| --- | --- | --- |
| GT001 | Discover whether regular/gift items and combo children contribute equally to kitchen preparation workload | CG1 CG4 FT7 |
| GT002 | Discover throttle units: top-level lines, combo units, physical item count, modifier count, paid amount or prep minutes | CG1 CG4 FT8 |
| GT003 | Zero-priced item gift and combo gift can occupy production capacity; confirm applicable local rule | CG1 CG4 FT9 |
| GT004 | Combo parent and child workload aggregation: no double count or accidental omission | CG1 FT7 |
| GT005 | Component replacement or modifier change affects preparation duration only if local model says so | CG1 CG2 FT7 |
| GT006 | Each applicable child and modifier available at selected time; conflicting schedules inside combo/gift | CG1 CG4 FT13 |
| GT007 | Item gift or combo gift available now but unavailable at custom time, and inverse | CG1 CG4 FT13 |
| GT008 | Adding gift near closing/cutoff may invalidate earlier ASAP/custom quote through longer preparation | CG1 CG4 FT2 |
| GT009 | Adding gift or combo changes capacity/overflow outcome; removing it recomputes where applicable | CG1 CG4 FT9 |
| GT010 | Gift/combos influence delivery eligibility or duration only where local size, category or provider rule applies | CG1 CG4 FT16 |
| GT011 | Mixed cart of all four types with one invalid nested object; validate exact error and side effects | CG1 CG4 DD2 |
| GT012 | Availability/quote/validate/submit use equivalent object graph and policy under same snapshot | CG1 CG4 DD2 |
| GT013 | Change fulfillment mode, address or time: revalidate paid and gift object contexts | CG1 CG4 DD2 |
| GT014 | Quote-to-submit mutation of gift eligibility, combo child availability or workload; check stale quote policy | CG1 CG4 DD2 |
| GT015 | Two mixed orders competing for capacity: count actual configured workload and reserve/release once | CG1 CG4 FT9 |

## Minimal high-value matrix

Construct fixtures using the same underlying item A (with required group R
and optional priced modifier M) as a standalone line, in a combo, as a gift,
and in a gifted combo. Use distinct instance IDs and different modifier
selections. Include a second item B with a different availability window and
prep duration. These are synthetic placeholders, not real menu data.

| Dimension | Partitions to resolve locally |
| --- | --- |
| Object context | Regular item, combo child, item gift, combo gift child |
| Composition | One of each, all four, repeated same item, repeated combo, different components |
| Modifier | None, required missing, valid, extra paid, invalid group, nested, unavailable |
| Quantity | 1, multiple, boundary, per-parent vs per-line |
| Gift | Eligible, not eligible, expired, removed trigger, duplicate redemption |
| Price | Base, free base, paid modifiers, free modifiers, upgrade, stacking, tax |
| Time | ASAP/custom, now/future, open/closed, boundary, incompatible child windows |
| Capacity | Disabled, below/at/above cap, paid vs physical count, overlap |
| Operation | Build, edit, calculate, validate, submit, retrieve, cancel if supported |

Use pairwise for independent dimensions and targeted higher-order cases:
all four contexts + same underlying item + different modifiers; gift combo +
required child + unavailable custom time; paid modifier on gift + monetary
threshold; zero-price gift + physical capacity near cap; combo quantity change
+ preparation increase + cutoff; gift eligibility changes after quote.

## Independent oracles

Build a local normalized view of the selected graph without calling the SUT
calculation under test. Keep at least three separate projections: financial
components, physical preparation components, and eligibility/time constraints.
Do not assume the same flattening or counts are valid for all three. Preserve
parent paths and distinguish actual quantities from definition references.
For each projection determine how parent combo, child items, modifiers, gifts,
fees and discounts contribute. Example: a free gift can add physical workload
without adding paid subtotal; whether it does is a local contract decision.

For a mixed order, assert exact selected IDs, quantities, modifier paths,
price components, gift eligibility, requested/available times, calculated
workload and persisted effects where the corresponding local feature exists.
Assert error cause and no unauthorized order/entitlement/capacity side effect
for invalid cases. Avoid inventing expected results where policy is unknown.
