---
identifier: fi-financial-accounting
name: Financial Accounting (FI)
description: End-to-end financial accounting on SAP S/4HANA 2025 covering General Ledger, Accounts Payable, Accounts Receivable, Asset Accounting, Bank Accounting and the Universal Journal. Use this skill when modeling the chart of accounts, posting invoices, running dunning, executing payments, performing month-end / year-end close, or producing statutory and management reporting.
versionLabel: "1.0.0"
layer: SAP_PRODUCT_VERSION
priority: 10
s4hanaVersions: ["2025"]
industries: ["all"]
modules: ["FI", "FI-AP", "FI-AR", "FI-GL", "FI-AA", "FI-BL"]
artifactTypes: ["process-guide", "transaction-reference", "configuration"]
---

# Financial Accounting (FI)

This skill is the canonical reference for Financial Accounting on SAP
S/4HANA 2025. It is built around the **Universal Journal (ACDOCA)** —
the single line-item table that consolidates financial, controlling, and
asset accounting postings — and the streamlined data model that came with
S/4HANA. Use it whenever a task touches GL, AP, AR, AA, bank postings,
tax, or close.

## When to use this skill

Use this skill when the request is about any of the following:

- Creating or extending the chart of accounts (`SKA1`/`SKB1`)
- Posting vendor invoices, credit memos, or down-payment requests
- Posting customer invoices, incoming payments, or dunning runs
- Managing fixed assets, depreciation runs, or asset retirement
- Configuring house banks, payment methods, or bank reconciliation
- Running the month-end or year-end close (FI postings, GR/IR, FX revaluation)
- Producing financial statements (balance sheet, P&L, cash flow)
- Designing custom CDS views or Fiori tiles over `ACDOCA`

If the request is purely about **cost controlling (CO)** without FI impact,
prefer the controlling skill (out of scope here). If it is about **bank
statement ingestion** specifically, also check the integration skill.

## What this skill covers

The skill is organised into three sections:

- [01 — Overview](./sections/01-overview.md): sub-module map, the Universal
  Journal, integration touchpoints with CO / MM / SD / PP, and the S/4HANA
  2025-specific changes you need to know.
- [02 — Process Steps](./sections/02-process-steps.md): step-by-step
  end-to-end processes for the most common FI flows (vendor invoice,
  incoming payment, asset acquisition, period close, etc.).
- [03 — Key Transactions](./sections/03-key-transactions.md): reference
  table of classic SAP GUI transactions and their Fiori app equivalents
  grouped by sub-module.

## Layer & Priority

- **Layer:** `SAP_PRODUCT_VERSION` — content is anchored to S/4HANA 2025
  semantics (Universal Journal, simplified data model, new Fiori apps).
  Behaviour in earlier releases (e.g. ECC 6.0 EHP 8) may differ; do not
  apply this skill there.
- **Priority:** `10` — highest precedence in this repo. FI postings are the
  upstream event for CO, MM-GR/IR, SD revenue recognition, and PP settlement.
  When multiple skills match a request, FI content resolves first.
