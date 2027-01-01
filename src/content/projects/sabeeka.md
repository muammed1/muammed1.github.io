---
title: Sabeeka ERP
summary: A Laravel ERP for metal and scrap trading, designed around accurate purchasing, inventory valuation, and traceable financial records.
role: Independent software engineer
published: true
featured: true
order: 1
status: in-development
privacy: private
technologies:
  - PHP
  - Laravel
  - MySQL
  - Blade and Bootstrap
  - SQLite and MySQL verification
capabilities:
  - Business-rule modeling
  - Transactional workflows
  - Inventory and valuation
  - Financial traceability
  - Authorization and audit
gallery:
  - image: ./images/sabeeka-purchase.png
    alt: Arabic Sabeeka purchase document with received and payable material weights.
    caption: Posted purchase in an isolated local demo using synthetic data.
  - image: ./images/sabeeka-stock.png
    alt: Sabeeka inventory balances showing quantities and costs by material.
    caption: Inventory balances in an isolated local demo using synthetic data.
seo:
  title: Sabeeka ERP engineering case study
  description: A case study of business-rule design, purchasing, inventory valuation and financial traceability in a Laravel ERP under development.
---

[Download the illustrated case study (PDF)](/assets/portfolio/sabeeka-case-study.pdf)

## The business problem

Metal and scrap trading involves weighing materials, deducting impurities for commercial pricing, recording stock, and tracking what is owed to customers and suppliers. Accountants and facility managers need these records to remain explainable even when a transaction is corrected later.

I designed and developed Sabeeka to digitize these workflows for a real facility. The implementation is private and is in development and local testing; customer rollout and production use have not been confirmed.

## Engineering scope

- Purchase drafts, material weighings, deductions, pricing, posting and correction workflows.
- Inventory opening balances, stock movements, valuation, physical counts, supplier returns and exchanges.
- Currency-specific party accounts and approval-based opening balance corrections.
- Sales drafts with material-level and invoice-level discounts. Official sales posting and customer receipts remain planned.

The application uses PHP and Laravel with relational data, server-rendered interfaces, and transactional application services. Business effects are derived from retained transaction records rather than an independently editable balance.

## Case study: physical weight versus payable weight

A purchase may contain material impurities. The commercial deduction changes the amount owed to a supplier, not the physical quantity received.

For example, a synthetic purchase of 100 kg with a 5% impurity deduction has 95 kg of payable weight. The pricing calculation uses 95 kg while the stock receipt records 100 kg. The server recalculates persisted inputs before posting, so the preview alone is not authoritative.

This distinction is essential to keeping procurement, financial records and subsequent physical counts consistent.

## Case study: opening inventory and cost corrections

When an opening count already includes a posted purchase, counting the purchase and the full opening again overstates inventory. In a synthetic regression scenario, a 500 kg opening includes a 200 kg purchase. The opening contributes only the remaining 300 kg.

A later correction to the included purchase's cost must change the current valuation without rewriting the original approved opening. This preserves the explanation of what was originally recorded and why the derived balance later changed.

## Transaction boundaries and corrections

Purchase posting coordinates document numbering, inventory receipts, supplier effects and audit evidence within a transaction. A matching retry checks retained effects rather than recording a second receipt. Meaningful corrections and cancellations preserve linked reversals and replacements.

The inventory inquiry reuses existing movement and valuation sources instead of maintaining a second ledger. Its access checks separate physical stock, monetary cost and source details. Currency-specific party balances are kept separate, and opening balance corrections preserve their review and reversal history.

## Verification and delivery boundary

Local verification covers purchase calculation, discount ordering, inventory-opening reconciliation, repeat posting, rollback and competing writes. The engineering record distinguishes isolated checks, historical SQLite and MySQL runs, and targeted rechecks; it does not combine overlapping test counts or claim complete production validation.

Sabeeka is an example of translating business decisions into software behavior and then checking that behavior at the points where it affects stock and financial records. Private source code, client data and production impact claims are not published. The gallery shows an isolated local demo using synthetic data, not production deployment.
