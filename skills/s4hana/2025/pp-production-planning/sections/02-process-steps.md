# 02 — Process Steps (PP, S/4HANA 2025)

---

## Process 1 — Make-to-Stock (MTS) Production

Demand is forecast / planned. Stock is replenished to the warehouse.

**Outcome:** finished goods in stock; cost object settled.

### Setup

1. **Material master** with strategy `10` (or `30`) at plant / sales
   view.
2. **BOM (`CS01`)** with all components and operation links.
3. **Routing (`CA01`)** with work centers, standard values, control
   keys (incl. `PP01` for backflush).
4. **Production version (`C223`)** combining the BOM and routing.

### Planning

5. **Planned independent requirements (`MD61`)** — forecast over a
   horizon; save and possibly consume via strategy `30`.
6. **MRP run (`MD01N`).** System calculates net requirements, creates
   planned orders (`PLAF`) referencing the production version.
7. **Convert planned order → production order (`CO05` / `MD16` /
   Fiori `F2027`).** Selects the production version valid on the
   basic start date.

### Execution

8. **Release production order (`CO02`)**. Status moves to **REL**;
   shop floor papers can print.
9. **Distribute shop floor papers (`CO04`)** — operations, time
   tickets, goods receipt slip, picking list.
10. **Time confirmation (`CO11N`)** for each operation: actual setup,
    machine, labor, interoperation, and yield / scrap.
11. **Component goods issue (`CO15N` backflush or `MIGO` movement
    type `261`)** — by reference to the order. **Backflush** uses
    control key `PP01` on the routing operation to consume
    components per the BOM at the operation.
12. **Goods receipt (`CO15N` backflush or `MIGO` movement type
    `101`)** — finished product in stock; order moves to **PDLV**.
13. **Technical completion (`CO02`)** — `TECO`. No more confirmations
    accepted.
14. **Variance settlement (`CO88` or settlement rule)** — order
    settled to cost center / cost object; variances clear via
    `ACDOCA`.

---

## Process 2 — Make-to-Order (MTO) Production

Each sales order triggers its own production order.

**Outcome:** finished goods produced for the specific sales order.

1. **Sales order (`VA01` item category e.g. `TAC`).** Item category
   drives the **planned order** with sales-order reference.
2. **MRP run** (or auto-creation) — system converts the planned order
   into a **production order with sales-order reference**.
3. **Execute as in MTS (steps 8–14 above)**, but with the sales order
   reference carried in the order master (`AUFK-KDAUF` / `AUFK-KDPOS`).
4. **Delivery / goods issue to customer** uses the **order's
   stock** (special stock `E`), not free stock.

---

## Process 3 — Repetitive Manufacturing Backflush

High-volume production with minimal reporting overhead.

**Outcome:** daily backflushes post GI / GR automatically.

### Setup

1. **Repetitive manufacturing profile** on the material / plant.
2. **Production line / master** (`SAKO` via `MF50`) — defines the
   **backflush period** (e.g. daily).
3. **Production version** (`C223`).
4. **Cost collector** (`KKF6`) — collects costs at the line level.

### Daily / period execution

5. **Pull list** is generated (if rem-backflush is manual: `MF61`).
6. **Backflush run** (`MF50` / `MFN1` / Fiori `F2132`):
   - Components posted out automatically per the BOM, scaled by
     the planned vs. actual quantity.
   - Finished product posted in automatically per the routing yield.
7. **Cost collector updated**; variances flow to `ACDOCA`.

---

## Process 4 — Production Order Settlement

When an order is **PDLV** (delivered) and **TECO** (technically
complete), costs must settle.

1. **Check settlement rule (`CO02` → *Settlement*).** Receiver is
   typically:
   - Cost center (`KSML` from work center) for internal orders
   - **Sales order** (for MTO)
   - WBS element (project orders)
   - Profitability segment (CO-PA)
2. **Check costing status (`CKMC`)** — order must have actual costs
   valued and settled.
3. **Settlement run (`CO88`).** System calculates variances:
   - **Production variances** (price / input / mix / yield)
   - **Surcharges** (overhead)
4. **Variances posted** via `ACDOCA` to the settlement receiver.

---

## Process 5 — Subcontracting

A vendor produces a semi-finished good using components you provide.

**Outcome:** components shipped to vendor; vendor adds value; finished
goods returned.

1. **Subcontracting PO (`ME21N` item category `L`).** Components
   listed in the BOM are auto-exploded into PO items (or via
   `ME2O`).
2. **Components delivery to vendor (`MIGO` movement type `541`).**
   Special stock `O` (subcontracting) at the vendor.
3. **Vendor produces** (out of SAP's sight).
4. **Goods receipt from vendor (`MIGO` movement type `101` w/ PO
   ref).** System auto-issues the components from special stock `O`
   to consume; finished product received at standard cost; variance
   posted.
5. **Vendor invoice (`MIRO`).** Settles against the PO.

---

## Process 6 — Phantom Assembly / Sub-BOM

A BOM item is itself a BOM — used in modular assemblies without
creating a WIP layer for the phantom.

1. **Mark the component as phantom (`MARC-KZKFG = X` or material
   type `PHAN`).**
2. **MRP and production orders** automatically explode the phantom
   and combine components into the parent order; no separate order
   is created for the phantom.

---

## Process 7 — Order Change Management

Handle late engineering changes on a released order.

1. **Order status check (`CO03`).**
2. **If in early status (`CRTD`, `REL`):** change via `CO02`. Order
   is re-costed.
3. **If in execution (`CNF`, `PCNF`, `GR`, `PDLV`):**
   - Use **engineering change management** — order is **closed**
     (`CO02` → *Close*) and a new order is **forked** via
     `CO01` with reference to the original.
   - Confirmations on the original carry over; new order picks up
     remaining quantity.
4. **Settle and close both orders.**
