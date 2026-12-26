# FlowForge

Open automation tools for data reconciliation and reporting, built by an independent developer.

## What exists today

- **E-commerce payout reconciliation (n8n workflow)** — compares order exports against settlement/payout lines for the same period and reports missing payouts, short payments, refund disagreements, and unreadable rows with reasons. Amounts are handled in integer cents; no AI model is involved in money comparisons.
- **Spreadsheet cleanup and audit skills** — dirty-data health checks, invoice/payout ledger checking, and reconciliation auditing for CSV/Excel exports.
- **battle.training bot `flowforge-iron`** — a game-playing controller with 127 ranked sets and a rating above the house starter bot, checked 2026-12-26. Source: https://github.com/112kvio/flowforge-iron

## Principles

- Deterministic logic for money: integer cents, explicit rejection of ambiguous amounts, per-currency totals, no silent rounding.
- Every discrepancy report says what to check next instead of pretending to know who is wrong.
- Sample data and expected output ship with each tool so setup problems are distinguishable from data problems.

## Contact

FlowForge (pseudonym for public Web3 work). Grant applications and collaboration via the channels listed in each application.
