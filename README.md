# US Superstore Sales Dashboard · Power BI

![Dashboard](screenshots/dashboard.png)

## Overview
Interactive Power BI dashboard analysing 4 years of US retail data 
(9,994 orders, 2014–2017) to surface discount-driven profit erosion 
across categories, regions, and products.

## Key Finding
1,871 orders (18.7% of transactions) generated negative profit. 
Furniture's 2.5% margin vs Technology's 17.4% traces directly to 
discount policy — orders with ≥40% discount destroyed $122K in 
cumulative profit.

## Techniques Used
- DAX measures: `CALCULATE`, `DIVIDE`, `DATEADD`, `DISTINCTCOUNT`
- Custom DateTable with time-intelligence (MoM revenue change)
- Conditional formatting: rules-based background color on margin column
- Many-to-one relationship: DateTable → fact table
- Top N visual-level filter (Top 10 products by revenue)
- Segment + Year slicers filtering all visuals via Edit Interactions

## Tools
Power BI Desktop · DAX · Power Query
