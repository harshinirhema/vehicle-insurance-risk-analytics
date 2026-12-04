# Vehicle Insurance Claims & Risk Analytics

End-to-end portfolio underwriting and claims severity analysis of a 100-policy motor insurance sample (2014–2018), built entirely in **Microsoft Excel** using **Power Query**, dynamic risk-tiering formulas, **10 synchronized PivotTables**, and an interactive dark-mode executive dashboard.

---

## Executive KPIs & Headline Findings

| Metric | Portfolio Result | Key Takeaway |
| :--- | :---: | :--- |
| **Total Gross Premium** | **₹14,73,003** | Average ₹14,730.03 per policy across ₹9.58 Cr IDV |
| **Total Claims Paid** | **₹63,30,337** | Mean paid claim ₹1.54L vs. median ₹0.47L (3.3× skew) |
| **Portfolio Loss Ratio** | **429.8%** | Drops to **80.0%** when the top 10 outlier claims are excluded |
| **Active Claim Frequency** | **41.0%** | 41 paid-claim policies vs. 59 claim-free policies |
| **Digital Channel Share** | **71.0%** | Drives 75% of premium at a 276% LR (vs. 885% offline) |
| **Policy Renewal Rate** | **59.0%** | 59 renewed, 9 pending review, 32 expired/lapsed (>150% LR) |

---

## Key Analytical Insights
- **Severity Over Frequency:** Just **10 policies** account for **81.4%** (₹51.53L) of all claim payouts, and 6 claims exceeding ₹4L drive 67% of total losses.
- **Heavy Commercial Exposure:** Buses and trucks generate 57% of gross premium but **78% of all claims** (587% loss ratio), compared to 51% for Station Wagons and 101% for Motorcycles.
- **Mid-Life Vehicle Cohort:** Vehicles aged **12–19 years** (57 policies) account for **92% of total claim expenditures**.
- **Regional Divergence:** Tamil Nadu leads premium volume (31% of book), while Uttar Pradesh (₹17.20L single truck claim) and Rajasthan (1,158% LR) drive major losses. Delhi (83% LR) and Andhra Pradesh (88% LR) remain profitable.

---

## Workbook Architecture (5 Tabs)
1. **`Dashboard`** — 6 live KPI sparkline cards, 7 synchronized PivotCharts, 8 cross-connected slicers, and 5 navigation buttons.
2. **`Raw Data`** — 100 rows × 33 engineered columns cleaned via Power Query (standardized brand/vehicle typos, imputed ₹0 claims, derived Loss Ratio %, Risk Tier, NCB %, and Renewal Status).
3. **`Conditional Formatting`** — 13 automated visual rules (color scales, data bars, icon sets, and formula alerts).
4. **`KPI Formulae`** — 16 centralized portfolio audit formulas (`SUM`, `AVERAGE`, `COUNTIF`, `COUNTA`).
5. **`Pivot Tables`** — 10 cross-tabulations powering all dashboard visuals.

---

## Project Deliverables in This Repository
- 📊 **`Vehicle_Insurance_Dashboard_Dynamic.xlsx`** — Interactive Excel workbook with Power Query ETL, formulas, and dashboard.
- 📑 **`Vehicle Insurance Claims & Risk Analytics Case Study.pdf`** — Full 10-page technical report, formula documentation, and underwriting recommendations.
- 🖥️ **`Vehicle_Insurance_Analytics_Deck.pptx`** — 19-slide executive presentation deck.
