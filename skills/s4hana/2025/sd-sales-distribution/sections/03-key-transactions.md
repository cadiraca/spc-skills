# 03 — Key Transactions & Fiori Apps

## Master Data

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `BP`   | `F1062`      | Business Partner              | Create / change customer (role FLCC00)     | §01 |
| `VD01` | `F1062`      | Create Customer (legacy view) | Legacy compatibility path; prefer `BP`     | —    |
| `XD01` | `F1062`      | Create Customer w/ company    | Cross-company creation via `BP`            | —    |
| `MM01` | `F1605`      | Create Material               | Sales-relevant views (sales org / distr)   | §01 |
| `VK11` | `F4001`      | Create Condition              | Pricing records (price / discount / tax)   | §01 |
| `VK12` | `F4001`      | Change Condition              | Update existing pricing                    | §01 |
| `VK13` | `F4001`      | Display Condition             | Look up pricing                            | §01 |
| `VV11` | `F2170`      | Create Output Condition       | Output determination                       | §01 |
| `VB11` | `F2170`      | Create Output Determination   | Output records (BRF+)                      | §01 |

## Sales Order

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `VA01` | `F1873`      | Create Sales Order            | Author a sales order                       | §02.1, §02.3 |
| `VA02` | `F0857`      | Change Sales Order            | Edit existing sales order                  | §02.1 |
| `VA03` | `F0857`      | Display Sales Order           | Look up sales order                        | §02.1 |
| `VA05` | `F0857`      | List of Sales Orders          | Multi-criteria search                      | §02.1 |
| `VA21` | `F1873`      | Create Quotation              | Customer pricing offer                     | —    |
| `VA22` | `F0857`      | Change Quotation              | Edit quotation                             | —    |
| `VA25` | `F0857`      | List of Quotations            | Find quotations                            | —    |
| `VA11` | `F1873`      | Create Inquiry                | Pre-quote request                          | —    |
| `VKM1` | `F0857`      | Collective Order Release      | Mass-release blocked orders                | §02.1 |
| `VKM3` | `F0857`      | Collective Credit Release     | Release credit-blocked orders              | §02.1 |

## Delivery & Shipping

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `VL10B`| `F3002`      | Create Deliveries             | Generate deliveries from due orders        | §02.1 |
| `VL01N`| `F3002`      | Create Delivery (with ref)    | Single delivery creation                   | §02.1 |
| `VL02N`| `F3002`      | Change Delivery               | Pick, pack, post GI, ship                  | §02.1 |
| `VL03N`| `F3002`      | Display Delivery              | Look up delivery                           | §02.1 |
| `VL04` | `F3002`      | Picking List                  | Print / list pick orders                   | §02.1 |
| `VL06P`| `F3002`      | Incomplete Deliveries         | List of deliveries with open items         | §02.1 |
| `VT01N`| `F3002`      | Create Shipment               | Transportation shipment (TM integration)   | §02.1 |
| `VLPOD` | `F3002`     | POD Confirmation              | Proof of delivery update                   | §02.1 |

## Billing

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `VF01` | `F1066`      | Create Billing Document       | Standard invoice from delivery / order     | §02.1 |
| `VF02` | `F1066`      | Change Billing Document       | Edit pre-posted billing doc                | §02.1 |
| `VF03` | `F1066`      | Display Billing Document      | Look up billing doc                        | §02.1 |
| `VF05` | `F1066`      | List Billing Documents        | Search / list billing docs                 | §02.1 |
| `VF11` | `F1066`      | Cancel Billing Document       | Reverse a billing doc                      | §02.1 |
| `VF06` | `F1066`      | Batch Billing                 | Mass-create billing from due orders        | §02.1 |

## Credit Management

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `BP`   | `F4060`      | Business Partner / Credit     | Maintain credit segment data               | §01 |
| `UKM_BP_DISPLAY` | `F4060` | Display Credit Account       | Look up credit exposure                    | §02.1 |
| `UKM_TRANSFER` | `F4060`  | Credit Exposure Transfer      | Move between credit segments               | §02.1 |
| `VKM1` | `F0857`      | Credit Release (workflow)     | Approve credit-blocked sales orders        | §02.1 |

## Returns

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `VA01` | `F1873`      | Create Returns Order (RE)     | Document type `RE` for customer returns    | §02.2 |
| `VA01` | `F1873`      | Create Credit Memo Request    | Document type `CR` for invoice correction  | §02.2 |
| `VF01` | `F1066`      | Create Credit Memo (S1)       | Post the credit memo after CR approval     | §02.2 |

## Document Flow

| T-code | Fiori App ID | Name                          | When to use                                | See |
| ------ | ------------ | ----------------------------- | ------------------------------------------ | --- |
| `VA03` | `F0857`      | Sales Order Document Flow     | Trace one document's chain                 | §01 |
| `VF03` | `F1066`      | Billing Document Flow         | Trace from invoice back to order           | §01 |
| `VL03N`| `F3002`      | Delivery Document Flow        | Trace from delivery back to order          | §01 |
