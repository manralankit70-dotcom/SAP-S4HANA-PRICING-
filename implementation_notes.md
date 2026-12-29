# Implementation notes

## Source-to-design mapping
The Excel workbook is the source for the pricing concepts and sample organizational values. It lists customer `17100005`, company code `1710`, sales area `1710/10/00`, document pricing procedure `A`, customer pricing procedure `1`, and a sample base price of `25,000`. It also lists K004, K005, K007 and K020 discount patterns and the additional business discount types.

## Decisions to confirm with business
1. Are discounts additive, compounded, exclusive, or capped?
2. Is order-value scale based on gross or net-before-tax value?
3. Does “first 3 sales orders” count created, delivered, or billed orders?
4. How do returns and cancellations affect new-customer eligibility?
5. Which region field is authoritative?
6. Which material pricing group is maintained in the material master?
7. Which discount condition types post to which GL accounts?

## Pricing analysis
During testing, open the sales order item condition analysis and verify:
- condition type and access sequence;
- access number / key combination hit;
- condition record validity;
- inactive/exclusion status;
- calculation base, rate, currency and UoM;
- subtotal and net value.

## S/4HANA note
The classic condition technique transactions may be available in on-premise/private-cloud systems. Public-cloud configuration uses CBC/SSCUI and app-based configuration. Confirm the deployment model and release before following a transaction-code-only runbook.
