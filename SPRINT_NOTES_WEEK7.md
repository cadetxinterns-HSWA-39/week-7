# Sprint Notes — Week 7

## Team

- Odetunde Olumide Temitope — Data Scientist
- Kukoyi Zainab Omotola — Data Analyst
- Nyong Asuabiat — Data Analyst

**Scrum Master this week:** _(to be filled in by the team)_

**Sprint scope:** Supplier Contribution Analysis, Supplier Reliability, Supplier Performance Comparison, Supplier Dependency Risk, Critical Supplier Identification, Supplier Diversification

## What was completed

- Built `Week7_Supplier_Analytics.ipynb`, run end to end, producing twelve result tables and six charts, with ten data validation checks (all pass).
- Measured each supplier's share of received spend, by year, product, category and branch–product position, with HHI and effective number.
- Calculated on-time rate (with 95% Wilson intervals), cancellation, PO fulfilment and lead-time slip for each supplier, and tested the declared reliability score against observed delivery.
- Compared suppliers on seven observed KPIs and three contract attributes, plus a 48-pair branch × supplier grid, and scored them with a rank-stability test under 5,000 random weightings.
- Measured dependency by supplier, province, region, type, lead-time band and country, and ran disruption scenarios for each supplier, region and the whole network.
- Identified role-critical suppliers with a 5%-worse rule and a sensitivity table, and compared four allocation strategies.
- Tied supplier receipts to the stock ledger and left a lead-time profile for Week 9.

## Decisions made

- Spend is `line_total` ex-GST on Received POs only; cancelled POs are reported separately.
- A difference is flagged only if it is significant (p < 0.05) and the gap is at least 25%, as in Week 6.
- Criticality is judged by role: a supplier is critical if losing it makes network lead time or import duty 5% or more worse. An earlier min–max index was dropped because it amplified noise.
- The scorecard uses only recorded contract attributes (speed, duty, declared reliability), since observed KPIs do not differ.
- Disruptions re-spread a lost supplier's spend pro rata. Duty is assumed not included in `line_total`, so duty effects are shown in percentage points, not rupees.
- Absolute purchase amounts are shown as recorded, but conclusions rely on shares, rates and days because of the 18.1× purchase-to-sales scale gap.

## Findings

- Spend is split almost evenly: each supplier carries 12.1% to 12.9%, effective number 8.0 of 8. No supplier is above 25% and no position is single-sourced.
- Observed delivery, price and cancellation do not differ between suppliers (0 of 7 KPIs significant; on-time 84.2% to 85.3%).
- The declared reliability score does not predict late deliveries (p = 0.70).
- Suppliers differ in contract terms only: lead time 10 to 28 days, import duty 5% to 15%, and faster suppliers charge more duty (rho −0.91).
- The real concentration is geographic: all suppliers are in China and East China holds 62.4% of spend. Losing it would need +166% volume from the remaining suppliers.
- Four suppliers are critical by role at the 5% rule (SUP0006 and SUP0002 for speed, SUP0005 and SUP0008 for low duty), but none at 7.5%, so the list is threshold-sensitive.
- Capping East China at 50% costs +0.35 days and saves 0.24 pp of duty. Cost-led and speed-led strategies halve the supplier base and push East China to 75%.
- 8.1% of received PO units have no ledger receipt, with no supplier pattern (p = 0.82).

## Open items

- No supplier outside China is in the data, so country-level diversification cannot be assessed.
- Import duty treatment (included or not in `line_total`) should be confirmed with the data owner.
- The purchase-to-sales scale gap (18.1×) and the 8.1% ledger gap from Week 3 are still unresolved.
- Fixed planned lead times and uniform outcomes suggest the supplier fields may be generated or defaulted; worth confirming their source.

## Next steps

Week 8: Customer Analytics. Week 9: Predictive Analytics, using `supplier_lead_time_profile.csv` for lead-time forecasting.
