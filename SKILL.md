---
name: landed-cost-accounting-reconciliation
description: Landed cost, hidden manufacturing costs, PO/invoice/payment reconciliation and channel P&L. Use when pricing a product, checking a supplier quote, reconciling payments, or reviewing profit by sales channel.
---

# Landed Cost & Accounting Reconciliation

## Principle
Price from real cost, not from hope. Every cost that exists gets a line; every line is labelled fact, estimate or assumption.

## Workflow
1. **Landed cost:** unit price + packaging + QC/inspection + freight + insurance + duty + port/handling + warehousing + shrinkage/defect allowance + payment/FX fees. Use `references/hidden-costs.md` so nothing is forgotten.
2. **Three scenarios:** optimistic / base / pessimistic for freight, defect rate and FX. If base-case margin is thin, pessimistic decides.
3. **Reconcile three ways:** purchase order vs invoice vs payment. Quantity, unit price, total, tax. Any variance gets a reason code, never a silent adjustment.
4. **Channel P&L:** revenue - COGS (landed) - marketplace fees - payment fees - vouchers/discounts (state who bears them) - shipping subsidy - ads - returns - VAT. Profit per channel, per SKU.
5. **Pricing floor:** the lowest price that still hits target margin in the base scenario. Below the floor needs owner approval with the loss stated in money, not percent.

## Hard rules
- Never present an estimate as a fact. Label ESTIMATED with its source and date.
- Discounts: always state the mechanism and who bears the cost (seller, platform, or shared). "30% off when buying 2" is not the same as a direct 30% cut.
- No payment, deposit or order confirmation on the owner's behalf. Prepare the reconciliation; the owner approves.
- Keep internal cost data internal: partner-facing documents show prices and terms, never your cost structure.

## Output
Landed-cost table (3 scenarios), reconciliation variance list, channel P&L, pricing floor, and the one decision for the owner.
