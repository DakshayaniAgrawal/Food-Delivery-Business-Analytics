# Food Delivery Business Analytics Dashboard

**Dakshayani Agrawal · IIT Delhi**  
Power BI Desktop · Power Query · DAX

Which restaurants drive revenue, and where do customers experience late deliveries? This three-page report explores those questions using a Zomato-style practice dataset.

[Download the Power BI report](report/Food-Delivery.pbix) · [Explore the visual and field guide](docs/Visuals.md)

## Explore the report

| Page | What to try |
| --- | --- |
| Executive Overview | Choose a year and cost bucket. Compare the monthly revenue trend with order volume, average order value and the top restaurants by revenue. |
| Customer & Delivery Insights | Select a month, compare late delivery percentages across cities and check the share of repeat customers for that period. |
| Restaurant Performance | Filter by online ordering or table booking. Use the cost-for-two versus rating scatter plot to find similarly priced restaurants, then compare their orders and revenue in the table. |

The **Restaurant Tooltip** adds context on hover with revenue, orders, average delivery time, average rating and order volume by cost bucket.

## 12 measures used in the report

| Business question | Power BI measures |
| --- | --- |
| How much do customers spend? | Total Revenue, Total Orders, Average Order Value |
| How often do customers return? | Total Customers, Repeat Customers, Repeat Customer %, Order Per Customer |
| How reliable is delivery? | Average Delivery Time, Late Delivery % |
| How do restaurant partners perform? | Total Restaurants, Revenue Per Restaurant, Average Rating |

## Reading the numbers

A useful first investigation is to compare two months with different revenue totals. Check whether order volume, average order value or both changed. Then apply the same cost bucket to each period to see whether the pattern holds within a price segment.

Repeat customer share describes repeat purchasing. Measuring retention across months would require tracking the same customer cohort over time. City-level delays and repeat purchasing appear on the same page, but their association alone cannot establish causation.

## Open locally

1. Download the PBIX from the report link above using GitHub’s raw download button.
2. Open it in Power BI Desktop and explore the saved data before refreshing.
3. To inspect a measure, select it under Orders in the Data pane. Open **Transform data** to review the Power Query steps.

The original source files are separate from this repository. Refreshing requires access to those files and updating their paths in Power Query.

## Credit

Built following [Dhanesh Malviya’s Power BI walkthrough at Sheryians AI School](https://www.youtube.com/watch?v=xj-ByfvYtuQ). This is an educational portfolio project using practice data. It makes no claims about Zomato’s actual business results.
