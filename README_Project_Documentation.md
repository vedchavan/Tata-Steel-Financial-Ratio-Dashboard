# 📊 Tata Steel Ltd. (NSE: TATASTEEL) — Financial Statement & Ratio Analysis Dashboard

An end-to-end financial analytics and business intelligence project built using **Microsoft Excel, Power Query, DAX, and Power BI**. The dashboard transforms raw 10-year consolidated financial statements (FY17–FY26) into an interactive executive scorecard, automated ratio engine, and live valuation tracker.

---

## 🖼️ Dashboard Preview

### Page 1: Executive Summary
> High-level KPI scorecards, 10-year profitability & deleveraging trends, working capital dynamics, live market price with a custom refresh-timestamp tooltip, and analyst commentary.

![Executive Summary](screenshots/executive_summary.png)

### Page 2: Comprehensive Financial & Ratio Matrix (10Y)
> Standardized 10-year Consolidated Profit & Loss and Balance Sheet statements paired with long-term revenue, net profit, OPM, and ROCE trajectories.

![Financial Statements](screenshots/financial_statements.png)

---

## 📌 Key Financial Insights (FY17–FY26)

* **🔄 Cyclical Margin Peak & Recovery:** Operating Profit Margin (**26.02%**) and ROCE peaked in **FY22** during the post-pandemic global steel supercycle, normalized through FY24, and began recovering in FY25–FY26 (**14.80% OPM** and **17.66% ROCE** in FY26).
* **🛡️ Balance Sheet Deleveraging:** Borrowings peaked at **₹1,16,328 Cr in FY20** and were curtailed to **₹92,382 Cr in FY26**, bringing Debt-to-Equity down to **0.90x** and strengthening long-term solvency.
* **⚡ Accelerated Cash Conversion:** Days Sales Outstanding (DSO) dropped by **~80%**, from **37.7 days (FY17)** to **7.7 days (FY26)**, significantly accelerating cash collection from customers.
* **⚠️ Working Capital Deficit:** Net Working Capital shifted into negative territory from **FY24 onward** (**-₹20,944 Cr in FY26**; Current Ratio **0.79**), indicating heavier reliance on short-term operational liabilities cushioned by rapid receivables turnover.

---

## 🏗️ Architecture & Data Pipeline

### 1. Data Extraction & Cleaning (Excel + Power Query)
* **Source Data:** 10-year Consolidated P&L and Balance Sheet statements exported from Screener.in (values in ₹ Crores).
* **ETL Transformations:**
  * Unpivoted wide 10-year columns (`Mar 17`–`Mar 26`) into a normalized tabular structure (`Narration | Attribute | Value`).
  * Disambiguated duplicate `"Total"` rows into `"Total Liabilities"` and `"Total Assets"` to prevent double-counting.
  * Added a live Web API query (`TATASTEEL`) for real-time stock price updates and a `Date refresh` query (`DateTime.LocalNow()`) powering a custom hover tooltip.

### 2. Star Schema Data Model
* **Fact Tables:** `tbl_Pnl`, `tbl_Balancesheet`
* **Dimension Tables:**
  * `Dim_Year` — Shared period dimension filtering both P&L and Balance Sheet simultaneously.
  * `Dim_PnL_Order` & `Dim_BS_Order` — Custom sort-order tables using *Sort by Column* so statements display in proper accounting sequence instead of alphabetical order.

### 3. DAX Analytical Engine (`Ratios` Measure Table)
Computed 20+ dynamic ratios organized across 5 financial pillars:
* **Liquidity:** Current Ratio, Quick Ratio, Cash Ratio, Working Capital
* **Profitability:** Operating Profit Margin (OPM %), Net Profit Margin (NPM %), ROE %, ROA %, ROCE %, Asset Turnover
* **Leverage / Solvency:** Debt-to-Equity (D/E), Debt-to-Assets, Interest Coverage, Equity Multiplier, Financial Leverage
* **Efficiency:** Inventory Turnover, Debtor Turnover, Days Sales Outstanding (DSO), Days Inventory Outstanding (DIO)
* **Valuation:** Current Market Price (Live), Market Cap, Book Value Per Share (BVPS), P/B Ratio, EV/EBITDA, Price-to-Sales (P/S)

---

## 📂 Repository Structure

```text
Tata-Steel-Financial-Ratio-Dashboard/
├── README.md
├── Tata_Steel_Financial_Dashboard.pbix      # Interactive Power BI report
├── Tata_Steel_Financial_Model.xlsx          # Excel ratio model & raw Screener export
└── screenshots/
    ├── executive_summary.png                # Page 1 preview
    └── financial_statements.png             # Page 2 preview
```

---

## 🚀 How to Use
1. Clone or download this repository.
2. Open `Tata_Steel_Financial_Dashboard.pbix` in **Power BI Desktop**.
3. Use the **Select Year** slicer on *Executive Summary* to inspect KPIs for any year (`2017`–`2026`).
4. Hover over **Current Price** to view the last data refresh timestamp.
5. Click **Refresh** in Power BI Desktop to pull the latest market price from the live web source.

---

## 🛠️ Tech Stack
* **Microsoft Excel** — Financial Ratio Modeling & Verification
* **Power Query (M)** — ETL, Unpivoting, Live Web API & Refresh Timestamp
* **DAX** — Relational Filtering (`CALCULATE`, `ALL`, `IN`), Safe Ratios (`DIVIDE`)
* **Power BI Desktop** — Multi-Page Executive Dashboard, Custom Tooltips & Navigation
