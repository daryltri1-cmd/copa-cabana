# Architecture

COPA is the customer system. CABANA Kitchen is the staff system for the kitchen. A settled customer order is what the kitchen later works from.

No hostnames, credentials, file layouts, or product internals belong in this document.

## System context

```mermaid
flowchart TB
  subgraph customers [Customers]
    WEB[COPA storefront<br/>Meal builder · Checkout]
  end

  subgraph commerce [COPA — Commerce]
    API[Commerce backend]
    DB[(Catalog and orders)]
  end

  subgraph kitchen [CABANA Kitchen]
    STAFF[Staff application]
    PLAN[Demand · purchasing · prep · cook · week view]
  end

  WEB --> API
  API --> DB
  API -->|Settled orders| STAFF
  STAFF --> PLAN
```

## Responsibilities

| Side | Role |
|------|------|
| **COPA storefront** | Meal composition, nutrition, checkout, and the fulfillment window |
| **Commerce backend** | Catalog, pricing, payments, and the record of the order |
| **CABANA Kitchen** | Kitchen demand, costing, purchasing, prep, cook, fulfillment, and catering batches |

## Handoff

A customer completes checkout. The commerce side keeps the order. The kitchen side receives the settled week and turns it into an operating plan. CABANA Kitchen does not take the customer payment, and the storefront does not do the kitchen planning.

## Production shape

The storefront ran as one host behind nginx while it was deployed. CABANA Kitchen stayed the staff tool for the kitchen and did not replace the public site.

The shop stopped taking orders in August 2026. The AWS host was terminated in September 2026. Neither product’s source is published here.

## Related pages

- [Case study](case-study.md)
- [Storefront](../storefront/README.md)
