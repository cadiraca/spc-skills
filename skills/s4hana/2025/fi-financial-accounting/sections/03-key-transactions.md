# 03 — Key Transactions & Fiori Apps

Use this section as a quick lookup when you know what you want to do but
need the transaction code or Fiori app ID. Click through to the linked
section for full step-by-step guidance.

> Convention: `T-code` = SAP GUI; `Fxxxx` = Fiori app ID. Fiori IDs come
> from the *SAP Fiori Apps Reference Library* for S/4HANA 2025.

## General Ledger (FI-GL)

| T-code | Fiori App ID | Name                          | When to use                                 | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------- | --- |
| `F-02` | `F0859`      | Post Journal Entry            | Manual GL posting (single line or batch)    | §02.5 |
| `FB50` | `F0859`      | Post Vendor Invoice (no PO)   | Post GL view of a vendor doc directly       | §02.1 |
| `F-65` | `F0857`      | Park Document                 | Hold an entry for later approval / release  | §02.1 |
| `FB03` | `F3890`      | Display Document              | Look up any posted or parked accounting doc | —    |
| `FBL3N` | `F0859`    | GL Line Item Display          | Audit a GL account, list all postings       | —    |
| `OB52` | —            | Closing Periods               | Open / close posting periods per company     | §02.5 |
| `F.16` | `F4162`      | Carry Forward Balances        | Year-end close: clear P&L into retained earn | §02.6 |
| `F.05` | `F3839`      | Foreign Currency Revaluation  | Month-end FX revaluation                    | §02.5 |

## Accounts Payable (FI-AP)

| T-code | Fiori App ID | Name                          | When to use                                  | See |
| ------ | ------------ | ----------------------------- | -------------------------------------------- | --- |
| `MIRO` | `F0858`      | Enter Vendor Invoice (PO ref) | Standard 3-way match invoice posting         | §02.1 |
| `FB60` | `F0859`      | Enter Vendor Invoice (no PO)  | Vendor invoice without PO                    | §02.1 |
| `F-43` | `F0858`      | Enter Vendor Credit Memo      | Credit against vendor                        | §02.1 |
| `F-48` | `F0858`      | Vendor Down Payment Request   | Pre-pay / down-payment                       | —    |
| `F-58` | `F0853`      | Outgoing Payment              | Manual clearing of vendor items              | §02.3 |
| `F110` | `F0853`      | Payment Run (proposal)        | Automatic payment run                        | §02.3 |
| `FBL1N` | `F4634`     | AP Line Item Display          | List vendor open / cleared items             | —    |
| `FK10N` | `F1064`     | Vendor Balance Display        | Per-vendor balance report                    | —    |

## Accounts Receivable (FI-AR)

| T-code | Fiori App ID | Name                          | When to use                                  | See |
| ------ | ------------ | ----------------------------- | -------------------------------------------- | --- |
| `VF01` | `F1066`      | Create Billing Document       | Generate customer invoice from SD delivery   | §02.2 |
| `FB70` | `F0859`      | Enter Customer Invoice        | Direct customer invoice (no SD reference)    | §02.2 |
| `F-22` | `F0859`      | Enter Customer Credit Memo    | Credit against customer                      | §02.2 |
| `F-30` | `F0853`      | Incoming Payment              | Manual clearing of customer items            | §02.3 |
| `F150` | `F1525`      | Dunning Run                   | Generate dunning letters for overdue AR      | —    |
| `FBL5N` | `F4634`     | AR Line Item Display          | List customer open / cleared items           | —    |
| `FD10N` | `F1065`     | Customer Balance Display      | Per-customer balance report                  | —    |

## Asset Accounting (FI-AA)

| T-code | Fiori App ID | Name                          | When to use                                  | See |
| ------ | ------------ | ----------------------------- | -------------------------------------------- | --- |
| `AS01` | `F1561`      | Create Fixed Asset            | New asset master record                      | §02.4 |
| `AS02` | `F1562`      | Change Fixed Asset            | Update master data on existing asset         | §02.4 |
| `AS03` | `F1563`      | Display Fixed Asset           | Look up asset master                         | §02.4 |
| `AS91` | `F1564`      | Create Asset from Reference   | Inherit master from another asset            | —    |
| `F-90` | `F1565`      | Post Asset Acquisition        | Acquire asset with vendor / GL               | §02.4 |
| `ABAON` | `F1680`    | Run Depreciation              | Periodic depreciation post                   | §02.4 |
| `ABAVN` | `F1680`    | Cancel Depreciation           | Reverse a posted depreciation run            | §02.4 |
| `ABZON` | `F1567`    | Post Asset Retirement         | Retire / scrap an asset                      | §02.4 |

## Bank Accounting (FI-BL)

| T-code | Fiori App ID | Name                          | When to use                                  | See |
| ------ | ------------ | ----------------------------- | -------------------------------------------- | --- |
| `FI12` | `F1076`      | Change House Bank             | Maintain house bank master data              | —    |
| `FF_5` | `F3073`      | Bank Statement Upload         | Import MT940 / CAMT.054 statement            | §02.3 |
| `FEBA` | `F3073`      | Evaluate Bank Statement       | Display imported statement + clearing        | §02.3 |
| `FPRL_LIST` | `F0773`  | Payment Run List              | Display status of recent payment runs        | §02.3 |

## Period & Year-End

| T-code | Fiori App ID | Name                          | When to use                                  | See |
| ------ | ------------ | ----------------------------- | -------------------------------------------- | --- |
| `F.07` | `F0711`      | Carry Forward Open Items      | Move AR/AP open balances to new year         | §02.6 |
| `F.19` | `F2400`      | GR/IR Maintenance             | Reconcile goods-receipt vs invoice-receipt    | §02.5 |
| `F.21` | `F3611`      | GL Account Reclassification   | Move balances between recon accounts         | §02.5 |
| `FBS1` | `F3615`      | Post Accrual                  | Manual recurring / manual accrual            | §02.5 |
| `OB52` | —            | Closing Periods               | Open / close posting periods                 | §02.5, §02.6 |
| `S_ALR_87012178` | `F0992` | Trial Balance / Financial Stmt | Output trial balance & statutory statements  | §02.5, §02.6 |
