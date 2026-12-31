# Why did 57% of shipments arrive late?

**Excel supply chain analysis of 180,519 order items: delivery performance and profitability**

**Skills:** Power Query · Power Pivot · DAX · PivotTables · What-If Analysis · Dashboard design

## Dashboard

<img width="1414" height="1741" alt="DASHBOARD" src="https://github.com/user-attachments/assets/90ced1f6-0c26-4d8a-b02b-062f7bdb738a" />


## Business problem
Late deliveries can hurt customer trust. This project asks: **where are deliveries late, and where is the business losing money?**

## Key findings

| Area | Finding |
|---|---|
| Delivery | **57.3%** of shipped items were late |
| First Class | Promises 1 day, takes 2: **100% late** |
| Second Class | Promises 2 days, averages about 4: **80% late** |
| Profit | 3.97M on 33.05M net sales (**12.0% margin**) |
| Categories | **Fishing** earned the most profit (756K) |

## Recommendations
1. **Reset the First Class promise** to 2 days, or fix what prevents 1-day delivery.
2. **Investigate Second Class delays**, the largest gap between promised and actual days.
3. **Review the 3 loss-making products** for pricing and discounts.

## What I did
| Step | Tool | Work |
|---|---|---|
| Clean | Power Query | Removed personal fields, fixed dates, added delay and profit categories |
| Model | Power Pivot, DAX | Date table and measures for sales, profit, margin and late rate |
| Analyse | PivotTables, formulas | Compared shipping modes, regions, categories and segments |
| Test | What-If Analysis | Estimated savings from fewer late items |
| Present | Excel charts | One-page dashboard |

## Explore the workbook
| Sheet | What you will find |
|---|---|
| Dashboard | Main figures and charts |
| Analysis, Checks | Summaries, region selector, promised vs actual delivery days |
| What-If | Savings scenarios |
| Pivot tables, Products, Order Search | Detailed breakdowns and lookups |
| Power Pivot and DAX, Power Query | How the model and cleaning were built |
| Cleaned Data | Data used for the analysis |

*Best viewed in Excel 365 on Windows.*

## Data
[DataCo Smart Supply Chain (Kaggle)](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis). The raw file is not included.

## Assumptions and limitations
- What-if costs and targets are my assumptions, not part of the data.
- Late rates count order items and exclude cancelled shipments.
- Sales patterns change from October 2017, so the monthly trend ends at September 2017.


