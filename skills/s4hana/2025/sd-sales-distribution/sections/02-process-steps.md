# 02 — Process Steps (SD, S/4HANA 2025)

---

## Process 1 — Standard Order-to-Cash

The most common SD flow. Customer places an order, you pick, ship,
bill, and post the receivable.

**Outcome:** stock out, customer invoice posted in FI.

1. **Sales order entry (`VA01` / Fiori `F0857` — *Create Sales Orders*).**
   - Customer, sales area, material, qty, delivery date.
   - Pricing runs automatically: base price + discounts + taxes.
   - Credit check: if `UKM` is active, system checks credit exposure;
     may block or set a workflow hold.
   - Incompletion log: review and resolve `V-03` or `VA03` shows
     status.
2. **Order release** (`VKM1` — collective release of blocked orders, or
   the `UKM` workflow). Forced order types / reason checks trigger here.
3. **Delivery creation (`VL10B` — *Create Deliveries* / Fiori `F3002`
   — *Outbound Logistics*).** Reference the sales order; the system
   proposes picking quantity, batch (if applicable), serial numbers.
4. **Picking:**
   - WM / EWM handoff — see respective skills. From the SD side,
     `VL02N` → *Pick* tab confirms the WM/EWM confirmation.
5. **Packing (`VL02N` → *Pack*).** Create handling units (HUs) from
   packaging specification or manually.
6. **Post goods issue (`VL02N` — *Post Goods Issue* / Fiori `F3002`).
   System posts:** stock out (`MATDOC`), cost of goods sold → revenue
   side effect.
7. **Billing (`VF01` / Fiori `F1066` — *Create Billing Document*).**
   Reference the delivery (or the order directly for service items).
   Pricing is copied from the order; tax recalculated; the accounting
   document is posted (see FI skill §02.2).
8. **Output:** invoice / delivery note emailed via output management.

---

## Process 2 — Returns (Customer → Vendor)

Customer sends goods back. Two main paths depending on whether the
original billing is referenced.

**Outcome:** reverse the customer invoice, restore stock.

### 2a. Returns Order (most common — complex returns)

1. **Returns order (`VA01` w/ doc type `RE`).** Reference the original
   invoice; the system proposes items, quantities, reason for return.
2. **Returns delivery (`VL01N` w/ ref to returns order, doc type `LR`).**
3. **Goods receipt of returned material (`VL02N` → *Post Goods Receipt*).**
   Stock returns to inventory (or to a returns stock block, depending
   on configuration in `OMRM` / `OMWC`).
4. **Returns billing (`VF01` w/ doc type `S1` / `G2`).** Credit memo
   to the customer; reverses the original AR document in `ACDOCA`.
5. **Quality inspection** — if the material is unusable, scrap with
   `MIGO` movement type `551` referencing the inspection lot.

### 2b. Credit Memo Request → Credit Memo (no physical return)

For pricing disputes / goodwill / invoice corrections.

1. **Credit memo request (`VA01` doc type `CR`).** Reference invoice.
2. **Release credit memo request.**
3. **Create credit memo (`VF01` doc type `S1`).** Posts AR reversal.
4. **Send credit memo to customer.**

---

## Process 3 — Make-to-Order Sales with Production Trigger

Customer order drives a production order. Sales and production are
tightly coupled.

1. **Sales order (`VA01`) w/ item category `MTO` (e.g. `TAC` for
   configurable material).** The system checks `MTS / MTO` strategy
   from material master sales view 1 (`MTVFP`).
2. **MRP / production planning:**
   - Sales order creates **planned order** in PP.
   - `MD01N` (MRP Live) converts the planned order to a
     **production order**.
3. **Production execution (PP skill §02).** Goods issue of components
   and goods receipt of finished product.
4. **Delivery from production stock** — once the production order has
   its `DLV` date met, delivery can be created.
5. **Bill and post as usual** — same as Process 1.

---

## Process 4 — Third-Party Sales

You never own the stock. PO to a third party for direct shipment to
your customer.

1. **Sales order (`VA01` item category `TAS`).** No ATP check; stock
   not reserved from your own inventory.
2. **Purchase requisition / PO** is automatically created with
   reference to the sales order (item category `ZPC` or `Y` in
   purchasing).
3. **Vendor ships to customer** (vendor's delivery / ASN inbound).
4. **Goods receipt** at customer's cost — typically `MIGO` movement
   type `161` for "goods receipt, no stock update" (one-side stock
   update via `ACDOCA` cost line).
5. **Invoice from vendor** (`MIRO` w/ PO ref) — your payable posted.
6. **Invoice to customer** (`VF01`) — your receivable posted.
7. **Margin** is the difference between the two invoices.

---

## Process 5 — Consignment Fill-Up / Issue

Stock sits at customer's site but still legally yours.

### Fill-up (you deliver to consignment stock)

1. **PO w/ item category `K`.** Delivery to customer warehouse
   **without** invoicing.
2. **Goods issue from own stock → consignment stock** (`MIGO` movement
   type `631`, or sales-side `RE` + consignment flag).
3. **Stock value** still on your books, parked under consignment
   special stock (E).

### Issue (customer consumes consignment stock)

1. **Consignment issue** — sales order w/ item category `KEK` or
   `KESC`; picks from consignment stock; goods issue posts consumption.
2. **Billing** triggered after consumption (typical auto-billing
   once a month, or upon consumption posting).
3. **Receivable** posted against customer at agreed price.

---

## Process 6 — Free-of-Charge Delivery

Gift / sample / replacement — no billing, but accounting impact.

1. **Sales order (`VA01` doc type `FD` / item category `ZFN`).**
   Pricing procedure that has no `PR00` line.
2. **Delivery / goods issue** as usual.
3. **Material valuation** posted to a defined cost / G/L account
   (often a marketing or cost-of-sales account) via account
   determination in the pricing procedure or item category.
4. **No customer invoice** — but a delivery note is generated.
