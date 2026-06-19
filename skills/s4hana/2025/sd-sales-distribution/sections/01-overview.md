# 01 — Overview of SD in S/4HANA 2025

## Sub-modules

Sales & Distribution on S/4HANA 2025 is organised into the following
sub-modules:

| Sub-module | Scope                                                                  | Primary tables              |
| ---------- | ---------------------------------------------------------------------- | --------------------------- |
| SD-MD      | Master data — customer (BP), material, output determination             | `BUT000` (BP), `MARA`/`MARC` |
| SD-SLS     | Sales — inquiry, quotation, sales order, scheduling agreement          | `VBAK`, `VBAP`, `VBKD`       |
| SD-SHP     | Shipping — delivery, picking, packing, goods issue                       | `LIKP`, `LIPS`, `VBUK`/`VBUP`|
| SD-BIL     | Billing — customer invoice, credit / debit memo, cancellation           | `VBRK`, `VBRP`              |
| SD-FTT     | Foreign Trade / Taxes — export, customs, tax determination               | `EIKP`, condition records   |
| SD-CAS     | Sales Support — complaint, sales summary                                | `VBAK` (case type), `VBSEGS` |
| SD-FTT-CR  | Credit Management — credit exposure, credit scoring, credit control     | `UKMBP`, `UKM_CREDIT_SGMNT` |

## The Document Flow

SD's defining feature is the **document flow** — a chain that links
preceding documents to following ones. Every reference between documents
is recorded so you can trace from a quotation through to the invoice:

```
Inquiry (QT)  →  Quotation (QT)  →  Sales Order (OR)
                                          ↓
                                    Delivery (LF)
                                          ↓
                                    Picking / Packing
                                          ↓
                                    Goods Issue (GI)
                                          ↓
                                    Billing Document (RE)
                                          ↓
                                    Customer Invoice (FI-AR)
```

Transactions `VA03` / `VF03` / Fiori `F0857` *Display Document Flow*
let you navigate the chain in both directions.

## Organisational Levels

The SD document carries four critical organisational fields:

| Org level             | Field     | Purpose                                            |
| --------------------- | --------- | -------------------------------------------------- |
| Sales organisation    | `VKORG`   | Company / regional sales unit                      |
| Distribution channel  | `VTWEG`   | Channel: direct sales, wholesale, retail, internet  |
| Division              | `SPART`   | Product line grouping (electronics, services, etc.)|
| Sales office          | `VKBUR`   | Sales office responsible for the deal              |
| Sales group           | `VKGRP`   | Salesperson / team                                 |

The combination `VKORG / VTWEG / SPART` is the **sales area** — every
master record (customer, material, pricing) is maintained at this level.

## Customer Master — Business Partner Model

Like vendor, the **customer master is a Business Partner (BP)** on
S/4HANA 2025. The role `FLCC00` (or `FLCC01`) flags the BP as a
customer. Legacy `KNA1` / `KNVV` are still generated on read for
backward compatibility but should not be written to directly.

| Authoring tool | Transaction | Fiori App |
| -------------- | ----------- | --------- |
| SAP GUI (compat)| `BP`       | —         |
| Fiori          | —           | `F1062` (Maintain Business Partner) |

## Pricing Condition Technique

Pricing in SD is built on **conditions**. Each condition is a record
in `KONH` / `KONP` / `KONV`, evaluated by a **pricing procedure**
(`T683` / `PR00` etc.). Typical condition types:

| Cond type | Use                                                  |
| --------- | ---------------------------------------------------- |
| `PR00`    | Base price                                           |
| `K004`    | Material discount                                    |
| `K005`    | Customer discount                                    |
| `K020`    | Price group discount                                 |
| `K029`    | Customer / material discount                         |
| `KF00`    | Freight surcharge                                    |
| `MWST`    | Sales tax                                            |
| `HF01`    | Cash discount (header level)                          |

Condition records are maintained via `VK11` / `VK12` / `VK13`
(classic) or Fiori `F4001` *Manage Prices* (preferred on 2025).

## Output Determination

Outputs (print, email, EDI, XML) are determined from the **business
object** (sales order, delivery, billing) using condition technique:

- `VV11` / `VV12` / `VV13` (legacy) or Fiori output management apps
- Channels: print (`NAST`-based), email, EDI, BRF+ rules

On S/4HANA 2025, **output management via BRF+** (`F2170`) is the
recommended approach for new implementations.

## Integration Touchpoints

| Integration        | Trigger in SD                       | Effect                                      |
| ------------------ | ----------------------------------- | ------------------------------------------- |
| FI — Billing       | `VF01` / Fiori `F1066`              | Customer revenue, tax, AR posted in `ACDOCA`|
| MM — Goods Issue   | `VL02N` w/ `POD` or auto            | Stock out → reduces inventory in `MATDOC`   |
| EWM — Outbound     | `VL10B` create + wave               | EWM picks / packs / ships; returns GI to SD |
| PP — Make-to-Order | Sales order w/ production item cat. | PP creates planned / production order       |
| CO-PA — Profitability | Billing / settlement run         | CO-PA line updated from `ACDOCA`            |
| TM — Transportation | Delivery w/ TM active              | TM plans freight, updates delivery          |

## S/4HANA 2025-Specific Notes

- **Business Partner** is mandatory for customers (FLCC00 role).
- **Output management via BRF+** replaces most `NAST` flows in greenfield
  implementations.
- **Fiori apps** for sales order creation (e.g. *Create Sales Orders*
  `F1873`, *Create Sales* `F0857`), delivery (e.g. *Outbound Logistics*
  `F3002`), and billing (e.g. *Create Billing Documents* `F1066`)
  replace most SAP GUI usage.
- **CDS views** `I_SalesOrderItem`, `I_BillingDocumentItem` are the
  canonical OData release for SD entities.
- **Credit management** runs as a separate workflow (`UKM_*`) integrated
  with order release; `VA01` blocks when the credit exposure exceeds the
  limit.

## What's NOT covered here

- Warehouse execution detail (waves, RF, slotting) — see EWM skill
- Transportation management detail (routing, freight orders) — see TM skill
- Detailed credit scoring model tuning — see FSCM credit management skill
- Condition extension / copy-control table internals
