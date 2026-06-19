# 01 — Overview of FI in S/4HANA 2025

## Sub-modules

Financial Accounting on S/4HANA 2025 is organised into the following
sub-modules. Each owns a slice of the Universal Journal (`ACDOCA`):

| Sub-module | Scope                                                                 | Primary tables (logical view) |
| ---------- | -------------------------------------------------------------------- | ----------------------------- |
| FI-GL      | General Ledger — chart of accounts, journals, ledgers, closing       | `SKA1`, `SKB1`, `ACDOCA`      |
| FI-AP      | Accounts Payable — vendor master, invoices, payments, down-payments   | `LFA1`, `LFB1`, `ACDOCA`      |
| FI-AR      | Accounts Receivable — customer master, billing, dunning, collections | `KNA1`, `KNB1`, `ACDOCA`      |
| FI-AA      | Asset Accounting — fixed assets, depreciation, retirements            | `ANLA`, `ANLB`, `ACDOCA`      |
| FI-BL      | Bank Accounting — house banks, payment programs, reconciliation      | `BNKA`, `T012`, `ACDOCA`      |
| FI-TX      | Tax on Sales/Purchases — tax codes, returns, withholding              | `T007A`, `ACDOCA`             |
| FI-LC      | Legal Consolidation — group chart of accounts, consolidation units   | `ACDOCU` (extension table)    |

> **S/4HANA simplification:** the legacy totals tables `GLT0`, `GLT3`, `BSAD`,
> `BSID`, `BSAK`, `BSIK`, `ANEP`, `ANEA` are gone. Everything reads from
> `ACDOCA`. If a custom report still joins to those tables, plan a migration.

## The Universal Journal (`ACDOCA`)

`ACDOCA` is the single source of truth for every primary financial posting —
whether the entry originates in FI, CO, MM (goods receipt / invoice receipt),
SD (billing), or AA (depreciation). Each line carries:

- Document header fields (company code, fiscal year, document number, posting
  date, document date, user)
- Line-item fields (account, debit/credit, amount in transaction, local, group,
  and index currencies; tax code, assignment, text, reference)
- Controlling fields (cost center, profit center, WBS element, CO-PA segment)
- Asset fields (asset, depreciation area)

Because controlling extensions live in the same line, CO-PA profitability
analysis runs directly on `ACDOCA` — no separate `CE1…CE4…` aggregates
needed.

## Ledgers

S/4HANA 2025 supports **multiple ledgers** simultaneously:

- `0L` — Leading ledger (legal, IFRS or local GAAP)
- `2L` — IFRS ledger (group consolidation)
- `3L` — Tax ledger (separate tax reporting)
- Custom ledgers for management reporting / segment reporting

Postings land in the leading ledger by default; extension ledgers are
defined via the **Ledger** scenario in Customizing and assigned per company
code.

## Integration Touchpoints

| Integration         | Trigger in source                     | Result in FI                                   |
| ------------------- | ------------------------------------- | ---------------------------------------------- |
| MM goods receipt    | MIGO / `MIGO` with PO reference       | GR/IR clearing line in `ACDOCA`                |
| MM invoice receipt  | MIRO / `MIRO` with PO reference       | Vendor invoice posted, GR/IR cleared           |
| SD billing          | VF01 / `VF01` (or Fiori "Create Bill")| Customer revenue + tax line in `ACDOCA`        |
| PP production order | MFBF / `MFBF` settlement              | Variance / WIP settlement posted to `ACDOCA`   |
| CO actual postings  | KB11N / `KB11N`, CO-PA derivation     | Cost element line in `ACDOCA`                  |
| HR payroll          | Third-party payroll posting run       | Salary expense line in `ACDOCA`                |

## S/4HANA 2025-Specific Changes to Know

- **Universal Journal is mandatory.** There is no longer a "classic GL"
  with parallel totals tables.
- **Document splitting** (`FAGL_SPLIT`) is activated per company code; every
  primary posting produces a fully split document.
- **New Asset Accounting** (`FI-AA` under `ACDOCA`) — depreciation is posted
  to `ACDOCA`, not to legacy `ANEP`/`ANEK`.
- **Fiori apps** replace many SAP GUI transactions — for example
  *Post General Journal Entries* (`F-02`) → app **Post Journal Entries**
  (`F0859`).
- **GR/IR maintenance** has been streamlined into the Fiori app **Manage
  GR/IR Clearing** (`F2400`).
- **SAP S/4HANA 2025 FPS00+** introduced CDS views `I_JournalEntryItem`
  and `I_SupplierInvoiceItem` as the official OData release for these
  entities; prefer them over legacy BAPIs in new development.

## What's NOT covered here

- Management Accounting / CO-PA derivation logic in depth (use a CO skill).
- Country-specific tax procedures (only general `FI-TX` flows).
- FSCM (Financial Supply Chain Management) — credit management, collections
  automation, dispute management.
- Group consolidation at scale (use `FI-LC` / Group Reporting).
