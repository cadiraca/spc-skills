# 01 — Overview of MM in S/4HANA 2025

## Sub-modules

Materials Management on S/4HANA 2025 is organised into the following
sub-modules:

| Sub-module | Scope                                                                | Primary tables               |
| ---------- | -------------------------------------------------------------------- | ---------------------------- |
| MM-MD      | Master data — material, vendor (BP), purchasing info records         | `MARA`, `MARC`, `MARD`, `LFA1` (now via `BUT000`/`CVI`) |
| MM-PUR     | Purchasing — PR, RFQ, PO, contract, scheduling agreement, source list | `EBAN`, `EBKN`, `EKKO`, `EKPO` |
| MM-IM      | Inventory Management — goods movement, batch, stock type, HU          | `MARD`, `MCHB`, `MKPF`, `MSEG` |
| MM-IV      | Invoice Verification — PO/GR-based IV, blocking, GR/IR               | `RBKP`, `RSEG`               |
| MM-IS      | Information Systems — LIS / SQR / drilldown reports                  | `S012…S091`                  |
| MM-CBP     | Consumption-Based Planning / MRP                                    | `MARC`, `PLAF`, `MDTB`       |
| WM / EWM   | Warehouse Management handoff                                          | `LQUA`, `LVS_WORK` (WM) → `LGN*` (EWM) |

## Material Master Structure

The material master is segmented by **organisational levels**:

| Org level      | Field               | Example                          |
| -------------- | ------------------- | -------------------------------- |
| Client         | `MANDT`             | 100                              |
| Company code   | `BWKEY` (valuation) | 1000                             |
| Plant          | `WERKS`             | 1000                             |
| Storage location | `LGORT`           | 0001                             |
| Sales org / distr channel / division | `VKORG`/`VTWEG`/`SPART` | 1000 / 10 / 00 |

Each level unlocks additional views. On S/4HANA 2025 the Fiori app
**Manage Product Master** (`MM01` equivalent, app ID `F1605`) is the
preferred authoring tool for plant / storage location data; legacy
SAP GUI `MM01` is still supported but moved to compatibility mode for
many custom developments.

## Vendor Master — Business Partner Model

S/4HANA 2025 enforces the **Business Partner (BP)** model. There is no
longer a separate vendor master table — vendor data lives in
`BUT000` (general data), `BUT_IDNUMBER`, `CVI_*` (Customer-Vendor
Integration). The legacy `LFA1` / `LFB1` / `LFM1` views are generated
on read from BP.

| Authoring tool | Transaction | Fiori App |
| -------------- | ----------- | --------- |
| SAP GUI (compat) | `BP`      | —         |
| Fiori          | —           | `F1062` (Maintain Business Partner) |

A vendor must have the BP role *FLVN00* (or *FLVN01*) assigned before
purchasing documents can be created.

## Purchasing Org Levels

A purchasing document carries:

- **Purchasing organisation** (`EKORG`) — responsible for purchasing
  activities; usually assigned to one company code
- **Purchasing group** (`EKGRP`) — the buyer / team responsible
- **Document type** (`BSART`) — controls screen layout (NB = standard PO,
  ZUB = stock transport, ZRV = returns)
- **Item category** (`PSTYP`) — standard (`0`), stock transport (`U`),
  service (`9`), consignment (`K`), sub-contracting (`L`)

## Inventory Data Model — S/4HANA Simplification

S/4HANA collapses inventory tables:

- `MARC` / `MARD` still exist (material / plant / storage location)
- Special stock quantities (E / K / Q / V / W) are columns on
  `MARD` rather than separate tables (`MSSA`, `MSLB`, …)
- The **`MATDOC`** table is the new universal goods-movement ledger;
  `MKPF` + `MSEG` still readable but write-only through MATDOC.

If you build a custom report, **read from `MATDOC`** and aggregate;
avoid reading from `MSEG` for production scenarios.

## Integration Touchpoints

| Integration        | Trigger in MM                       | Resulting effect                          |
| ------------------ | ----------------------------------- | ----------------------------------------- |
| FI — Goods Receipt | `MIGO` w/ PO reference              | GR/IR line posted in `ACDOCA`             |
| FI — Vendor Invoice| `MIRO`                              | Vendor liability + GR/IR clear in `ACDOCA`|
| SD — Sales Order   | Stock for sales order                | SD reads `MARC-MTVFP` for availability    |
| PP — Production    | Goods issue to order                 | Consumption posts back to PP cost object  |
| EWM — Outbound     | Delivery + wave                      | EWM picks → posts GI in MATDOC            |
| QM — Inspection    | GR with inspection lot               | QI lot created, UD triggers stock posting |

## S/4HANA 2025-Specific Notes

- **MRP Live** (`MD01N` / Fiori `F1066`) is the recommended planning
  engine; classic MRP is deprecated for new implementations.
- **Fiori apps** cover most MM master-data and transactional scenarios
  (e.g. *Manage Purchase Orders* `F1066`, *Manage Purchase Contracts*
  `F3157`, *Monitor Material Coverage* `F1072`).
- **PDF-based forms** via Adobe Document Services replace Smart Forms
  for purchase orders, GR slips, etc.
- **Business Partner integration** is mandatory — direct load to
  `LFA1` is no longer supported.
- **APO / DP-SNP** is replaced by IBP (Integrated Business Planning);
  if planning comes up, raise that distinction explicitly.

## What's NOT covered here

- Warehouse execution detail (waves, slotting, RF) — see EWM skill
- Detailed QM inspection plans and UD codes — see QM skill
- Output management configuration (`NACE`)
- Batch derivation / classification specifics
