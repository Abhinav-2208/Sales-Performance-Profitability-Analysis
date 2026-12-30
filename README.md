# Sales Performance & Profitability Analysis Dashboard

## 1. Project Overview

An interactive Excel dashboard developed to analyse sales performance, revenue, costs and profitability across customers, industries, business streams and geographical locations.

**Key Highlights:**
- Automated data extraction and transformation using Power Query.
- Multi-table relational data modelling using Power Pivot.
- DAX-based KPI calculations and measures.
- Interactive dashboards with Pivot Charts and slicers.
- External source file connectivity and refreshable reporting.

## 2. Business Requirements

The dashboard was designed to address the following business requirements:

- **Revenue Analysis:** Track total revenue across customers, industries, cities and business streams.
- **Cost Analysis:** Monitor overall costs and monthly cost trends.
- **Profitability Analysis:** Evaluate total profit, profit margin and customer-wise profitability.
- **Customer Performance:** Identify top revenue-generating customers and analyse customer contributions.
- **Industry Analysis:** Compare revenue and profitability across industry segments.
- **Geographical Analysis:** Analyse revenue distribution across cities.
- **Trend Analysis:** Monitor monthly revenue, cost and profitability trends.
- **Interactive Reporting:** Enable dynamic analysis using financial-year and quarterly filters.

## 3. Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Excel | Dashboard development and reporting |
| Power Query | Data extraction, transformation and cleaning (ETL) |
| Power Pivot | Data modelling and table relationships |
| DAX | KPI calculations and analytical measures |
| Pivot Tables | Data summarisation and analysis |
| Pivot Charts | Interactive data visualisation |
| Slicers | Dynamic filtering and dashboard interaction |

## 4. Data Sources

- Integrated data from external Excel source files using Power Query.
- Used customer, revenue, headcount, department and date-related datasets.
- Incorporated Domestic and Intercompany customer datasets.
- Consolidated and structured data for reporting and analysis.
- Configured source connections to support data refresh when underlying source files are updated.

**Data Model Tables:**
- Customer Consolidated
- Department
- Date
- Revenue
- Headcount Data
- Domestic
- Intercompany
## 5. Data Transformation (Power Query ETL)

- Connected to external Excel source files using Power Query.
- Extracted and consolidated data from multiple datasets.
- Performed data cleaning, formatting and standardisation.
- Transformed raw datasets into structured tables for analysis.
- Prepared datasets for integration into the Power Pivot data model.
- Configured refreshable queries to reflect source-file updates upon refresh.
## 6. Data Modelling (Power Pivot)

- Developed a relational data model using Power Pivot.
- Integrated seven tables: Customer Consolidated, Department, Date, Revenue, Headcount Data, Domestic and Intercompany.
- Established table relationships to support cross-table analysis.
- Incorporated a dedicated Date table for time-based reporting.
- Structured the data model to support DAX calculations and interactive reporting.
![Power Pivot Data Model](Screenshots/Data_Model.png)

## 7. DAX Measures & KPI Calculations

Developed DAX measures in Power Pivot to calculate and monitor key business performance indicators.

**Key Measures:**
- Total Revenue
- Total Cost
- Total Profit
- Profit Margin (%)
- Active Customers

These measures support dynamic KPI reporting and profitability analysis across different business dimensions and reporting periods.

## 8. Dashboard Preview

The interactive dashboard provides a consolidated view of business performance through KPI cards, Pivot Charts and interactive slicers.

### Dashboard Overview

![Sales Performance Dashboard](Screenshots/Dashboard_Preview.png)

**Dashboard Components:**
- Revenue, Cost, Profit and Profit Margin KPIs.
- Customer-wise revenue and profitability analysis.
- Monthly revenue, cost and profit trends.
- Industry-wise revenue and profitability.
- City-wise revenue distribution.
- Business stream performance analysis.
- Interactive slicers for dynamic reporting.
## 9. Key Business Insights

The dashboard enables management to:

- Monitor overall revenue, cost and profitability performance.
- Identify high-performing and low-performing customers.
- Evaluate customer-wise profit contribution.
- Track monthly revenue, cost and profitability trends.
- Compare business performance across industries and business streams.
- Analyse geographical revenue distribution across cities.
- Support data-driven business decisions through interactive reporting.
## 10. How to Use the Dashboard

1. Download the Excel dashboard workbook from the `Dashboard` folder.
2. Open the workbook using Microsoft Excel Desktop.
3. Ensure the required source files are available at the configured file paths.
4. Update the source data files when new data is available.
5. Navigate to **Data → Refresh All** to update Power Query queries and the data model.
6. Use dashboard slicers to filter and analyse business performance.
7. Explore KPI cards, charts and trends for detailed analysis.

**Note:** Dashboard refresh requires compatible source files and valid file paths. Excel Desktop is recommended for full Power Query, Power Pivot, DAX and slicer functionality.
