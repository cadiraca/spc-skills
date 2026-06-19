# 01 — Overview of PP in S/4HANA 2025

## Sub-modules

Production Planning on S/4HANA 2025 is organised into the following
sub-modules:

| Sub-module | Scope                                                                  | Primary tables              |
| ---------- | ---------------------------------------------------------------------- | --------------------------- |
| PP-MD      | Master data — BOM, routing, work center, production version             | `STKO`/`STPO`, `PLKO`/`PLPO`, `CRHD`/`CRTX`, `MKAL` |
| PP-MRP     | Demand / supply planning — PIR, MRP, planned orders                    | `PBIM`/`PBED`, `PLAF`, `MDTB`|
| PP-SFC     | Shop Floor Control — production orders, confirmations, GI, GR          | `AUFK`, `AFKO`, `AFPO`, `AFRU`|
| PP-REM     | Repetitive Manufacturing — master / production / reporting lines        | `SAKO`, `RESB` (line), `LMPLA`|
| PP-PI      | Process Industries — PI sheets, master recipes, batch records           | `PLMK`/`PLMW`, `MHIO`/`MHAEU`|
| PP-BD      | Basic Data — production scheduling, capacity planning, sequencing       | `KBED`, `KBKO`, `MDSO`       |

## Master Data Objects

### Bill of Materials (BOM)

The BOM (`STKO` header, `STPO` items) lists the components required
to build a finished or semi-finished product. Each item carries:

- Item number (`POSNR`)
- Component material (`IDNRK`)
- Quantity (`MENGE`) + UoM (`MEINS`)
- Scrap (`AUSSCH`) — percent or absolute scrap
- Operation reference (`VORNR`) — at which operation the component
  is consumed
- Item status (`POSTP`) — stock item, variable-size item, text item,
  document item

A material can have multiple BOMs (alternative BOMs) selected via the
**production version**.

### Routing

The routing (`PLKO` header, `PLPO` operations / `PLFL` sequences)
describes **how** the product is built. Each operation carries:

- Work center (`ARBID`)
- Operation text (`LTXA1`)
- Standard values: setup time, machine time, labor time, interoperation time
- Control key (`STEUS`) — flag for goods receipt, time ticket, GR
  check
- Cost center / activity type for costing
- Component assignment (pulls BOM items into the order's `RESB`)

### Work Center

The work center (`CRHD` header, `CRTX` text, `CRCO` cost-center link)
represents a physical or logical production resource (machine, line,
bench). It carries:

- Standard value key (formula for setup / machine / labor)
- Capacity (formula, available capacity per period)
- Cost center for activity price / allocation

### Production Version

The production version (`MKAL`) ties together **a specific BOM** and
**a specific routing** for a material at a plant. When MRP creates a
planned order, it picks one production version (usually the one valid
on the order's basic start date). This makes the production version
the master data anchor for production orders.

## Planning Strategies

The strategy group in the material master (`MARC-STRGP`) drives the
planning strategy:

| Strategy | Use                                            | Demand driver             |
| -------- | ---------------------------------------------- | ------------------------- |
| `10`     | Make-to-stock                                  | Planned independent reqs  |
| `20`    | Make-to-order (assembly)                       | Sales order               |
| `25`    | Make-to-order (no assembly stock allowed)      | Sales order               |
| `30`    | Make-to-stock, planning w/ final assembly      | Sales order consumes PIR  |
| `40`    | Make-to-order (MTO w/ planning)                | Sales order + PIR copy    |
| `50`    | Planning w/ planning material                  | Forecast over planning mat|
| `60`    | Make-to-order (gross requirements planning)    | Sales order               |
| `70`    | Make-to-stock w/ stock ID                      | PIR-driven                |
| `80`    | Production by lot size (discrete / REM)        | PIR-driven                |

## MRP Live

`MD01N` runs **MRP Live** — the HANA-native planning engine. Key
differences vs. classic MRP (`MD01`):

- Plans in HANA in-memory — orders of magnitude faster
- Supports netting at the **storage location** level (with
  `MARC-LGFSB` or planning file entries)
- Net requirements calculated against the **Universal Journal** for
  any FI-driven consumption
- Replaces classic MRP for new implementations

The classic MRP engine (`MD01`) is deprecated; do **not** use it in
greenfield on S/4HANA 2025.

## Production Orders

The production order (`AUFK` + `AFKO` order header + `AFPO` order item
+ `RESB` reservation + `AFRU` confirmations + `AFFL` order log) is the
central SFC object. Its lifecycle:

1. Created (`CO01`) — **CRTD**
2. Released (`CO02`) — **REL** (planned order → production order)
3. Printed (`CO04` or shop floor papers) — distributed to operations
4. Confirmations posted (`CO11N` / `CO15N`) — **CNF** then **PCNF**
5. Goods receipt posted (`MIGO` w/ ref or `CO15N` backflush) — **GR**
   then **PDLV**
6. Technically complete (`CO02`) — **TECO** (no more confirmations)
7. Closed (`CO02`/settlement run) — **CLSD** (costs settled, stock
   posted, variances cleared)

## Integration Touchpoints

| Integration        | Trigger in PP                       | Effect                                  |
| ------------------ | ----------------------------------- | --------------------------------------- |
| MM — Component GI  | Order confirmation w/ backflush OR explicit `MIGO 261` | Stock out via `MATDOC`          |
| MM — Finished GR   | Order GI (`MIGO 101` or backflush)  | Stock in of finished product            |
| SD — Make-to-Order | `VA01` w/ MTO item category         | Planned / production order tied to SO   |
| FI — Goods Receipt | Production order GR                 | Stock account + WIP/COGS posting in `ACDOCA` |
| QM — Inspection    | QM active on order / material       | Inspection lot on GR; UD triggers stock |
| PM — Maintenance   | Work center w/ PM object            | Maintenance order for downtime          |
| HCM — Time Tickets | Confirmation via PP-PDC              | Wage type posting to employee           |

## S/4HANA 2025-Specific Notes

- **MRP Live** (`MD01N`) is the recommended planning engine.
- **Universal Journal** (`ACDOCA`) holds production cost flows —
  `MLIT`-style settlement into `CO-PA` is direct, no `COSS`/`COSP`.
- **Production cost collector** for REM is unchanged in concept but
  reads from `MATDOC` and `ACDOCA`.
- **Fiori apps** cover most production scenarios: *Monitor Production
  Orders* (`F2027`), *Confirm Production Order* (`F2132`), *Monitor
  Material Coverage* (`F1072`), *Manage Bill of Material* (`F2424`),
  *Manage Routing* (`F2426`).
- **Embedded analytics** based on CDS views (`I_ProductionOrder`,
  `I_BillOfMaterialItem`) replace most of the legacy `MC*` info
  structures.
- **Output management via BRF+** for shop floor papers replaces
  Smart Forms in greenfield.

## What's NOT covered here

- Repetitive manufacturing detail (REM line loading, backflushing,
  pull lists) — see PP-REM skill
- Process industry specifics (PI sheets, recipe management, batch
  genealogy) — see PP-PI skill
- Detailed capacity planning & leveling — see PP-BD / PP-CRP skills
- Detailed costing run / standard cost estimate — see CO-PC skill
