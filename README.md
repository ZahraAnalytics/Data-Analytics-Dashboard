# Supply Chain Data Analysis (Interactive Dashboard creation using MS Excel)

## Project Objective
To create a supply chain performance report that shows where late deliveries happen and which markets and products drive sales, so the business can improve its delivery service.

## Dataset used
- <a href="Supply_Chain_Dashboard.xlsb">Excel workbook (data and dashboard)</a>
- <a href="https://data.mendeley.com/datasets/8gx2fvg2k6">Original source: DataCo Smart Supply Chain (Constante, Silva and Pereira, CC BY 4.0)</a>

## Questions (KPIs)
- Which shipping mode has the highest late delivery risk?
- Which regions have poor fulfilment performance?
- Which market generates the highest sales and profit?
- Does any market make a loss?
- Which product categories contribute the most revenue?
- Which products perform best?
- Where are operational bottlenecks occurring?
- How does delivery performance change over time?

- Dashboard Interaction <a href="Dashboard_Image.png">View Dashboard</a>

## Process
- Cleaned the data in Power Query: removed unneeded columns, trimmed text and checked for duplicates.
- Made country names, region names, dates and number formats consistent.
- Loaded the data into the Excel Data Model.
- Created PivotTables to answer the questions above.
- Combined the charts into one dashboard with slicers and a timeline.

## Dashboard

*The dashboard sheet is protected to prevent accidental changes. You can still filter it using the slicers and timeline.*

![Supply Chain Dashboard](Dashboard_Image.png)

## Project Insight (2015 orders)
- 20,904 orders generated $12.34M in sales and $1.32M in profit.
- 54.86% late delivery risk, with 3.50 average shipping days.
- First Class has the highest late delivery risk (95.8%), followed by Second Class (77.1%).
- South Asia, Western Europe and Southeast Asia have the highest regional risk (about 56–57%).
- LATAM leads in sales and profit, and no market makes an overall loss.
- Fishing is the top product category (about $2.50M in sales).

## Final Conclusion
To improve delivery performance, the business should first review its First Class and Second Class delivery promises and carrier capacity, then monitor the highest-risk regions every month.
