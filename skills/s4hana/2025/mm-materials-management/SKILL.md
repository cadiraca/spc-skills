---
identifier: mm-materials-management
name: Materials Management (MM)
description: End-to-end materials management on SAP S/4HANA 2025 covering procurement, inventory management, warehouse tasks, invoice verification, and vendor master data. Use this skill when creating purchase orders, processing goods receipts, running MRP, handling physical inventory, posting goods issues, or reconciling invoices against POs.
versionLabel: "1.0.0"
layer: SAP_PRODUCT_VERSION
priority: 20
s4hanaVersions: ["2025"]
industries: ["all"]
modules: ["MM", "MM-PUR", "MM-IM", "MM-IV", "MM-WM", "MM-EWM"]
artifactTypes: ["process-guide", "transaction-reference", "configuration"]
---

# Materials Management (MM)

This skill is the canonical reference for Materials Management on SAP
S/4HANA 2025. It covers the full procure-to-pay (P2P) cycle and the
inventory side: master data, purchasing, goods movement, invoice
verification, and warehouse integration (WM/EWM handoff).

## When to use this skill

Use this skill when the request is about any of the following:

- Creating / changing material masters (`MM01` / `MM02`)
- Maintaining vendor masters (`BP` transaction with category *Vendor*)
- Sourcing and creating purchase orders, requests for quotation, or
  purchase contracts
- Processing goods receipts (PO-based, production order, or manual)
- Running MRP (`MD01N` / Fiori `F1066`) or forecasting
- Performing physical inventory and posting inventory differences
- Posting goods issues (consumption, scrapping, returns)
- Verifying vendor invoices (3-way match) and handling GR/IR clearing
- Triggering or handling an EDI / cXML inbound message (purchase order
  change, ASN, invoice)

If the request is purely about **warehouse execution** (waves, pick
tasks, storage bin management), prefer the EWM skill. If it is about
**planned order → production order** handoff, prefer the PP skill.

## What this skill covers

- [01 — Overview](./sections/01-overview.md): sub-module map, the
  material master structure, purchasing org levels, the simplified
  inventory data model on S/4HANA, integration with FI and EWM.
- [02 — Process Steps](./sections/02-process-steps.md): end-to-end
  flows — create PO → goods receipt → invoice verification, returns,
  stock transfer, physical inventory, MRP run.
- [03 — Key Transactions](./sections/03-key-transactions.md): SAP GUI
  transactions and Fiori app IDs grouped by sub-module.

## Layer & Priority

- **Layer:** `SAP_PRODUCT_VERSION` — content is anchored to S/4HANA 2025
  semantics (simplified inventory model, new Fiori apps, MRP Live).
- **Priority:** `20` — resolves after FI (which consumes MM's invoice
  receipts) but before SD and PP. When a request spans MM and PP, prefer
  PP-specific steps from the PP skill.
