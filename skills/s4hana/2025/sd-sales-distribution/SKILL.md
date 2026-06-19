---
identifier: sd-sales-distribution
name: Sales & Distribution (SD)
description: End-to-end sales and distribution on SAP S/4HANA 2025 covering sales order management, pricing, shipping, billing, and customer master. Use this skill when creating quotations, sales orders, deliveries, picking, goods issue, customer invoices, credit/debit memos, returns, or pricing condition maintenance.
versionLabel: "1.0.0"
layer: SAP_PRODUCT_VERSION
priority: 30
s4hanaVersions: ["2025"]
industries: ["all"]
modules: ["SD", "SD-SLS", "SD-SHP", "SD-BIL", "SD-FTT", "SD-MD"]
artifactTypes: ["process-guide", "transaction-reference", "configuration"]
---

# Sales & Distribution (SD)

This skill is the canonical reference for Sales & Distribution on SAP
S/4HANA 2025. It covers the order-to-cash (O2C) cycle and the master data
that drives it: customer (BP), material, pricing, output, and partner
determination.

## When to use this skill

Use this skill when the request is about any of the following:

- Maintaining customer master data (BP role *FLCC00* — customer)
- Creating quotations, sales orders, returns, or credit/debit memo requests
- Maintaining pricing condition records (prices, discounts, surcharges,
  taxes, freight) and condition technique
- Managing incomplete sales documents and output determination
- Creating deliveries and triggering warehouse pick / pack / ship
- Picking, packing, and posting goods issue
- Generating customer invoices (with or without reference to delivery)
- Processing returns (returns orders, returns deliveries, credit memos)
- Credit management (`UKM`) — credit exposure, blocking, scoring

If the request is about **logistics execution detail** (waves, RF, slotting)
or **warehouse task management**, prefer the EWM skill. If the request is
about **FI revenue recognition** specifically, prefer the FI skill.

## What this skill covers

- [01 — Overview](./sections/01-overview.md): sub-module map, document
  flow concept, organisational levels (sales org / distr. channel /
  division), pricing condition technique, integration with MM / FI /
  EWM / PP.
- [02 — Process Steps](./sections/02-process-steps.md): end-to-end
  flows — order-to-cash, returns, third-party sales, free-of-charge
  delivery, consignment.
- [03 — Key Transactions](./sections/03-key-transactions.md): SAP GUI
  transactions and Fiori app IDs grouped by sub-module.

## Layer & Priority

- **Layer:** `SAP_PRODUCT_VERSION` — content is anchored to S/4HANA 2025
  semantics (BP integration, simplified output model, new Fiori apps
  like *Create Sales Orders*, *Manage Sales Orders*, *Create Billing
  Documents*).
- **Priority:** `30` — resolves after FI (10) and MM (20). When a
  request spans SD and MM, MM concerns (stock availability, MRP) take
  precedence at the master-data level, but the SD document flow
  governs the timeline.
