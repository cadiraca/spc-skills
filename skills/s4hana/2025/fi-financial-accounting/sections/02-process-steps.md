# 02 — Process Steps (FI, S/4HANA 2025)

Each process below is end-to-end. Steps are numbered; transaction codes in
backticks (`F-02`) are SAP GUI, IDs like `F0859` are Fiori app IDs.

---

## Process 1 — Vendor Invoice Posting (with PO reference)

The most common FI-AP flow. A goods receipt already exists in MM, and the
incoming vendor invoice clears the GR/IR account.

**Outcome:** vendor liability recognised, GR/IR cleared, tax posted.

1. **Receive the invoice (paper/email/EDI).** Confirm PO number, amount,
   tax code, and payment terms from the document.
2. **Optional pre-check (Fiori `F0858` — *Manage Supplier Invoices*).**
   Use the *Simulate Posting* action to validate the document will post
   to the expected accounts.
3. **Post the invoice (SAP GUI `MIRO` or Fiori `F0858`).**
   - Enter PO number → system proposes goods-receipt-based invoice
     verification (3-way match).
   - Confirm quantity, amount, and tax code on the *Invoice* tab.
   - Park with `Document Parking` (`F-65`) if approval is required, or post
     directly with `Post`.
4. **Verify the document.**
   - Display document (`FB03`) — confirm GL accounts, tax code, and that
     GR/IR is debited and the vendor is credited.
   - Check the *Line Items* view: GR/IR debit, vendor credit, tax split
     between input-tax and expense.
5. **Release parked documents (if used):** Fiori `F0857` — *Manage Parked
   Journal Entries* — complete the approval workflow.

**Resulting `ACDOCA` lines (typical):**

| Account           | Debit  | Credit | Note                          |
| ----------------- | ------ | ------ | ----------------------------- |
| GR/IR (stock acct)| 100.00 |        | Cleared                       |
| Input tax         |  10.00 |        | Tax code input                |
| Vendor            |        | 110.00 | Net payable (incl. tax)       |

---

## Process 2 — Customer Invoice (Billing) → AR Recognition

A sales order is billed and the resulting accounting document hits AR and
revenue.

**Outcome:** customer receivable, revenue, and tax posted.

1. **Billing document creation (SAP GUI `VF01` / Fiori `F1066` —
   *Create Billing Document*).** Reference the delivery (`LF`); the system
   pulls pricing, tax, and account determination from the customer /
   material master.
2. **Release to accounting.** The billing document generates an
   accounting document with revenue, tax, and AR lines in `ACDOCA`.
3. **Display the accounting document (`FB03`).** Confirm:
   - Revenue account (from customer-pricing-derived account key `ERL` /
     `ERF` / `ERV`).
   - Tax account (from tax code).
   - Customer sub-ledger reconciliation account (from customer master
     reconciliation account field).
4. **Optional output:** send the billing document to the customer by
   email or print via output management (`NACE`).

---

## Process 3 — Outgoing Payment (Manual or via Payment Run)

Clears open customer/vendor items against a house bank.

**Outcome:** cleared AR/AP items, bank account posted.

1. **Run payment program:**
   - **Automatic:** transaction `F110` (AP + AR), or Fiori
     `F0853` — *Manage Automatic Payments*. Configure proposal
     parameters (run date, company code, payment method, house bank).
   - **Manual:** transaction `F-58` (outgoing payment) or `F-30`
     (customer incoming).
2. **Review the payment list** before execution; remove or block
   problematic items.
3. **Execute the payment run.** The system generates a payment
   document (`REGUH` / `REGUP`) and a corresponding accounting document.
4. **Bank reconciliation (optional automated step):** electronic bank
   statement (`FF_5` or app `F3073`) reconciles the outbound payment to
   the bank statement line, clearing the bank sub-ledger.

---

## Process 4 — Asset Acquisition + Depreciation Run

Set up a fixed asset, post the acquisition, and run periodic
depreciation.

**Outcome:** asset capitalised, depreciation expense posted.

1. **Create the asset master (`AS01` / Fiori `F1561` — *Create Fixed
   Asset*).** Specify asset class, company code, useful life,
   depreciation key, and cost center / WBS element.
2. **Post acquisition with vendor (FI-AA linked to FI-AP).**
   - From MM: goods receipt against a PO with item category that
     triggers asset posting (item category `N` w/ asset number).
   - Direct: `F-90` — *Post Asset Acquisition* — with vendor / GL line.
3. **Run depreciation (Fiori `F1680` — *Run Depreciation* or SAP GUI
   `AFAB`).** Choose depreciation area, fiscal period, and run mode
   (test → live).
4. **Review posted depreciation lines (`FB03` on the run document).
   Lines hit the asset's G/L accounts (depreciation expense +
   accumulated depreciation) in `ACDOCA`.

---

## Process 5 — Month-End Close (FI)

End-of-period activities specific to Financial Accounting.

1. **Foreign currency revaluation (`F.05`).** For open AR/AP items and
   bank balances in non-group currency.
2. **GR/IR maintenance (`F.19` / Fiori `F2400`).** Reconcile the GR/IR
   account; flag mismatches between goods receipts and invoice receipts.
3. **Reclassifications (`F-21` / `F.21`).** Move balances between
   reconciliation accounts if required.
4. **Accruals (`FBS1`).** Post recurring or manual accruals for the
   period.
5. **Deferred tax / transfer pricing (if applicable).** Run tax engine
   or post manual tax lines.
6. **Period locking.** Lock posting period in company code (`OB52`)
   after sign-off.
7. **Trial balance / financial statements.** Run `S_ALR_87012178` or
   app `F0992` — *Display Financial Statement*.

---

## Process 6 — Period Lock / Year-End Close

End-of-year activities.

1. **Carry-forward open items:** customers (`F.07`) and vendors (`F.07`
   / `F.04`) at year-end, after the fiscal year change.
2. **Balance carry-forward (`F.16` / Fiori `F4162`).** Close revenue
   and expense accounts into retained earnings; close `ACDOCA` for the
   old year.
3. **Open new fiscal year:** system performs this automatically when
   the first posting hits the new year, but verify periods via `OB52`.
4. **Generate official financial statements:** balance sheet (`F.01`),
   P&L (`F.01` layout), cash flow (`F.06`).
5. **Lock prior periods** (`OB52` → set prior year to "no posting").
