# Online Retail Sales Analysis | Python (pandas)

I first analysed a 10,000-row sample of this dataset in Excel. Here I used **pandas in Google Colab** to clean and analyse the **full 541,909-row dataset** (Dec 2010 – Dec 2011, prices in £).

## Questions
1. How did revenue change month by month?
2. Which countries drive revenue?
3. Which products earn the most?
4. How concentrated is revenue among customers, and how many return?
5. When do customers shop?

## Data cleaning
| Step | Rows removed |
|---|---|
| Exact duplicate rows | 5,268 |
| Cancelled orders (InvoiceNo starting with "C") | 9,251 |
| Zero or negative quantity/price | 2,512 |
| Two huge orders cancelled within minutes (74,215 and 80,995 units) | 2 |
| **Final dataset** | **524,876 rows** |

I found the two huge orders when "PAPER CRAFT, LITTLE BIRDIE" showed up as a top product. The cancellation rows had been removed, but the original orders were still counted as sales.

## Key findings
- **£10.4M revenue** from 19,958 orders and 4,337 customers (average order value £520.92)
- Revenue **almost doubled from August to November 2011** (£0.76M → £1.50M)
- The **UK generated 84.2%** of revenue; the Netherlands, EIRE and Germany were next (2–3% each). My 10,000-row sample had overstated the UK's share (91%)
- The **top 10% of customers produced 60.4%** of customer revenue; 65.6% of customers ordered more than once
- **No orders on Saturdays**; most revenue between **10 AM and 3 PM**, which suggests many customers are businesses

## Recommendations
- Increase stock and start marketing in August–September, before the autumn peak
- Loyalty / account-manager program for the top 10% of customers
- Test promotions in the Netherlands, EIRE and Germany to reduce dependence on the UK
- Follow-up offers to win back one-time buyers

## Charts
![Monthly revenue](monthly_revenue.png)
![Top countries](top_countries.png)
![Top products](top_products.png)
![Revenue by day](revenue_by_day.png)
![Revenue by hour](revenue_by_hour.png)

## Tools
Python, pandas (including built-in plotting), Google Colab
