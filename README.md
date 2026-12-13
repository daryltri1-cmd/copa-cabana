# COPA CABANA

A weekly meal-prep kitchen in Houston, and the two systems built to run it.

**COPA** is the customer storefront. Customers compose a meal, see nutrition, leave a kitchen note, and check out.

**CABANA Kitchen** is the staff product. It takes the week’s orders and helps the kitchen see what to buy, what to prep, and what to cook. It was the back-of-house tool. It was never the public website.

Daryl Trinidad designed and built both. The shop stopped taking orders in August 2026. The AWS host stayed up until it was terminated in September 2026. Source for both products stays private. Real recipes, formulas, and costs stay private too. This repository is a public description of the work. It does not include product source, schemas, or a runnable copy of CABANA Kitchen.

## What the work covered

A catering week has to turn customer orders into a shoppable, cookable plan. Menus nest. Units differ. A line moves through the kitchen while the week is still open. The public site still has to explain the meal and the pickup.

CABANA Kitchen is the software for that kitchen side: demand, cost, purchasing, prep, cook, and a week-level view of fulfillment. Catering batches use the same kitchen path as the weekly orders, kept separate from the customer queue.

COPA is the customer side: the shop, the meal builder, checkout, and the order that the kitchen later works from.

## In this repo

| Path | What it is |
|------|------------|
| [docs/case-study.md](docs/case-study.md) | What the two systems were for |
| [docs/architecture.md](docs/architecture.md) | How the customer side and the kitchen side relate, at a high level |
| [storefront/README.md](storefront/README.md) | What the public shop did |

## What is not here

Product source, table layouts, import formats, costing rules, real recipes, supplier costs, customer records, hostnames, keys, and deploy credentials are not in this repository.
