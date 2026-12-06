# Verified reference notes — Digital Ordering

Checked 2026-12-06 against the official pages linked below. These notes
highlight concrete rules for discovery; they are not an exhaustive audit of
the 70-source research register. Earlier catalog entries are leads. Vendor
rules apply only to the named feature/channel/version. Numbers below are
vendor examples or explicitly labeled derived checks.

## Olo: three different workload models

### FT7 — Estimated Make Time

[Official guide](https://olosupport.zendesk.com/hc/en-us/articles/115001590006-Estimated-Make-Time),
sections Details and Ordering from Multiple Categories.

Category-level calibration uses durations for one and five items. For n >= 1,
the implied linear model is T1 + (n-1)*(T5-T1)/4. The published example with
15 and 35 minutes yields 70 minutes for 12 items. For several categories,
the largest category estimate receives a 5% uplift per additional category,
rounded down. Equal calibration values produce no marginal growth.
Audit KP003–KP006, SX02–SX06; investigate fractional intermediate rounding
and invalid config separately. Do not assume the local product uses this model.

### FT8 — Make Time Minutes Per Period

[Official guide](https://olosupport.zendesk.com/hc/en-us/articles/360039749451-Make-Time-Minutes-Per-Period-Throttling-Strategy),
Overview and customer experience.

The configured 15-minute bucket sums estimated order make minutes. The
documented example allows a threshold crossing: 50+43+12 = 105 at a cap of
100, after which further orders cannot enter that bucket. This is not the same
as rejecting every candidate that would exceed the cap. Full ASAP buckets
may cause rejection or optional forward placement; selected future slots can
be rejected. Audit TH008–TH014 and CP003–CP006. Exact equality and empty-bucket
oversize behavior need explicit local evidence.

### FT9 — Orders-in-Progress Limits

[Official guide](https://olosupport.zendesk.com/hc/en-us/articles/13294124769179-Orders-in-Progress-Limits-Throttling-Strategy),
Overview and FAQ.

Capacity applies over preparation duration rather than a single ready-time
bucket. If busy, ASAP includes the queue wait, subject to a brand-configured
total lead limit. Future orders depend on capacity for their preparation
interval. Audit TH010–TH012, TH020–TH024; concurrency, half-open interval
semantics and cancellation release are derived test obligations, not published
guarantees.

### FT10 — Lead Time Extension

[Official guide](https://olosupport.zendesk.com/hc/en-us/articles/360054839092-Lead-Time-Extension-Tool),
Immediate, Scheduled and Delivery order impact.

A temporary extension can change new ASAP estimates and move future fire times
earlier when handoff falls in the active extension. Previously placed orders
are not updated on enabling the extension. The documented delivery example:
17:30 handoff, 15 min transit, 15 min base plus 20 min extension => 16:40 fire.
Audit KP011–KP014, DT013. Do not conflate delayed fire with more kitchen work.

## Toast: hours, quote semantics, kitchen capacity and composition

### FT1 and FT2 — wait time and ordering schedule

[Wait time](https://doc.toasttab.com/doc/devguide/calculatingOrderWaitTime.html)
and [online ordering schedules](https://doc.toasttab.com/doc/devguide/apiGettingOnlineOrderingSchedules.html).

The Orders API itself does not enforce ordering hours. Integrators must check
them, including scheduled order feasibility. Pickup and delivery can have
different schedules and restaurant opening hours; ordering periods may cross
midnight before business-day closeout. The field deliveryPrepTime is already
an end-to-end delivery quote in this guide. Adding a separate transit duration
again would double-count. For its wait-time example, add mode-specific
throttling and, when appropriate, wait to opening. Audit FT/AT/ST/OV and DT018.
Exact local acceptance policy and business-date rules must be established.

### VR-T01 — Quote Time Strategies

[Official guide](https://doc.toasttab.com/doc/platformguide/adminQuoteTimeStrategies.html),
SmartQuote, Manual, Kitchen capacity and Order price.

Capacity uses order count or item count per quarter-hour. Full periods disappear
from future fulfillment choices; ASAP estimates may increase. Item capacity
can prioritize contiguous preparation buckets. The documented example has
5 items per slot, now 16:00, preexisting loads 3 at 16:15, 2 at 16:45 and
5 at 17:45; a new 15-item order fills the three consecutive slots from 17:00
to 17:45, yielding a 17:45 promise. Do not replace this with naive earliest-gap
packing. Check local policy for partially filled buckets, fallback, tie-breaking.
Manual delivery quote includes delivery; SmartQuote is bounded by configured
minimum/maximum. Audit TH, KP and DT; the contiguous-slot example is an
additional discovery lead absent from the earlier catalog.

### T2 — menu-to-order validation (V2)

[Official guide](https://doc.toasttab.com/doc/devguide/apiUsingMenusApiDataToSubmitProperlyFormedOrders_V2.html).

The API rejects min/max, required-group and multi-select violations. Menu
availability and omitted defaults require integrator-side checks; non-discountable
items can have discounts zeroed rather than causing rejection. Open-price
items need supplied price. Audit OC001–OC022 and C019–C030; check current
version and local contract before adopting any error semantics.

## Deliverect: delay-only throttling, not admission control

### OT3 — Configure Order Throttling

[Official guide](https://help.deliverect.com/en/articles/14622721-configure-order-throttling),
How it works, Dynamic/Scheduled/Order-level, Busy Mode and Uber Eats.

For supported North American channels, a location can have one strategy with
three independently selectable rule families. Dynamic rules use a rolling
window and order count/value/items; any configured threshold can activate the
extension. Scheduled rules use order placement time. Order-level rules support
fixed/tiered/per-product behavior. The feature adjusts prep rather than rejecting
orders. A channel-provided base preparation time prevents the local strategy
from running. Manual busy mode is independent and both delays may apply.
The exact aggregation across active rule types should not be inferred.
Uber Eats needs compatible account/store settings to honor merchant prep time;
customer-facing estimates can still differ. Audit TH001–TH007, TH015–TH018,
TH026, KP007–KP008. Add discovery of base-time ownership and channel overrides.

## Uber Direct: window contracts

### FT16 — Delivery Window

[Official guide](https://developer.uber.com/docs/deliveries/guides/delivery-window).

The generic API constraints distinguish pickup-ready/deadline and
dropoff-ready/deadline. Pickup-ready is under 30 days ahead; pickup deadline
is at least 10 minutes after pickup-ready and at least 20 minutes from now.
Dropoff-ready cannot be later than pickup deadline; dropoff deadline must be
at least 20 minutes after dropoff-ready and no earlier than pickup deadline.
The same guide describes stricter recommended configurations for scheduled
modes. Keep generic field constraints distinct from scenario guidance;
do not transfer them blindly to a restaurant's custom slot duration.
Audit DT008–DT010, DT019–DT020.

## DoorDash: cart validation and Wix: slot discovery

### DD2 — Order Cart Validation

[Official guide](https://developer.doordash.com/en-US/docs/marketplace/how_to/order_cart_validation/),
Overview and problem statement.

Checkout checks stock, price mismatch, modifier constraints and store
availability/capacity before order placement. Failure blocks checkout with
actionable feedback. Audit OV and OC. Confirm role, rollout, TTL, timeout
behavior and whether validation reserves anything from the relevant full
contract; this note does not establish those details.

### FT11 — Calculate available time slots for date

[Official API](https://dev.wix.com/docs/api-reference/business-solutions/restaurants/online-orders/operations/calculate-available-time-slots-for-date),
Introduction and REST schema.

Results are grouped by fulfillment type, ordered latest first; a supplied
delivery address limits eligible delivery methods to those covering it.
Without address, all delivery methods are considered. Audit ST009 and DT005.
Local order and optional-address semantics can differ.

## Cross-vendor comparison and limitations

The relevant discovery questions are whether throttling is a delay, a hard
admission rule, a soft cap or a reservation algorithm; whether preparation
time means kitchen work or a complete customer quote; and which temporal
axis is used for hours, slots and workload. These differences are deliberate
policy choices, not automatically defects.

This is a targeted review of 12 official pages, not an assertion that all
388 candidate rows or all source URLs were independently revalidated.
The prior synthetic EX/TX/SX fixtures are examples with explicit assumptions;
adopt them only after matching a local policy. No private test suites,
production source or corporate platform were accessible during this research.
