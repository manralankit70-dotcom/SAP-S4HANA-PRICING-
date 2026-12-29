# SAP S/4HANA SD Pricing — FMCG Dairy Implementation Blueprint

> Portfolio project: realistic implementation design for Premier Agri Foods Pvt. Ltd.  
> Scope: sales pricing, discounts, pricing determination, condition records, validation and business controls.

## 1. Business context

Premier Agri Foods sells dairy products (butter, ghee, milk powder, dahi and related products) through distributors and institutional customers. The business needs a consistent gross-price model with customer-, product-, channel- and region-specific discounts, plus volume incentives.

**Business example:** Kuber Traders purchases BUTTER-001 (20 KG) through sales area PR01 / P1 / P1. A sample gross base price is ₹25,000 per unit. The actual rates in this repository are illustrative design values; the uploaded workbook supplies the organizational examples and configuration concepts, not approved commercial rates.

## 2. What this project contains

- End-to-end pricing architecture and determination flow.
- Condition table / access sequence / condition type / pricing procedure design.
- Discount catalogue with business use, proposed condition types, calculation basis and controls.
- Configuration sequence, test cases, troubleshooting checklist and transport/go-live controls.
- Mermaid diagrams and an illustrative discount-impact chart.

## 3. Important design decisions and source reconciliation

The uploaded workbook identifies:
- Customer/material, material/price-list, sales-organization/material and material access concepts.
- Base-price condition records, an access sequence, condition type and pricing procedure.
- Standard discount examples K004 (material), K005 (customer/material), K007 (customer), and K020 (material/price group).
- Additional business discounts: region, prepaid/immediate payment, material group, total-value scale and new customer.

The workbook contains inconsistent identifiers (for example, the same custom code is reused for unrelated purposes and condition-table numbers differ between sections). This implementation blueprint therefore uses a **single collision-free Z namespace** and a proposed table-number register. Confirm available table numbers and field catalogue in the target system before creating objects. The workbook's `YR00`/`ZR00`, `Z004` etc. are treated as learning notes, not a final naming standard.

**Critical business distinction:** an early-payment/cash discount is normally governed by FI payment terms and clearing, not by an SD order-price condition. This project documents both the correct FI approach and an optional SD promotional discount only where the business genuinely grants an upfront invoice reduction.

## 4. Target pricing design

| Layer | Proposed object | Purpose |
|---|---|---|
| Base price | ZPR0 | Gross selling price before discounts/tax |
| Material discount | ZK04 | Product-specific discount (K004 pattern) |
| Customer/material | ZK05 | Negotiated customer-product rate (K005 pattern) |
| Customer discount | ZK07 | Customer-level commercial discount (K007 pattern) |
| Material/price group | ZK20 | Discount by material and customer price group (K020 pattern) |
| Regional discount | ZR01 | Regional sales promotion |
| Material-group discount | ZMGR | Discount by material pricing group |
| Order-value scale | ZVOL | Header/group discount based on qualifying order value |
| New-customer promotion | ZNEW | Time-limited first-customer/first-orders offer |
| Cash discount | FI payment terms | Early payment discount at FI clearing; not Z pricing by default |
| Tax | MWST or country/localization-specific tax condition | Tax calculation; validate localization and tax procedure |

### Proposed condition tables and access sequence

| Table | Key combination | Used by |
|---|---|---|
| 9A1 | Sales org / distribution channel / customer / material | ZPR0 and ZK05 as required |
| 9A2 | Sales org / distribution channel / price list / material | ZPR0 fallback |
| 9A3 | Sales org / material | ZPR0 fallback |
| 9A4 | Material | ZPR0 / ZK04 |
| 9A5 | Customer | ZK07 |
| 9A6 | Material / customer price group | ZK20 |
| 9A7 | Region / sales org / distribution channel | ZR01 |
| 9A8 | Material pricing group | ZMGR |
| 9A9 | Sales org / distribution channel | ZVOL scale record |
| 9B0 | Customer / validity period (or approved eligibility key) | ZNEW |

Use standard condition tables where the required key already exists and is appropriate. Custom tables must be generated in the allowed customer namespace after checking existing table numbers. Do not assume these proposed table numbers are free.

**Access sequence ZPR1 (base price):** 9A1 → 9A2 → 9A3 → 9A4, from most specific to least specific.  
**Discount access sequences:** create focused sequences (ZK04, ZK05, ZK07, ZK20, ZR01, ZMGR, ZVOL, ZNEW) with only the keys relevant to each discount. Avoid one giant sequence that produces ambiguous or unintended hits.

## 5. Pricing procedure and determination

Proposed procedure: **ZRVAA01** (copy a suitable standard procedure such as RVAA01 only after comparing the delivered procedure in the system). Example sequence:

| Step | Condition | Meaning | Calculation / subtotal |
|---:|---|---|---|
| 10 | ZPR0 | Gross base price | Amount; subtotal 1 |
| 20 | ZK04 | Material discount | % or amount |
| 30 | ZK05 | Customer/material discount | % or amount |
| 40 | ZK07 | Customer discount | % |
| 50 | ZK20 | Material/price-group discount | % |
| 60 | ZR01 | Regional discount | % |
| 70 | ZMGR | Material-group discount | % |
| 80 | ZVOL | Order-value scale discount | % / amount |
| 90 | ZNEW | New-customer promotion | % / amount |
| 100 | freight condition | Freight, if applicable | Separate charge |
| 900 | tax condition | Tax | Based on tax procedure |

This is a **design example**, not a recommendation to stack every discount automatically. Decide whether discounts are cumulative, exclusive, or subject to a cap. Use requirements/routines, exclusion groups, condition supplements or a controlled pricing design where appropriate. Document the business precedence and prevent duplicate benefits.

**Account keys:** use the delivered account keys and account determination configuration that match the chosen condition types and chart of accounts. The workbook mentions ERL for base price and ERS for discount; validate the correct account key and account-key assignment in the target procedure and revenue account determination (VKOA). Do not copy account keys blindly.

**Pricing procedure determination:** maintain the combination of sales area + document pricing procedure + customer pricing procedure (OVKK / configuration activity in the target release). The workbook example is sales area 1710/10/00, document pricing procedure A, customer pricing procedure 1. Confirm these values exist in the target system.

## 6. Discount catalogue and business rules

| Discount | Proposed type | Trigger / key | Example policy | Important control |
|---|---|---|---|---|
| Material | ZK04 | Material | 3% on selected butter SKU | Validity and product eligibility |
| Customer + material | ZK05 | Customer/material | Kuber Traders gets 4% on BUTTER-001 | Contract approval; most-specific rate |
| Customer | ZK07 | Customer | 2% for strategic distributor | Customer classification / approval |
| Material + price group | ZK20 | Material / customer price group | 5% for approved wholesale tier | Maintain customer price group correctly |
| Regional | ZR01 | Region / sales area | 2% for a defined region | Region master data and valid sales area |
| Material group | ZMGR | Material pricing group | 3% on dairy ingredients | Maintain material pricing group in material master |
| Order-value | ZVOL | Qualifying document value scale | 1% above ₹100,000; 2% above ₹250,000 | Header/group condition and scale basis; avoid circular basis |
| New customer | ZNEW | Eligible customer + validity | 5% on first 3 eligible orders | Eligibility flag/date/order count needs controlled design |
| Early payment | FI cash discount | Payment terms / clearing | 2% if paid within agreed days | FI payment terms and cash-discount postings |

Percentages and thresholds above are illustrative only. Business owner / finance must approve actual commercial rates.

### New customer eligibility
Do not rely only on an order-reason field or assume SAP automatically counts the first three orders. A robust design needs an agreed eligibility source: customer onboarding date/indicator plus a controlled order counter or approved custom logic. Define how cancellations, returns, credit/debit memos and intercompany orders affect the count. If the organization cannot support that logic, maintain a time-bound customer-specific condition record with manual approval.

### Order-value scale
Use a condition type configured for the intended header/group behavior and scale basis. Confirm whether the scale is based on gross value, net value before tax, or another subtotal. Test multiple items, mixed currencies, returns and partial deliveries. Never create a scale that unintentionally discounts tax or freight.

## 7. Configuration runbook (high-level SPRO / T-codes)

1. Confirm enterprise structure, sales area and customer/material master fields.
2. Review condition tables in V/03; add only required keys and generate the tables.
3. Define access sequences in V/07; set access order and field mapping.
4. Define condition types in V/06; set condition class, calculation type, plus/minus, manual-entry behavior, scales, header/item behavior, validity and access sequence.
5. Maintain pricing procedure in V/08; assign step/counter, condition types, from/to, requirements, statistical flags, subtotals, account keys and accrual keys as required.
6. Determine pricing procedure using sales area, document pricing procedure and customer pricing procedure (OVKK).
7. Maintain customer/material master pricing-relevant fields (customer pricing procedure, customer price group, region, material pricing group, tax classification etc.).
8. Maintain condition records in VK11; review/change with VK12 and display with VK13.
9. Configure revenue account determination (VKOA) and validate FI postings.
10. Execute sales order → delivery → PGI → billing → accounting document tests.
11. Transport through DEV → QA → PRD with approved condition records and cutover plan.

**Useful transactions:** V/03, V/07, V/06, V/08, OVKK, VK11, VK12, VK13, VA01, VA02, VA03, VL01N, VL02N, VF01, VF03, VKOA. Exact IMG paths and available apps vary by S/4HANA release and deployment model.

## 8. End-to-end example

- Customer: 17100005 (from workbook example); company code 1710.
- Sales area: 1710 / 10 / 00 (workbook example).
- Document pricing procedure: A; customer pricing procedure: 1 (workbook example).
- Product example: BUTTER-001 20 KG (workbook example).
- Illustrative gross base price: ₹25,000.

If approved records apply: material 3%, customer/material 4%, regional 2%. If the business allows additive discounts, the illustrative net before tax is ₹22,750 (₹25,000 × (1 − 0.03 − 0.04 − 0.02)). If sequential compounding is intended, the result differs; the configured calculation and exclusion design must match the approved policy. The test pack explicitly checks the intended result.

## 9. Test scenarios

1. Base price: exact customer/material record wins over fallback material record.
2. No exact customer/material record: price-list/material fallback is selected.
3. Material discount applies only to eligible material.
4. Customer/material discount applies only to the intended combination.
5. Customer discount applies to eligible customer items, not excluded materials.
6. Price-group discount follows customer price group and material.
7. Regional discount follows region and sales area.
8. Material-group discount follows material pricing group.
9. Order-value scale boundary: below, exactly at and above each threshold.
10. New customer: first, second, third and fourth eligible order; cancellation/return behavior.
11. Multiple discounts: confirm sequence, cumulative/exclusive policy and cap.
12. Validity dates: before, during and after condition validity.
13. Currency/UoM conversion, rounding and decimal precision.
14. Returns / credit memo / debit memo pricing behavior.
15. Billing FI document: revenue, discount and tax accounts correct.
16. Incomplete pricing and missing condition record handling.

## 10. Operational controls and go-live checklist

- Signed pricing policy and approval matrix.
- Condition record ownership, validity dates and maker-checker approval.
- No overlapping/duplicate condition records for the same key and validity.
- Access sequence specificity and exclusion behavior tested.
- Authorization restrictions for VK11/VK12.
- VKOA account determination reconciled with Finance.
- Regression tests for order, delivery, billing, returns and intercompany flows.
- Cutover load, reconciliation totals and rollback plan.
- Monitor pricing analysis in sales order and billing documents after go-live.

## 11. Limitations / honesty statement

This repository is a professional implementation **blueprint and portfolio case study** based on the uploaded workbook. It does not claim that configuration has been transported into a live SAP tenant. Final field availability, table numbers, account keys, tax setup and routines must be validated in the customer's S/4HANA release and client.

## 12. Repository structure

- `config/condition_design.csv` — condition and access design register.
- `config/test_cases.csv` — business validation pack.
- `diagrams/pricing_flow.mmd` — end-to-end pricing flow.
- `diagrams/discount_waterfall.mmd` — discount decision model.
- `evidence/illustrative_discount_impact.png` — sample waterfall-style chart.
- `docs/implementation_notes.md` — concise implementation and governance notes.
