# COPA CABANA

**Daryl Trinidad** — owner and lead engineer, The COPA Kitchen.

The shop stopped taking orders in August 2026. The AWS host stayed up until it was terminated in September 2026. CABANA Kitchen is the staff product for the kitchen. This page is a public summary of the work. Product source, schemas, and operating rules stay private.

## Summary

The COPA Kitchen ran a weekly meal-prep business in Houston. Customers ordered on a public Next.js storefront backed by Vendure. After an order settled, CABANA Kitchen was the staff tool for turning that week into purchasing, prep, and cooking.

The public site was the front door. The kitchen product was the operating system for the back of house.

## The problem

A catering kitchen has to know what customers committed to, what that implies to buy and cook, what is already on hand, and how the week is progressing. Spreadsheets break down once recipes nest, units differ, and order status changes during the fulfillment week. Customers still need nutrition and pickup instructions on the site. Staff need a plain plan they can shop and cook from.

## What each side did

**COPA, the storefront.** Customers built a meal from protein, side, and carb, including a partial meal when at least one choice was filled. The page showed rolled-up nutrition and menu notes, and it carried an optional kitchen note with the meal. Checkout used a fulfillment window so customers were not ordering into the wrong week. Payment ran through the commerce backend while the shop was live.

**CABANA Kitchen.** Staff used it to see the week’s kitchen demand, estimate cost, plan purchases against inventory, and produce prep and cook guidance. A week-level fulfillment view supported production planning. Catering batches could be planned on the same kitchen path without mixing into the ordinary customer queue. Gaps — missing costs, unit problems, stale counts — were meant to be visible so the model and the kitchen could be brought back in line.

## Scope of the work

I designed and built both sides, including the operator workflows, and deployed the storefront as a single host behind nginx.

The habits come from a decade as an integration engineer at Tavio (2013–2025) and from a mechanical engineering degree at Stony Brook (2012). The public description stops at what the systems were for. How CABANA Kitchen is built is not published here.
