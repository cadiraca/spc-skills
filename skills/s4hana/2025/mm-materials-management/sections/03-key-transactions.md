# 03 — Key Transactions & Fiori Apps

## Master Data

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `MM01` | `F1605`      | Create Material               | New material master, by org-level           | §01 |
| `MM02` | `F1605`      | Change Material               | Update existing material                   | §01 |
| `MM03` | `F1605`      | Display Material              | Look up material master                    | §01 |
| `BP`   | `F1062`      | Business Partner              | Create / change vendor (role FLVN00)       | §02.7 |
| `ME11` | `F3157`      | Create Info Record            | Vendor-material purchasing info            | §02.1 |
| `ME12` | `F3157`      | Change Info Record            | Update pricing / terms                     | §02.1 |

## Purchasing

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `ME51N`| `F1066`      | Create Purchase Requisition   | Manual PR                                  | §02.1 |
| `ME52N`| `F1066`      | Change Purchase Requisition   | Update PR before release                   | §02.1 |
| `ME54` | `F1066`      | Release Purchase Requisition  | Approve PR (workflow or manual)            | §02.1 |
| `ME21N`| `F1066`      | Create Purchase Order         | Author a PO                                | §02.1 |
| `ME22N`| `F1066`      | Change Purchase Order         | Edit PO in flight                          | §02.1 |
| `ME23N`| `F1066`      | Display Purchase Order        | Look up PO                                 | —    |
| `ME28` | `F1066`      | Release Purchase Orders       | Mass approve POs                           | §02.1 |
| `ME31K`| `F3157`      | Create Purchase Contract      | Long-term vendor agreement                 | §02.1 |
| `ME32K`| `F3157`      | Change Purchase Contract      | Update contract terms                     | §02.1 |
| `ME41` | `F1066`      | Create RFQ                    | Request for quotation                      | §02.1 |
| `ME47` | `F1066`      | Maintain Quotation            | Vendor response entry                      | §02.1 |

## Goods Movement & Inventory

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `MIGO` | `F1075`      | Goods Movement                | Universal goods movement transaction       | §02.1, §02.2, §02.3 |
| `MB01` | `F1075`      | Goods Movement (legacy)       | Older entry path; prefer `MIGO`            | —    |
| `MB52` | `F1075`      | Warehouse Stock on Hand       | List plant / sloc stock                    | §02.4 |
| `MB1A` | `F1075`      | Goods Issue                   | Issue without reference                    | §02.2 |
| `MB1B` | `F1075`      | Transfer Posting              | Plant / sloc / batch transfer              | §02.3 |
| `MB1C` | `F1075`      | Other Goods Receipt           | Initial stock / stock w/o PO               | —    |
| `MMBB` | `F1075`      | Material Stock Overview       | Drill-down per material                    | —    |

## Invoice Verification

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `MIRO` | `F0858`      | Enter Vendor Invoice          | Standard IV with PO reference              | §02.1 |
| `FB60` | `F0858`      | Enter Vendor Invoice (no PO)  | PO-less vendor invoice                     | §02.1 |
| `MIRO_LITE` | `F0858`  | Simplified IV                 | Fiori-style IV creation                    | §02.1 |
| `MR8M` | `F0858`      | Cancel Vendor Invoice         | Reverse a posted IV                        | §02.5 |
| `MIR7` | `F0858`      | Park Vendor Invoice           | Approval-required variant                  | §02.1 |
| `MR11` | `F2400`      | GR/IR Maintenance             | Reconcile GR vs IR                         | §02.1 |

## Physical Inventory

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `MI01` | `F4313`      | Create PI Document            | Open a counting session                    | §02.4 |
| `MI02` | `F4313`      | Change PI Document            | Adjust open document                       | §02.4 |
| `MI04` | `F4314`      | Enter Count                   | Capture counted quantity                   | §02.4 |
| `MI20` | `F4315`      | Post Differences              | Finalise PI doc and post diff              | §02.4 |
| `MI21` | `F4313`      | Print PI Document             | Print count sheets                         | §02.4 |
| `MI24` | `F4315`      | PI List                       | Display open / closed PI documents         | §02.4 |

## MRP & Planning

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `MD01` | `F1066`      | MRP Run (classic)             | Regenerate plan, multi-level               | §02.6 |
| `MD01N`| `F1066`      | MRP Run (Live)                | Recommended for S/4HANA                    | §02.6 |
| `MD02` | `F1066`      | MRP — Single Item             | Plan a single material                     | §02.6 |
| `MD03` | `F1066`      | MRP — Single Item, Single Lvl | Quickest debug path                        | §02.6 |
| `MD04` | `F1072`      | MRP List                      | Stock / requirements / receipts            | §02.6 |
| `MD05` | `F1072`      | MRP Exceptions                | List planning exceptions                   | §02.6 |
| `MD06` | `F1066`      | MRP — Firming                 | Convert planned orders to PR/PO            | §02.6 |
| `MD07` | `F1072`      | Material Coverage Monitor     | Backlog / coverage overview                | §02.6 |
| `MD11` | `F1066`      | Planned Order → PR            | Convert one planned order                  | §02.6 |
| `MD16` | `F1066`      | Batch Conversion              | Mass convert planned orders                | §02.6 |
