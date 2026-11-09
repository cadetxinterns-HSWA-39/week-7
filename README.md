# CadetX — Heavy Supplier, Inventory & Warehouse Analytics

## Week 7 submission: Supplier Contribution, Reliability, Performance Comparison, Dependency Risk, Critical Supplier Identification & Diversification

Phase 3 (Supplier, Customer & Predictive Analytics), sprint 1 of 3.

## Team

- Odetunde Olumide Temitope — Data Scientist
- Kukoyi Zainab Omotola — Data Analyst
- Nyong Asuabiat — Data Analyst

## What's in this folder

```
week-07/
├── Week7_Supplier_Analytics.ipynb   (full analysis, run end to end, outputs included)
├── README.md
├── SPRINT_NOTES_WEEK7.md
└── outputs/
    ├── supplier_contribution.csv
    ├── supplier_reliability.csv
    ├── supplier_lead_time_profile.csv
    ├── receipt_posting_by_supplier.csv
    ├── supplier_comparison_tests.csv
    ├── branch_supplier_late_rate.csv
    ├── supplier_scorecard.csv
    ├── score_rank_stability.csv
    ├── dependency_concentration.csv
    ├── supply_disruption_scenarios.csv
    ├── critical_supplier_assessment.csv
    ├── diversification_scenarios.csv
    └── charts/ (6 PNG charts)
```

To re-run the notebook, put `purchase_transactions.csv` (Week 2 folder) and `stock_ledger.csv` (Week 3 folder) in a `data/` folder next to the notebook, or point `DATA_DIR` at them. `sales_transactions.csv` is optional (used only for the purchase-vs-sales scale check). In Google Colab the notebook switches automatically to the Drive copies (`Cadex/HEAVY_SUPPLIERS_WAREHOUSE PROJECT/week-02/week-02` and `week-3`) and writes outputs to `week-07/outputs` there.

## Ground rules

- Spend = `line_total`, ex-GST, on **Received** purchase orders only (155,495 PO lines on 24,000 POs; 140,077 received lines on 21,630 POs). Cancelled POs (15,418 lines on 2,370 POs) are counted separately.
- Supplier KPIs follow the Week 3 definitions: on-time delivery rate (received on or before the expected date), PO fulfilment rate and average procurement lead time.
- Currency is INR; 1 cr = 10 million. Received spend is Rs 31,202.7 cr ex-GST (Rs 39,760.2 cr incl. GST). Order dates run 2019-01-01 to 2024-12-31.
- A difference between suppliers is flagged only if it is significant (p < 0.05) **and** the best-vs-worst gap is at least 25% (the Week 6 rule).
- Concentration thresholds are conventions, not data fields: HHI below 0.15 is unconcentrated and above 0.25 concentrated; one supplier above 25% of spend is flagged.

## Results

### 1. Supplier contribution
Spend is split almost exactly evenly across the eight suppliers.
- Spend share runs from **12.09% (SUP0002) to 12.90% (SUP0005)**, against an equal split of 12.5%. Yearly shares stay within 11.3% to 13.7%.
- HHI is 0.1250, an effective number of **8.0 suppliers out of 8**.
- All 8 suppliers serve all 30 products and all 180 branch–product positions. The top supplier in any product holds 12.9% to 13.9%, and in any category 12.8% to 13.7%.

### 2. Reliability
| Measure | Lowest supplier | Highest supplier | Network |
|---|---|---|---|
| On-time delivery rate | 84.20% (SUP0008) | 85.33% (SUP0005) | 84.9% |
| Cancelled POs | 9.41% (SUP0006) | 10.28% (SUP0002) | |
| Late by more than 3 days | 8.1% (SUP0005) | 9.2% (SUP0003) | |
| Mean delay (days) | 0.49 | 0.55 | 0.51 |

- PO fulfilment is 90.1%. Average lead time is 17.9 days against 17.4 planned.
- Actual lead times sit about half a day above plan for every supplier. That slip is 1.7% of a 28-day plan but 5.2% of a 10-day plan.
- **The declared reliability score does not predict delivery.** Late rate by score group is 14.9%, 15.4% and 15.2% for scores 3, 4 and 5 (chi-square p = 0.70).

### 3. Performance comparison
- **0 of 7 observed KPIs differ significantly** between suppliers (p-values 0.47 to 0.97). The largest observed gap is 13.3% (late by more than 3 days).
- Branch × supplier: 48 pairs of 401 to 490 POs each have late rates of 13.0% to 17.8%. None passes the Bonferroni-corrected limit (|z| > 3.28).
- What does differ is contractual: planned lead time 10 to 28 days, import duty 5% to 15%, declared score 3 to 5. Faster suppliers charge more duty (Spearman −0.91).

Scorecard on the three contract attributes (speed, duty, declared reliability), equal weights:

| Rank | Supplier | Score (0–100) |
|---|---|---|
| 1 | SUP0002 Guangzhou Local Vendor | 76.7 |
| 2 | SUP0001 Shenzhen OEM | 73.3 |
| 3 | SUP0007 Suzhou Local Vendor | 63.0 |
| 4 | SUP0003 Shanghai Distributor | 62.2 |
| 5 | SUP0008 Hangzhou OEM | 53.7 |
| 6 | SUP0004 Ningbo Distributor | 41.9 |
| 7 (tied) | SUP0005 Tianjin OEM, SUP0006 Qingdao Distributor | 33.3 |

This ranks contract terms, not observed performance. Rank stability under 5,000 random weightings is in `score_rank_stability.csv`.

### 4. Dependency risk
- No supplier is above 25% of spend and no branch–product position is single-sourced (top share averages 14.8%, maximum 17.3%).
- **The concentration is geographic.** All suppliers are in China, and East China holds **62.4% of spend** (region effective number 2.14 of 3). Zhejiang is the top province at 24.8%.
- Disruption scenarios re-spread a lost supplier's spend pro rata over the others:
  - Losing any one supplier needs +13.8% to +14.8% volume from each remaining supplier.
  - Losing South China (24.7% of spend, 2 suppliers) needs +32.9%.
  - Losing East China (62.4%, 5 suppliers) needs **+165.8%** from the other three, lengthens spend-weighted lead time by 1.74 days and lowers duty by 1.22 pp.
  - Losing North China (12.9%, 1 supplier) needs +14.8%.
  - The data has no supplier outside China, so a loss of the whole country has no alternative.

### 5. Critical suppliers
No supplier is critical by volume (largest 12.9%). By role, a supplier is critical if losing it makes the network's spend-weighted lead time or import duty **5% or more worse**:
- **Speed role:** SUP0006 (+1.07 days, +6.1%) and SUP0002 (+1.02 days, +5.9%). SUP0007 is just below at +4.5%. The three fast suppliers (lead 12 days or less) carry 37.1% of spend, and each has two others who can cover the role.
- **Cost role:** SUP0005 (+0.66 pp, +7.0%) and SUP0008 (+0.64 pp, +6.8%). The two low-duty suppliers carry 25.5% of spend, and each has only one other who can cover the role.
- Sensitivity: 3 speed and 2 cost suppliers at a 3% threshold, 2 and 2 at 5%, none at 7.5% or 10%. The result is therefore sensitive to the threshold.

### 6. Diversification
| Strategy | Lead time (days) | Import duty | Effective suppliers | East China share |
|---|---|---|---|---|
| Current mix | 17.45 | 9.47% | 8.0 | 62.4% |
| Cost-led (cap 25%) | 22.0 (+4.5) | 6.5% (−2.97 pp) | 4.0 | 75% |
| Speed-led (cap 25%) | 12.0 (−5.5) | 12.5% (+3.03 pp) | 4.0 | 75% |
| East China capped at 50% | 17.80 (+0.35) | 9.23% (−0.24 pp) | 7.5 | 50% |

Speed and duty pull in opposite directions, and either focused strategy halves the supplier base and pushes East China to 75%. Capping East China at 50% reduces regional exposure at almost no cost in lead time or duty. Results are shown in percentage points of duty, not rupees.

### 7. Hand-offs
- **Ledger tie-out (Week 3):** 91.0% of received PO positions have a ledger receipt, and 8.1% of PO units (1,802,480) are never posted. The unposted share is 8.7% to 9.2% by supplier (p = 0.82), so it is a ledger gap, not a supplier issue.
- **Week 9:** `supplier_lead_time_profile.csv` gives per-supplier lead time mean (10.5 to 28.5 days), spread (SD about 1.7 days) and P90 (planned + 2 or 3 days) for forecasting.

## Caveats

- **Near-uniform data.** Observed delivery, price and cancellation do not differ between suppliers, and planned lead times are fixed per supplier. The analysis reports this rather than inventing differences.
- **Import-duty assumption.** Duty is assumed not to be included in `line_total`. Duty results are shown as percentage-point changes only.
- **Scale flag.** Purchases are about 18.1× delivered sales for every product (17.4 to 19.2). Absolute purchase amounts are shown as recorded, but conclusions use shares, rates and days.
- **Geography is inferred** from provinces and `china_tax_id`, not from an explicit country field.
- **Scorecard** weights are equal by choice, and it scores contract terms, not outcomes.
- Concentration thresholds (HHI, 25% share, 5% role rule) are conventions.
