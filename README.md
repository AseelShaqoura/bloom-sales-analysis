# Bloom Store 2025 — Sales Analysis

End-to-end analysis of **2,000 online-store orders (2025)** using **Excel, Power Query and Power BI**: data cleaning and validation, a KPI workbook, an interactive Power BI project, and an executive report with three prioritized recommendations.

> **Currency note:** values are in the source file's units; the file does not contain a currency column. Figures below are therefore reported without a currency.

---

## Highlights

| KPI | Value |
|---|---|
| Net sales (delivered orders) | **114,718.55** |
| Gross sales before discount | 124,663.00 |
| Discounts | 9,944.45 (8.0% of gross) |
| Cost of goods sold | 59,372.00 |
| Gross profit | **55,346.55** |
| Profit margin | **48.25%** |
| Orders | **2,000 unique** (1,764 delivered · 154 cancelled · 82 returned) |
| Incomplete orders (cancelled + returned) | **236 (11.8%)** — value 15,512.50 |
| Units sold | 2,822 · Average order value **65.03** |
| Average customer rating | **3.86 / 5** on 1,239 ratings |
| Average delivery time | 4.19 days (delivered orders) |

### What the data shows

- **Concentrated sales:** Air Fryer 4L alone generates **31.1%** of net sales (324 units); the top two products generate **44.3%**, and the top seven **63.3%**.
- **Uneven months:** March (15,692.45) and November (15,030.80) make up **26.8%** of annual sales; July is the weakest month (6,946.55).
- **Category mix:** Home & Kitchen 47.4% · Beauty 28.8% · Accessories 9.8% · Fashion 9.5% · Kids 4.5%.
- **Leakage:** 236 orders never complete, worth **13.5%** of net sales. Digital wallet orders have the highest incomplete rate (**15.1%**) vs credit card (**10.4%**).
- **Data gaps:** 29.8% of delivered orders have no rating; the file has no cancellation reason, no shipping cost and no currency.

## Data cleaning & quality (documented)

- Raw file: **2,014 rows → 2,000 unique orders** (14 fully duplicated rows removed).
- **11 payment-method spellings unified into 4 methods** (credit card, cash on delivery, digital wallet, bank transfer).
- "Not specified" values kept explicit: 25 shipping methods, 18 cities, 12 age groups.
- Blank ratings and delivery days kept blank — **never treated as zero** (761 blank ratings, of which 525 are delivered orders).
- 501 orders have an order date earlier than the customer's sign-up date: flagged, **not deleted**, and the date field was excluded from the analysis.
- Every cleaning decision is documented in the report and the clean workbook.

## Recommendations (90 days)

1. **Stop order leakage** — cut cancellations + returns from 11.8% toward ~9%: instant WhatsApp confirmation for digital-wallet and COD orders, capture a cancellation/return reason in the system, weekly audit of the top 3 returned products. Indicative effect: ~+3,680 in recovered sales at 9%.
2. **Reduce single-product dependence and raise average order value** — cross-category bundles (e.g., Air Fryer + beauty/home item) instead of cutting the hero product's price (current discounts equal ~18% of annual profit), "add to your order" on the Air Fryer page, safety stock before March and November. Target: AOV 70+, top product share ≤ 25%.
3. **Close data-capture gaps** — post-delivery rating request, mandatory dropdowns for payment and shipping method, a validation rule blocking orders dated before customer sign-up, and currency + cancellation-reason fields. Target: rating coverage from 70.2% to 85%+.

## Repository structure

```
bloom-sales-analysis/
├── Bloom_Store_Sales_2025_Clean.xlsx   # clean data + quality log + KPI summary
├── Bloom_Sales_Dashboard/               # Power BI Project (.pbip) — open Bloom_Sales_Dashboard.pbip in Power BI Desktop
│   ├── Bloom_Sales_Dashboard.pbip
│   ├── Bloom_Sales_Dashboard.Report/    # report pages: Overview, Orders Quality
│   └── Bloom_Sales_Dashboard.SemanticModel/  # model, measures, relationships
├── Reports/
│   ├── Bloom_Executive_Report_2025.pdf  # executive report (Arabic)
│   ├── Bloom_Executive_Report_2025.md
│   └── Bloom_Executive_Report_2025.html
├── .gitignore                           # excludes Power BI local cache/settings
└── README.md
```

## Opening the Power BI project (.pbip)

1. Open `Bloom_Sales_Dashboard/Bloom_Sales_Dashboard.pbip` in Power BI Desktop.
2. The semantic model's Power Query source points to a placeholder local path: `C:\Data\Bloom_Store_Sales_2025.xlsx`. The original raw workbook is **not included** in this repository. Before refreshing, go to **Transform data → Data source settings** and point it to your local copy of the original workbook, then **Refresh**.
3. The report definition (pages: Overview and Orders Quality) and all DAX measures are included. Power BI local settings and cache files (`.pbi/localSettings.json`, `.pbi/cache.abf`) are excluded via `.gitignore`.

## Definitions & limitations

- **Net sales** = Σ(quantity × unit price × (1 − discount)) for **Delivered** orders only; cancelled and returned orders are excluded from sales, cost and profit.
- **Gross profit** = net sales − (quantity × unit cost). **Margin** = gross profit ÷ net sales.
- **Average rating** is computed on available ratings only (1,239); **average delivery time** on delivered orders only.
- **Cancellation / return rates** use all 2,000 orders as the denominator.
- **Limitations:** no currency in the source file; no cancellation/return reason and no shipping cost; 29.8% of delivered orders have no rating; sign-up dates are unreliable (501 orders predate sign-up); data covers 2025 only, so no year-over-year comparison is possible.
