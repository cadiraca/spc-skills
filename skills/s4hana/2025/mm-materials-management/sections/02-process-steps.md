# 02 — Process Steps (MM, S/4HANA 2025)

---

## Process 1 — Standard Procure-to-Pay (PO → GR → Invoice)

The bread-and-butter MM flow. Each step produces documents that the next
step references.

**Outcome:** goods in stock, vendor payable posted, FI document created.

1. **Purchase requisition (optional):**
   - SAP GUI `ME51N` (create) / Fiori `F1066` (Manage Purchase Orders
     via requisition tile).
   - Specify material, quantity, delivery date, plant, source if known.
   - Use **MRP-driven PRs** (created automatically by `MD01N`) when
     possible — manual PRs are for spot needs.
2. **Convert PR to PO:**
   - `ME21N` / Fiori `F1066` — *Manage Purchase Orders*.
   - Pick source from info record (`ME13`) or quote (`ME49`).
   - Confirm price, terms, schedule lines. Save.
3. **Send PO to vendor:**
   - Output via email, print, or EDI (`ORDERS` IDoc / cXML PunchOut).
   - Output triggers from `MEDRUCK` or output management.
4. **Goods receipt:**
   - `MIGO` (movement type `101` for PO-based GR) or Fiori `F1075`.
   - Reference the PO, scan / enter delivery note data.
   - Optionally create an inspection lot (movement type `101` + QM
     active).
   - On save, the system posts: stock debit, GR/IR credit in `ACDOCA`.
5. **Invoice verification:**
   - `MIRO` / Fiori `F0858` — *Manage Supplier Invoices*.
   - Reference PO; the system proposes the unmatched ERl amount using
     PO price + GR quantity + tax code.
   - Tolerance checks (`OMR6`) trigger hold / warning / block.
   - Post: vendor credit, GR/IR debit, tax split (see FI skill §02.1).
6. **Payment:** runs from FI (`F110`) — MM does not directly trigger
   payment, but the cleared invoice is consumed by the FI payment run.

**Resulting documents:** PO (`EKKO`/`EKPO`) → GR material document
(`MKPF`/`MSEG`, persisted to `MATDOC`) → invoice doc (`RBKP`/`RSEG`) →
payment doc (FI).

---

## Process 2 — Goods Issue for Production Order

Backflushing consumption to a production order from PP.

**Outcome:** consumption posted, cost object updated in CO.

1. **Confirm production order (PP, `CO15N` / Fiori `F1080`).** If the
   order is set to *automatic goods receipt*, the system also posts GR
   for the finished product.
2. **Goods issue (`MIGO` movement type `261` — production consumption,
   or Fiori `F1075`).** Reference the production order.
3. **System posts:** consumption lines debited from raw-material stock,
   credited to WIP / cost object on the order.
4. **Verify (`MB52`)** — confirm stock decreased at the storage
   location as expected.

---

## Process 3 — Stock Transfer (Plant-to-Plant)

Moving material between two plants (one-step or two-step).

**Outcome:** stock at source plant decreased, stock at destination
plant increased.

1. **One-step transfer (`MIGO` movement type `301`):** single document
   posts both the outbound GI and inbound GR simultaneously.
2. **Two-step transfer (`MIGO` movement type `303` then `305`):** used
   when stock is in transit; first step issues to "in-transit" stock,
   second step receives at destination plant when goods arrive.
3. **With delivery** (`VL10B` create, `LF` → `GI`): let WM/EWM handle
   the physical movement.

---

## Process 4 — Physical Inventory (Counting + Posting)

The periodic wall-to-wall or cycle-count activity.

**Outcome:** book stock adjusted to actual count; differences posted.

1. **Create PI document (`MI01` / Fiori `F4313` — *Create Physical
   Inventory Document*).** Specify plant, storage location, and
   reason (cycle count, ad-hoc).
2. **Print count sheets (`MI21`)** or distribute via RF device.
3. **Enter counts (`MI04` / Fiori `F4314`).** Record counted quantity.
4. **Post differences (`MI20` / Fiori `F4315`).** System calculates the
   delta vs book stock and posts an inventory diff document (movement
   type `701 / 702`).
5. **Review** — `MB52` per storage location; verify the diff reasons
   (`MB01` reason) line up with the explanation log.

---

## Process 5 — Returns to Vendor (Reverse Logistics)

Sending received goods back to the vendor.

1. **Identify returnable items** — typically discrepancies from inbound
   goods inspection.
2. **Create return delivery (`MIGO` movement type `122`)** with PO
   reference.
3. **Post Goods Return** — system reverses the original GR and clears
   the GR/IR if no invoice was posted yet.
4. **If invoice already posted:** issue a credit memo through the
   vendor invoice side (`FB60` with reason *Return*) and request
   refund or debit memo.

---

## Process 6 — MRP Run (Classic and Live)

Planning supply against demand.

**Outcome:** planned orders (or purchase requisitions) created.

1. **Single-item, single-level (`MD02`)** — debug a specific material
   quickly.
2. **Multi-level (`MD01`)** — full regenerate. With classic MRP this
   is heavy; **MRP Live** (`MD01N`) runs in HANA and is much faster.
3. **Consumption-based planning** (`MD04` to review, `MD01` to run).
4. **Convert planned orders:** SAP GUI `MD16` (planned order → PR /
   PO); use Fiori `F1066` for batch conversion.
5. **Monitor exceptions (`MD07` / Fiori `F1072` — *Monitor Material
   Coverage*).**

---

## Process 7 — Vendor Master Maintenance

The BP-side master data process.

1. **Create BP (`BP` transaction, role *FLVN00* — vendor):**
   - General data (name, address, language)
   - Company code data (reconciliation account, payment terms, sort
     key)
   - Purchasing data (order currency, terms of payment, GR-based IV)
2. **Block / unblock vendor** (`BP` → *Block* function) when in
   dispute.
3. **Mark for deletion** (`BP` → *Mark for Deletion*) with reason and
   deletion flag.

> **Custom developments should never write to legacy vendor tables
> (`LFA1` etc.) directly.** Always use BP APIs (e.g. `CVI_EI_INBOUND_*`)
> or the relevant OData service (`API_BUSINESS_PARTNER`).
