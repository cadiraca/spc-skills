---
identifier: pp-production-planning
name: Production Planning (PP)
description: End-to-end production planning and shop-floor execution on SAP S/4HANA 2025 covering demand management, MRP live, master data (BOMs, routings, work centers, production versions), production order processing, confirmations, and shop floor integration. Use this skill when building BOMs, creating routings, running MRP, managing planned orders, processing production orders, recording time / quantity confirmations, or handling shop floor control.
versionLabel: "1.0.0"
layer: SAP_PRODUCT_VERSION
priority: 40
s4hanaVersions: ["2025"]
industries: ["all"]
modules: ["PP", "PP-MRP", "PP-PI", "PP-SFC", "PP-REM", "PP-BD"]
artifactTypes: ["process-guide", "transaction-reference", "configuration"]
---

# Production Planning (PP)

This skill is the canonical reference for Production Planning on SAP
S/4HANA 2025. It covers the demand side (planned independent
requirements, sales-order-driven demand), the planning side (BOMs,
routings, work centers, MRP Live, production versions), and the
execution side (production orders, confirmations, goods receipt,
settlement).

## When to use this skill

Use this skill when the request is about any of the following:

- Maintaining BOMs (`CS01`/`CS02`/`CS03`), routings (`CA01`/`CA02`/
  `CA03`), work centers (`CR01`/`CR02`/`CR03`), or production versions
  (`C223`)
- Demand management — planned independent requirements (`MD61`),
  sales-order-driven demand (MTO)
- Running MRP Live (`MD01N`) and converting planned orders to production
  orders
- Releasing and managing production orders (`CO01`/`CO02`/`CO03`)
- Printing / distributing shop floor papers
- Recording time tickets and confirmations (`CO11N`, `CO15N`)
- Triggering backflush / automatic goods receipt and issue (`MB1A`,
  integrated `CO15N`)
- Goods receipt of finished products into stock
- Order settlement to cost objects / profitability (`CO88`)

If the request is purely about **repetitive manufacturing** with line
balancing, prefer the PP-REM skill (out of scope for concise edition).
If it is about **process industry** (PI sheets, batch processes), prefer
the PP-PI skill.

## What this skill covers

- [01 — Overview](./sections/01-overview.md): sub-module map, master
  data objects (BOM, routing, work center, production version),
  planning strategies, MRP Live, integration with MM / SD / FI / QM.
- [02 — Process Steps](./sections/02-process-steps.md): end-to-end
  flows — make-to-stock, make-to-order, repetitive, by-product
  handling, order settlement.
- [03 — Key Transactions](./sections/03-key-transactions.md): SAP GUI
  transactions and Fiori app IDs grouped by sub-module.

## Layer & Priority

- **Layer:** `SAP_PRODUCT_VERSION` — content is anchored to S/4HANA 2025
  semantics (MRP Live, simplified production data model via `MATDOC`,
  new Fiori apps, embedded analytics).
- **Priority:** `40` — resolves after FI (10), MM (20), SD (30). When
  multiple skills match a request, PP content is consulted last; PP
  pulls stock from MM and demand from SD, not the other way around.
