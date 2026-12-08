# Digital Ordering — product feature catalog

Product discovery reference, independent from QA coverage and migration tracking.
Last research pass: 2026-12-08. Public documentation only. A listed feature is
an example of an industry capability, not a statement about any corporate
product, nor a recommendation to implement it. Channel, plan, integration,
market and vertical restrictions matter. No unverified absence claims.

Each row represents a distinct product capability or implementation variant.
Examples are illustrative. Source IDs link to the vendor documentation below.

## Time and kitchen

| ID | Capability | Product behavior / variants | Sources |
| --- | --- | --- | --- |
| PF001 | Fixed quote time | Same quoted prep duration for small and large baskets. | [O1](https://olosupport.zendesk.com/hc/en-us/articles/115001028506-Quote-Time) |
| PF002 | Category and quantity make time | Configure times for one and five units per category; interpolate/extrapolate by quantity. Multi-category estimate uses largest category plus 5% per additional category, rounded down. | [O2](https://olosupport.zendesk.com/hc/en-us/articles/115001590006-Estimated-Make-Time) |
| PF003 | Item preparation time | Set seconds of prep for each dish; also a documented input to SmartQuote. Does not universally alter the guest quote. | [T1](https://doc.toasttab.com/doc/platformguide/adminQuoteTimeStrategyOverview.html), [T3](https://doc.toasttab.com/doc/platformguide/adminFireByPrepTime.html), [T4](https://support.toasttab.com/en/article/Managing-Your-Takeout-and-Delivery-Schedule) |
| PF004 | Independent modifier preparation time | Schedule independent modifiers according to their own prep time rather than always firing with the parent. | [T3](https://doc.toasttab.com/doc/platformguide/adminFireByPrepTime.html) |
| PF005 | Staggered kitchen firing | Start long-cooking dishes before short-cooking dishes for a coordinated ready time. | [T3](https://doc.toasttab.com/doc/platformguide/adminFireByPrepTime.html) |
| PF006 | Data-driven quote time | SmartQuote uses recent preparation, open workload, item counts, item prep, day/time and history. Limited to supported Toast channels. | [T1](https://doc.toasttab.com/doc/platformguide/adminQuoteTimeStrategyOverview.html) |
| PF007 | Item-volume capacity | Manage quoted times by item volume in time slots rather than just order count. | [T1](https://doc.toasttab.com/doc/platformguide/adminQuoteTimeStrategyOverview.html), [T2](https://doc.toasttab.com/doc/platformguide/adminQuoteTimeStrategies.html) |
| PF008 | Order-count window | Limit orders in a time window; full windows affect immediate availability. | [O5](https://olosupport.zendesk.com/hc/en-us/articles/360039750371-Orders-Per-Window-Throttling-Strategy) |
| PF009 | Make-minutes capacity | Capacity expressed in preparation minutes per period. | [O3](https://olosupport.zendesk.com/hc/en-us/articles/360039749451-Make-Time-Minutes-Per-Period-Throttling-Strategy) |
| PF010 | Concurrent work capacity | Limit simultaneously preparing orders; queue wait contributes to promised ready time. | [O4](https://olosupport.zendesk.com/hc/en-us/articles/13294124769179-Orders-in-Progress-Limits-Throttling-Strategy) |
| PF011 | Order-price quote adjustment | Add preparation time depending on order value. | [T1](https://doc.toasttab.com/doc/platformguide/adminQuoteTimeStrategyOverview.html) |
| PF012 | Multiple delay rules | Deliverect provides dynamic, scheduled and order-level throttling rules; delay rather than rejection under that feature; Busy Mode independent. | [D1](https://help.deliverect.com/en/articles/14622721-configure-order-throttling), [D2](https://help.deliverect.com/en/articles/7978972-use-busy-mode-to-temporarily-delay-orders-or-close-a-location) |
| PF013 | Temporary delay or pause | Increase promised preparation time or suspend incoming orders, including timed snooze. | [D2](https://help.deliverect.com/en/articles/7978972-use-busy-mode-to-temporarily-delay-orders-or-close-a-location), [T4](https://support.toasttab.com/en/article/Managing-Your-Takeout-and-Delivery-Schedule) |
| PF014 | Advance-only ordering | Require lead time for bakery/catering, optionally disabling ASAP; Flipdish can force a selected collection slot. | [T4](https://support.toasttab.com/en/article/Managing-Your-Takeout-and-Delivery-Schedule), [F1](https://help.flipdish.com/en/articles/9585385-configure-pre-ordering) |
| PF015 | Preorder cut-off | After a configured hour, scheduled orders are offered for another day; exact policy depends on configuration. | [F1](https://help.flipdish.com/en/articles/9585385-configure-pre-ordering), [T4](https://support.toasttab.com/en/article/Managing-Your-Takeout-and-Delivery-Schedule) |
| PF016 | Slot configuration | Configure times available for scheduled fulfillment, separately from preparation duration. | [D3](https://help.deliverect.com/en/articles/16596543-online-ordering-adjust-ordering-slots) |
| PF017 | Future order reminder | Toast documents a reminder 24 hours before fulfillment for orders placed more than 48 hours in advance. | [T4](https://support.toasttab.com/en/article/Managing-Your-Takeout-and-Delivery-Schedule) |
| PF018 | Merchant confirmation of preparation time | Wolt supports accepting orders with a declared prep time; scheduled orders have a confirmation operation. | [W1](https://developer.wolt.com/docs/orderrestaurantguide), [W2](https://developer.wolt.com/docs/api/order) |

## Menu and customization

| ID | Capability | Product behavior / variants | Sources |
| --- | --- | --- | --- |
| PF019 | Item special instructions | Free-text note tied to the selected dish, e.g. no sugar; merchant/integration support may be configurable. | [U1](https://developer.uber.com/docs/eats/references/api/v2/get-eats-order-orderid), [T6](https://doc.toasttab.com/doc/devguide/apiSpecifyingModifiersAndInstructions.html), [DD1](https://developer.doordash.com/en-US/docs/marketplace/how_to/order_integration/) |
| PF020 | Order special instructions | Free-text note tied to the whole order; separate from item notes. | [U1](https://developer.uber.com/docs/eats/references/api/v2/get-eats-order-orderid), [F2](https://help.flipdish.com/en/articles/9585388-manage-customer-notes-at-checkout) |
| PF021 | Structured allergy requests | Select allergens and add explanatory text; restaurant can indicate it cannot accommodate the request. Not an allergen-free guarantee. | [U1](https://developer.uber.com/docs/eats/references/api/v2/get-eats-order-orderid), [U2](https://help.uber.com/ubereats/restaurants/article/allergy-requests-faq?nodeId=7e03d583-d515-42b7-999c-d560be01dffc) |
| PF022 | Removable recipe ingredients | Allow removal of standard ingredients, e.g. cheese, without treating it as an arbitrary note. | [DD2](https://developer.doordash.com/en-US/docs/marketplace/how_to/recipes/) |
| PF023 | Nested modifiers | A selected option opens another modifier group. Depth differs by integration/channel. | [T5](https://support.toasttab.com/en/article/Menu-Functionality-and-Digital-Ordering-Platforms), [U7](https://developer.uber.com/docs/eats/references/api/v2/example-menu-payloads) |
| PF024 | Default and repeatable modifiers | Preselect normal recipe options; permit multiple portions of a modifier. | [T5](https://support.toasttab.com/en/article/Menu-Functionality-and-Digital-Ordering-Platforms), [W3](https://developer.wolt.com/docs/api/menu) |
| PF025 | Free selections quota | Wolt menu API includes max_free_selections, separate from overall option limits. | [W3](https://developer.wolt.com/docs/api/menu) |
| PF026 | Sequence-priced modifiers | First topping free, later additions have different prices depending on selection sequence. | [T5](https://support.toasttab.com/en/article/Menu-Functionality-and-Digital-Ordering-Platforms) |
| PF027 | Size-based modifier pricing | Different modifier prices for small and large versions of the same dish; support differs by channel. | [T5](https://support.toasttab.com/en/article/Menu-Functionality-and-Digital-Ordering-Platforms) |
| PF028 | Portion-based toppings | Half-pizza toppings in Toast Pizza Menu Management, with limited supported digital channels; not universal Toast Online Ordering support. | [T5](https://support.toasttab.com/en/article/Menu-Functionality-and-Digital-Ordering-Platforms) |
| PF029 | Substitute ingredient pricing | Use value of removed default option against replacement; documented Toast Pizza Menu Management capability, not supported on listed digital channels in its matrix. | [T5](https://support.toasttab.com/en/article/Menu-Functionality-and-Digital-Ordering-Platforms) |
| PF030 | Configurable meal bundle | Choose components of a meal deal, e.g. burger, side and drink. | [D4](https://help.deliverect.com/en/articles/13451583-create-bundles) |
| PF031 | Item and bundle upsell | Suggest complementary products; bundle can have optional extras. | [T7](https://support.toasttab.com/en/article/Online-Ordering-Menu-Item-Upsell), [D4](https://help.deliverect.com/en/articles/13451583-create-bundles), [D6](https://help.deliverect.com/en/articles/7979027-create-a-product) |
| PF032 | Featured / popular items | Restaurant-selected or automatically chosen recommendations from ordering activity; plan restrictions apply. | [T15](https://support.toasttab.com/en/article/Is-there-a-way-to-change-the-items-featured-in-the-Popular-Items-section-of-Toast-Online-Ordering) |
| PF033 | Disposable item request | Separate preference for cutlery, straws and napkins, where supported by integration. | [U1](https://developer.uber.com/docs/eats/references/api/v2/get-eats-order-orderid) |
| PF034 | Packaging upsell | Add packaging as a selectable extra in online ordering. | [D5](https://help.deliverect.com/en/articles/7979314-deliverect-online-ordering-edit-your-settings) |
| PF035 | Product / bundle quantity limit | Maximum count of a product or bundle per order. | [D4](https://help.deliverect.com/en/articles/13451583-create-bundles), [D6](https://help.deliverect.com/en/articles/7979027-create-a-product) |
| PF036 | Fractional quantity | Order goods sold by weight or other configured unit rather than only integers. | [T9](https://support.toasttab.com/en/article/Online-Ordering-FAQ) |
| PF037 | Nutrition and allergen display | Structured ingredient, allergen and nutrition information in Wolt menu model. | [W3](https://developer.wolt.com/docs/api/menu) |
| PF038 | Availability versus visibility | Wolt has separate weekly availability and visibility fields, plus fulfillment-method restrictions; API capability, not a guarantee of each client UI. | [W3](https://developer.wolt.com/docs/api/menu) |
| PF039 | Finite stock count | Automatically decrement configured item stock when sold, subject to conditions, and show out of stock. | [T8](https://support.toasttab.com/en/article/Setting-a-Count-on-Menu-Items-for-Toast-Online-Ordering) |
| PF040 | Temporary product/modifier snooze | Temporarily remove unavailable products or modifiers; shared modifier identifiers may affect multiple products. | [D7](https://help.deliverect.com/en/articles/7979089-dma-snooze-your-products-and-modifiers) |

## Pricing and incentives

| ID | Capability | Product behavior / variants | Sources |
| --- | --- | --- | --- |
| PF041 | Time-specific item pricing | Happy-hour or weekday prices; channel support varies. | [T5](https://support.toasttab.com/en/article/Menu-Functionality-and-Digital-Ordering-Platforms) |
| PF042 | Menu-specific item pricing | Same dish costs differently in lunch and dinner menus. | [T5](https://support.toasttab.com/en/article/Menu-Functionality-and-Digital-Ordering-Platforms) |
| PF043 | Buy X Get Y | Qualifying item quantities unlock an additional item at a discount or specified price. | [T13](https://support.toasttab.com/en/article/BOGO-Buy-One-Get-One-Discounts) |
| PF044 | Lowest-price eligible reward | Offer can target the cheapest eligible reward item in a group. | [O8](https://olosupport.zendesk.com/hc/en-us/articles/46337669299867-Free-Item-Offer) |
| PF045 | Visible promotion code | Advertise selected promo code on ordering menu rather than relying on customer knowing it. | [T14](https://support.toasttab.com/en/article/Supported-Discounts-for-Online-Ordering) |
| PF046 | Free delivery threshold | Configure order value required for free delivery; distinct from minimum order value. | [D5](https://help.deliverect.com/en/articles/7979314-deliverect-online-ordering-edit-your-settings) |

## Fulfillment and order experience

| ID | Capability | Product behavior / variants | Sources |
| --- | --- | --- | --- |
| PF047 | Dynamic delivery quote | Request estimated pickup/dropoff time and delivery fee from provider rather than static configured duration; distinguish total duration from transit. | [U4](https://developer.uber.com/docs/deliveries/get-started) |
| PF048 | Pickup and dropoff time windows | Separate time intervals for courier pickup and customer handoff rather than one timestamp. | [U3](https://developer.uber.com/docs/deliveries/guides/delivery-window) |
| PF049 | Curbside pickup | Customer requests handoff to their car; separate arrival instructions/notifications where enabled. | [T10](https://support.toasttab.com/en/article/Setting-Up-Curbside-Pickup-for-Online-Orders) |
| PF050 | QR table ordering | Scan a table QR code to associate a mobile order with a restaurant table. | [T12](https://support.toasttab.com/en/article/Setting-Up-Toast-Mobile-Order-and-Pay) |
| PF051 | Open tab / continuous ordering | Guest or staff can add items to an existing tab and settle later. | [T11](https://support.toasttab.com/en/article/Setting-Up-Tabs-Pre-Authorization-for-Toast-Mobile-Order-Pay) |
| PF052 | Shared group cart | Invite people to contribute items to one order; item can be associated with participant. | [U1](https://developer.uber.com/docs/eats/references/api/v2/get-eats-order-orderid), [U6](https://help.uber.com/en-GB/ubereats/restaurants/article/com-puc-fer-una-comanda-de-grup-?nodeId=886fdace-3cee-4658-9d3c-7cadfbec5280), [DD5](https://help.doordash.com/en-us/business/article/guide-to-group-orders) |
| PF053 | Group order deadline and budget | Host can set deadline and optional spending cap; DoorDash Business also supports per-person budget. | [U6](https://help.uber.com/en-GB/ubereats/restaurants/article/com-puc-fer-una-comanda-de-grup-?nodeId=886fdace-3cee-4658-9d3c-7cadfbec5280), [DD5](https://help.doordash.com/en-us/business/article/guide-to-group-orders) |
| PF054 | Group order automatic submission | DoorDash Business auto-checkout of group orders, subject to its configuration. | [DD4](https://help.doordash.com/business/s/article/Group-Order-Auto-Checkout?language=en_US) |
| PF055 | Favorites and reorder | Quickly reopen recent/favorite orders; not necessarily a guarantee that old price or availability persists. | [O6](https://olosupport.zendesk.com/hc/en-us/articles/55268498915739-Location-Accuracy-Alerts-Serve), [O7](https://olosupport.zendesk.com/hc/en-us/articles/58437526870171-Mobile-Desktop-Navigation-Serve) |
| PF056 | Wrong-store warning | Warn if selected restaurant is unusually far from guest; guest can continue for intentional remote ordering. | [O6](https://olosupport.zendesk.com/hc/en-us/articles/55268498915739-Location-Accuracy-Alerts-Serve) |
| PF057 | Out-of-stock substitution preference | Customer chooses substitution behavior for missing products; cited DoorDash documentation is retail scope. | [DD3](https://developer.doordash.com/en-US/docs/marketplace/retail/orders/features/substitution_preference/) |
| PF058 | Post-order item replacement | Wolt supports explicit replacement operation; available flows depend on merchant/vertical. | [W2](https://developer.wolt.com/docs/api/order) |
| PF059 | Delivery tracking | Customer sees courier map and approximate arrival time where Olo Serve and Dispatch are used. | [O9](https://olosupport.zendesk.com/hc/en-us/articles/360055693951-Dispatch-Order-Tracker-Overview) |
| PF060 | Proof of delivery | Photo, PIN or signature options and other verification types depending on provider configuration. | [U5](https://developer.uber.com/docs/deliveries/guides/proof-of-delivery) |

## Important distinctions

- Customer-facing ETA, internal kitchen preparation duration, kitchen firing
  schedule, courier waiting and transport duration are separate concepts.
  Toast documents item-level duration for kitchen firing and as a SmartQuote
  input, but its schedule FAQ says custom item prep does not directly change
  the online quote. Do not promise a deterministic item-based ETA for all
  Toast configurations. Olo's category algorithm is a different model.
- Free-text notes, structured recipe modifiers and structured allergy
  requests represent different customer intents. A request does not guarantee
  its fulfillment; allergy handling requires appropriate operational controls.
- Availability, visibility and actual stock are distinct. The Wolt API fields
  alone do not demonstrate identical behavior in every consumer client.
- Retail substitutions, Toast POS/catering-only features and business group
  ordering should not be generalized to every restaurant or direct channel.
- This catalog deliberately avoids payment processing details, QA matrices,
  feature scores and speculative claims about which features other vendors lack.

## Source register

- O1: [Olo — Quote Time](https://olosupport.zendesk.com/hc/en-us/articles/115001028506-Quote-Time)
- O2: [Olo — Estimated Make Time](https://olosupport.zendesk.com/hc/en-us/articles/115001590006-Estimated-Make-Time)
- O3: [Olo — Make Time Minutes Per Period](https://olosupport.zendesk.com/hc/en-us/articles/360039749451-Make-Time-Minutes-Per-Period-Throttling-Strategy)
- O4: [Olo — Orders-in-Progress Limits](https://olosupport.zendesk.com/hc/en-us/articles/13294124769179-Orders-in-Progress-Limits-Throttling-Strategy)
- O5: [Olo — Orders Per Window](https://olosupport.zendesk.com/hc/en-us/articles/360039750371-Orders-Per-Window-Throttling-Strategy)
- O6: [Olo — Location Accuracy Alerts](https://olosupport.zendesk.com/hc/en-us/articles/55268498915739-Location-Accuracy-Alerts-Serve)
- O7: [Olo — Serve navigation](https://olosupport.zendesk.com/hc/en-us/articles/58437526870171-Mobile-Desktop-Navigation-Serve)
- O8: [Olo — Free Item Offer](https://olosupport.zendesk.com/hc/en-us/articles/46337669299867-Free-Item-Offer)
- O9: [Olo — Dispatch Order Tracker](https://olosupport.zendesk.com/hc/en-us/articles/360055693951-Dispatch-Order-Tracker-Overview)
- T1: [Toast — Quote time strategy overview](https://doc.toasttab.com/doc/platformguide/adminQuoteTimeStrategyOverview.html)
- T2: [Toast — Quote time strategies](https://doc.toasttab.com/doc/platformguide/adminQuoteTimeStrategies.html)
- T3: [Toast — Firing by item prep time](https://doc.toasttab.com/doc/platformguide/adminFireByPrepTime.html)
- T4: [Toast — Manage takeout and delivery schedule](https://support.toasttab.com/en/article/Managing-Your-Takeout-and-Delivery-Schedule)
- T5: [Toast — Menu Functionality and Digital Ordering Platforms](https://support.toasttab.com/en/article/Menu-Functionality-and-Digital-Ordering-Platforms)
- T6: [Toast — Modifiers and instructions](https://doc.toasttab.com/doc/devguide/apiSpecifyingModifiersAndInstructions.html)
- T7: [Toast — Online Ordering Item Upsell](https://support.toasttab.com/en/article/Online-Ordering-Menu-Item-Upsell)
- T8: [Toast — Stock counts](https://support.toasttab.com/en/article/Setting-a-Count-on-Menu-Items-for-Toast-Online-Ordering)
- T9: [Toast — Online Ordering FAQ](https://support.toasttab.com/en/article/Online-Ordering-FAQ)
- T10: [Toast — Curbside Pickup](https://support.toasttab.com/en/article/Setting-Up-Curbside-Pickup-for-Online-Orders)
- T11: [Toast — Mobile Order & Pay tabs](https://support.toasttab.com/en/article/Setting-Up-Tabs-Pre-Authorization-for-Toast-Mobile-Order-Pay)
- T12: [Toast — Mobile Order & Pay setup](https://support.toasttab.com/en/article/Setting-Up-Toast-Mobile-Order-and-Pay)
- T13: [Toast — BOGO discounts](https://support.toasttab.com/en/article/BOGO-Buy-One-Get-One-Discounts)
- T14: [Toast — Online ordering discounts](https://support.toasttab.com/en/article/Supported-Discounts-for-Online-Ordering)
- T15: [Toast — Popular items, featured items and upsells](https://support.toasttab.com/en/article/Is-there-a-way-to-change-the-items-featured-in-the-Popular-Items-section-of-Toast-Online-Ordering)
- D1: [Deliverect — Order throttling](https://help.deliverect.com/en/articles/14622721-configure-order-throttling)
- D2: [Deliverect — Busy mode](https://help.deliverect.com/en/articles/7978972-use-busy-mode-to-temporarily-delay-orders-or-close-a-location)
- D3: [Deliverect — Ordering slots](https://help.deliverect.com/en/articles/16596543-online-ordering-adjust-ordering-slots)
- D4: [Deliverect — Create bundles](https://help.deliverect.com/en/articles/13451583-create-bundles)
- D5: [Deliverect — Online ordering settings](https://help.deliverect.com/en/articles/7979314-deliverect-online-ordering-edit-your-settings)
- D6: [Deliverect — Create product](https://help.deliverect.com/en/articles/7979027-create-a-product)
- D7: [Deliverect — Snooze products and modifiers](https://help.deliverect.com/en/articles/7979089-dma-snooze-your-products-and-modifiers)
- U1: [Uber Eats — Get order details](https://developer.uber.com/docs/eats/references/api/v2/get-eats-order-orderid)
- U2: [Uber Eats — Allergy requests](https://help.uber.com/ubereats/restaurants/article/allergy-requests-faq?nodeId=7e03d583-d515-42b7-999c-d560be01dffc)
- U3: [Uber Direct — Delivery windows](https://developer.uber.com/docs/deliveries/guides/delivery-window)
- U4: [Uber Direct — Getting started](https://developer.uber.com/docs/deliveries/get-started)
- U5: [Uber Direct — Proof of delivery](https://developer.uber.com/docs/deliveries/guides/proof-of-delivery)
- U6: [Uber Eats — Group orders](https://help.uber.com/en-GB/ubereats/restaurants/article/com-puc-fer-una-comanda-de-grup-?nodeId=886fdace-3cee-4658-9d3c-7cadfbec5280)
- U7: [Uber Eats — Nested menu example](https://developer.uber.com/docs/eats/references/api/v2/example-menu-payloads)
- DD1: [DoorDash — Receive orders](https://developer.doordash.com/en-US/docs/marketplace/how_to/order_integration/)
- DD2: [DoorDash — Implement recipes](https://developer.doordash.com/en-US/docs/marketplace/how_to/recipes/)
- DD3: [DoorDash — Retail substitution preferences](https://developer.doordash.com/en-US/docs/marketplace/retail/orders/features/substitution_preference/)
- DD4: [DoorDash — Group order auto-checkout](https://help.doordash.com/business/s/article/Group-Order-Auto-Checkout?language=en_US)
- DD5: [DoorDash — Group orders](https://help.doordash.com/en-us/business/article/guide-to-group-orders)
- F1: [Flipdish — Configure pre-ordering](https://help.flipdish.com/en/articles/9585385-configure-pre-ordering)
- F2: [Flipdish — Customer notes](https://help.flipdish.com/en/articles/9585388-manage-customer-notes-at-checkout)
- W1: [Wolt — Restaurant order guide](https://developer.wolt.com/docs/orderrestaurantguide)
- W2: [Wolt — Order API](https://developer.wolt.com/docs/api/order)
- W3: [Wolt — Menu API](https://developer.wolt.com/docs/api/menu)

Expand only with distinct, practically meaningful capabilities and source links.
