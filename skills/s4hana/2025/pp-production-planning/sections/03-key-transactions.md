# 03 — Key Transactions & Fiori Apps

## Master Data

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `CS01` | `F2424`      | Create BOM                    | New BOM for a material                     | §01 |
| `CS02` | `F2424`      | Change BOM                    | Update existing BOM                       | §02.5 |
| `CS03` | `F2424`      | Display BOM                   | Look up BOM structure                      | §01 |
| `CA01` | `F2426`      | Create Routing                | New routing (operations / sequences)       | §01 |
| `CA02` | `F2426`      | Change Routing                | Update routing                             | §01 |
| `CA03` | `F2426`      | Display Routing               | Look up routing                            | §01 |
| `CR01` | `F2427`      | Create Work Center            | Define a production resource               | §01 |
| `CR02` | `F2427`      | Change Work Center            | Update work center                         | §01 |
| `CR03` | `F2427`      | Display Work Center           | Look up work center                        | §01 |
| `C223` | `F2428`      | Change Production Version     | Maintain BOM ↔ routing pairing             | §01 |
| `MD61` | `F1054`      | Create Planned Independent Req | Add forecast / demand plan                 | §02.1 |
| `MD62` | `F1054`      | Change PIR                    | Update forecast                            | §02.1 |

## MRP & Planning

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `MD01N`| `F1066`      | MRP Run (Live)                | Regenerate plan, HANA-native               | §02.1 |
| `MD01` | `F1066`      | MRP Run (classic)             | Deprecated — prefer `MD01N`                | §01 |
| `MD02` | `F1066`      | MRP — Single Item             | Plan a single material                     | §02.1 |
| `MD04` | `F1072`      | MRP List                      | Stock / requirements / receipts per matl   | §02.1 |
| `MD05` | `F1072`      | MRP Exceptions                | List planning exceptions                   | §02.1 |
| `MD07` | `F1072`      | Material Coverage Monitor     | Backlog / coverage overview                | §02.1 |
| `MD11` | `F1066`      | Planned Order → PR             | Convert one planned order (procurement)    | §02.1 |
| `MD16` | `F1066`      | Batch Conversion              | Mass convert planned orders                | §02.1 |
| `MD14` | `F2027`      | Planned Order → Production Order | Convert planned order to PP order       | §02.1 |

## Production Orders

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `CO01` | `F2027`      | Create Production Order       | Manually author a production order         | §02.1 |
| `CO02` | `F2027`      | Change Production Order       | Edit in-flight order                      | §02.1 |
| `CO03` | `F2027`      | Display Production Order      | Look up order master                       | §02.1 |
| `CO05` | `F2027`      | Mass Convert Planned Orders   | Batch conversion w/ filters                | §02.1 |
| `CO08` | `F2027`      | Order Change (engineering)    | Fork for late change management            | §02.7 |
| `CO11N`| `F2132`      | Confirm Order (single screen) | Time / qty / scrap confirmation            | §02.1 |
| `CO15N`| `F2132`      | Backflush / Order Confirmation w/ GI / GR | Backflush operations in one go | §02.1, §02.3 |
| `CO04` | `F2132`      | Print Shop Floor Papers       | Distribute order papers                    | §02.1 |
| `COHV`| `F2027`      | Production Order List         | Multi-select / mass action                | §02.1 |
| `COFC`| `F2132`      | Collective Confirmation      | Mass confirmations                         | §02.1 |
| `COOIS`| `F2027`     | Order Information System      | Drill-down reporting on orders             | §02.1 |

## Goods Movement for Production

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `MIGO` | `F1075`      | Goods Movement                | Production GI (261), GR (101), subcontracting (541) | §02.1 |
| `MB1A` | `F1075`      | Goods Issue                   | Issue without order reference              | §02.1 |
| `MB31` | `F1075`      | Goods Receipt w/ Order Ref    | Legacy path; prefer `MIGO`                 | §02.1 |

## Settlement & Closing

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `CO88` | `F2147`      | Settle Production Order       | Settle actual costs to receivers           | §02.4 |
| `KO88` | `F2147`      | Settle CO Object              | Generic CO settlement                     | §02.4 |
| `CO02` | `F2027`      | Technical Completion (TECO)   | Mark order technically complete            | §02.1 |
| `CO02` | `F2027`      | Close Order (CLSD)            | Final close after settlement               | §02.4 |
| `KKF6` | `F2222`      | Maintain Cost Collector       | Set up REM cost collector                  | §02.3 |
| `MF50` | `F2132`      | Backflush (REM)               | REM daily backflush                        | §02.3 |
| `MFN1` | `F2132`      | Manual Backflush              | One-off backflush                          | §02.3 |
| `MF61` | `F2132`      | Pull List (REM)               | Pull-list for warehouse                   | §02.3 |

## Document Flow

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `CO03` | `F2027`      | Production Order Document Flow | Trace order to SO / planned / delivery     | §01 |
| `COOIS`| `F2027`      | Order Information System       | Detailed order drill-down                  | §02.1 |
