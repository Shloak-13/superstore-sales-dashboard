# US Superstore Sales Dashboard · Power BI

![Dashboard](screenshots/dashboard.png)

## Overview
Interactive Power BI dashboard analysing 4 years of US retail data 
(9,994 orders, 2014–2017) to surface discount-driven profit erosion 
across categories, regions, and products.

## Deliverables
- Power BI Dashboard (`.pbix`)
- Cleaned Excel File with Data Cleaning Notes
- Business Insight Summary

## Business Insights
Nearly one in five orders — 1,871 transactions, or 18.7% of all sales — actually lost the business money once discounts are factored in, meaning a meaningful share of the revenue reported at the top line is not translating into profit. The pain is concentrated in Furniture, which earns strong revenue but only a 2.5% profit margin, compared to Technology's much healthier 17.4% — the gap comes down to how heavily each category is discounted to drive sales. Orders discounted at 40% or more are the clearest culprit: on their own, they destroyed $122K in cumulative profit, effectively turning "sales" into giveaways. For a manager, this means hitting revenue targets is not the same as hitting profit targets, and the current discounting practice in Furniture is quietly undoing gains made elsewhere. The highest-leverage action is to cap or add approval requirements for discounts above roughly 20–30% in Furniture, and review why Technology sustains much stronger margins so that pricing discipline can be applied more broadly.

## Technical Details
- DAX measures: `CALCULATE`, `DIVIDE`, `DATEADD`, `DISTINCTCOUNT`
- Custom DateTable with time-intelligence (MoM revenue change)
- Conditional formatting: rules-based background color on margin column
- Many-to-one relationship: DateTable → fact table
- Top N visual-level filter (Top 10 products by revenue)
- Segment + Year slicers filtering all visuals via Edit Interactions

## Tools
Power BI Desktop · DAX · Power Query
