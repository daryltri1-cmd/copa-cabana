# COPA storefront

The customer-facing half of the system. Production source stays private. This page is what that shop did.

## Stack

- **Next.js** storefront
- **Vendure** commerce API, admin dashboard, and catalog
- Meal builder, cart, checkout, and pickup
- Card payments through Square while the shop was live
- One host behind nginx while it was deployed

The shop stopped taking orders in August 2026. The AWS instance was shut down in September 2026. There is no live demo to click.

## What a customer could do

Build a meal from protein, side, and carb. A meal could be partial as long as one slot was filled. The page rolled nutrition up and showed menu notes from the catalog. An optional kitchen note traveled with the meal so the kitchen saw it on the order.

Checkout used the active order window. Outside the window the shop stopped taking orders for the wrong fulfillment week. Labels used Central time.

## What happened after payment

A settled order was the record the kitchen later worked from. CABANA Kitchen was the staff product for that kitchen work. The storefront did not plan purchasing or cooking, and CABANA Kitchen did not take the card payment.

## What stayed in the admin

Operators managed the meal catalog, nutrition, and the orders before the kitchen worked the week. None of that admin surface, and none of the production database, is in this repository.
