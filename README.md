# Financial Dashboard Case Study

This project demonstrates a financial dashboard for banking KPIs using Excel/Power BI.

## Dataset
Synthetic monthly dataset (`data/bank_loans.csv`) from 2019-2023 with fields:
- Month
- Region (North, South, East, West, Central)
- Segment (Retail, SME, Corporate)
- Loans Disbursed
- Deposits Collected
- Non-Performing Assets (NPA)

## Key KPIs
- Total Loans & Deposits (trend over time)
- NPA % by Region
- Loan-to-Deposit Ratio by Segment
- Growth Rates across Regions & Segments

## Visuals
Pre-generated visuals available in `outputs/`:
- ![KPI Cards](outputs/kpi_cards.png)
- ![Growth Trend](outputs/growth_trend.png)
- ![NPA by Region](outputs/npa_by_region.png)
- ![LDR by Segment](outputs/ldr_by_segment.png)

## How to Use
1. Load `data/bank_loans.csv` into Excel or Power BI.
2. Create dashboards:
   - Line chart for Loans & Deposits trends
   - Bar charts for NPA % by Region and LDR by Segment
   - KPI cards for overall totals and growth rates
   - Add filters for Region, Segment, Year
3. Export the visuals as PDF or images for reports.

## Deliverables
- Data: `data/bank_loans.csv`
- Outputs: `outputs/` folder with sample plots
- Power BI/Excel dashboard file (to be created by the user)
