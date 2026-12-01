SwiftRoute Logistics | Business Intelligence & Delivery Performance Analytics

Power BI · Power Query · DAX

Dashboard Preview

1. Project Overview

SwiftRoute Logistics is a Nigerian logistics and delivery company operating across multiple cities and regions.

This project explores the company’s financial performance, shipment operations and delivery efficiency through an end-to-end Power BI business intelligence workflow.

Working with 100,000 raw shipment records, I performed data cleaning, preparation, validation, transformation and analysis using Power Query and Power BI.

The final prepared dataset contained 98,000 shipment records, following the removal of 2,000 duplicate records and other data preparation activities.

The objective was not simply to build dashboards, but to investigate operational patterns, identify areas requiring management attention and translate analytical findings into practical business recommendations.

2. Business Problem

Management required a clearer understanding of the company’s performance across several dimensions:

* Revenue and profitability across destination regions.
* Financial contributions from carriers and package categories.
* Shipment volumes and delivery performance.
* Regional concentrations of delivery delays.
* Service-type profitability and delivery reliability.
* The relationship between shipment distance and delivery delays.

The central analytical challenge was to understand whether strong financial performance was being accompanied by equally strong operational performance, and to identify areas where management intervention could improve efficiency.

3. Dataset Overview

Attribute	Description
Dataset	SwiftRoute Logistics Shipment Dataset
Raw records	100,000
Prepared records	98,000
Duplicate records removed	2,000
Number of columns	20
Business domain	Logistics and Supply Chain
Geographic coverage	Multiple Nigerian cities and regions

Dataset contents

The dataset contains shipment-level information covering:

* Shipment identifiers and transaction dates.
* Customer identifiers and customer segments.
* Origin cities, destination cities and destination regions.
* Warehouses and logistics carriers.
* Service types and package categories.
* Package weight and shipment distance.
* Shipping costs, revenue and profit.
* Delivery status and recorded delay days.
* Payment methods.

Dataset organisation

* data/raw/ — Original 100,000-record shipment dataset.
* data/prepared/ — Cleaned 98,000-record dataset used for analysis.

Both dataset versions are included to demonstrate the data preparation process.

4. Tools and Technologies

Technology	Application
Power BI	Data modelling, interactive reporting and business intelligence
Power Query	Data cleaning, transformation, standardisation and preparation
DAX	KPI calculations, analytical measures and filter-context management
Decomposition Tree	Interactive investigation of operational performance and delivery delays

Power BI served as the primary analytical and reporting environment, with Power Query supporting data preparation and DAX enabling the development of business measures and KPIs.

5. Data Preparation and Transformation

The project began with 100,000 raw shipment records.

The preparation process involved:

* Identifying and removing duplicate records.
* Removing 2,000 duplicate records, resulting in 98,000 prepared records.
* Standardising inconsistent categorical values.
* Reviewing and correcting unsuitable data types.
* Preparing date and numerical fields for reliable analysis.
* Validating the prepared dataset before subsequent analysis.

Power Query was used extensively to clean, transform and prepare the data for analysis.

The prepared dataset was subsequently used for data modelling, DAX calculations and dashboard development in Power BI.

6. Power BI Dashboard

The final Power BI report contains five analytical pages, each addressing a different aspect of business performance.

Page 1 — Logistics Performance Overview

Provides an executive view of financial and operational performance through eight KPI cards:

* Total Revenue
* Total Profit
* Total Shipments
* Late Shipment Rate
* Total Delay Days
* Lagos Revenue
* Lagos Delayed Shipments
* South West Delay Days

The page also presents revenue trends, profit versus revenue and regional revenue distribution.

Page 2 — Revenue & Profit Analysis

Examines financial contributions across carriers, package categories and destination cities, alongside regional delays, carrier delivery performance and shipment-status distribution.

Page 3 — Business Insights & Performance

Investigates relationships between operational and financial performance, including:

* Profitability and delivery reliability by service type.
* Revenue versus profit across destination regions.
* Shipment distance bands and late shipment rates.
* Interactive filtering by region, package category, customer type, carrier and service type.

Page 4 — Key Insights & Strategic Recommendations

Translates analytical findings into three management priorities:

1. Delivery Operations Optimisation.
2. Profitable Regional Growth.
3. Retail Customer Retention.

Page 5 — Delivery Delay Analysis

Uses Power BI’s Decomposition Tree to investigate accumulated delivery delay days across operational dimensions.

The analysis progressively examines destination regions, cities, logistics carriers, shipment distance bands and service types to identify where the delay burden is concentrated.

7. Key Business Findings

The analysis revealed several important financial and operational patterns.

Financial Performance

* Total revenue: approximately ₦1.14 billion.
* Total profit: approximately ₦490.14 million.
* Total shipments: approximately 98,000.

Regional Revenue Concentration

The South West generated approximately ₦401.4 million, representing about 35% of total revenue and making it the highest-revenue destination region.

Regional Delivery Delays

The South West recorded the highest accumulated regional delay burden, with 33,877 delay days.

Lagos contributed 19,665 days, followed by Ibadan with 7,573 days.

Carrier Performance

SwiftHaul generated the highest total revenue among the six carriers.

However, FedEx recorded the highest revenue per shipment at approximately ₦11,744.55, highlighting the difference between total financial contribution and average shipment value.

Service-Type Profitability and Reliability

Standard service generated the highest total profit, approximately ₦248 million, but also recorded the highest late shipment rate at 22.52%.

Express recorded a late shipment rate of 19.04%, while Same Day recorded the lowest rate at 18.53%.

This highlights an important distinction between financial performance and operational reliability.

Distance and Delivery Performance

The late shipment rate increased across shipment distance bands:

* Short distance: 12.58%.
* Very long distance: 28.15%.

This indicates an association between longer shipment distances and higher late shipment rates within the analysed dataset.

8. Decomposition Tree Investigation

One of the most valuable analytical components of this project was the investigation of delivery delays using Power BI’s Decomposition Tree.

Rather than relying solely on the overall delay figure, I used the visual to progressively investigate the dimensions contributing to accumulated delivery delays.

The investigation revealed:

Analytical dimension	Finding
Destination region	South West recorded 33,877 delay days
Destination city	Lagos contributed 19,665 days
Logistics carrier	SwiftHaul accounted for 5,494 delay days within Lagos
Distance band	Very-long-distance shipments contributed 2,329 days within the investigated segment
Service type	Standard service accounted for 1,444 days within the investigated segment

The distance and service figures represent findings within the selected drill-down path, not necessarily the overall totals for those categories.

This approach provided a more detailed understanding of where the delay burden was concentrated and helped identify specific operational areas requiring management attention.

The Decomposition Tree demonstrated how interactive analytical tools can move an investigation beyond high-level KPIs towards more targeted business questions.

9. Strategic Recommendations

Based on the findings, three strategic priorities emerged.

1. Delivery Operations Optimisation

Prioritise operational improvements across high-delay segments, particularly:

* High-delay regional and city combinations.
* SwiftHaul delivery performance within Lagos.
* Very-long-distance shipments.
* Standard service delivery execution.

Review carrier capacity, route efficiency and service processes to identify operational constraints and improve delivery reliability.

2. Profitable Regional Growth

Prioritise profitable growth opportunities in the South West region, particularly Lagos.

Strengthen strategic partnerships with SwiftHaul and GIG Logistics while addressing operational constraints.

Improve Standard service delivery processes to preserve its profitability while reducing accumulated delays.

3. Retail Customer Retention

Prioritise customer retention by improving operational efficiency and delivery coordination, particularly across important retail routes originating from Kaduna, Ibadan and Onitsha.

Strengthen delivery reliability and destination coverage across high-demand routes.

Align package handling and service capacity with demand for Home & Living, Electronics, and Food & Beverages to deliver a more consistent customer experience.

10. Project Deliverables

The repository contains:

* Original raw shipment dataset (100,000 records).
* Prepared and cleaned shipment dataset (98,000 records).
* Five individual Power BI dashboard screenshots.
* Combined five-page dashboard overview.
* SwiftRoute Power BI case-study infographic.
* Project documentation and analytical findings.

11. Analytical Considerations and Limitations

The findings represent patterns observed within the available shipment dataset.

A few considerations are important when interpreting the results:

* Accumulated delay days measure the recorded delay burden, not necessarily the number of delayed shipments.
* Higher late shipment rates across longer distance bands indicate an association, not proof of direct causation.
* Total carrier revenue and average revenue per shipment measure different aspects of financial contribution.
* Decomposition Tree results depend on the selected dimensions and filter context.
* Strategic recommendations should be evaluated alongside operational capacity, service commitments and other relevant business constraints.

12. Conclusion

The SwiftRoute Logistics project demonstrates an end-to-end approach to business intelligence, moving from raw operational data through data preparation, validation and analysis to interactive reporting and management recommendations.

Beyond developing a five-page Power BI dashboard, the project involved investigating unexpected results, validating calculations, examining relationships between operational variables and identifying areas where management attention could improve business performance.

The central takeaway is that effective data analytics goes beyond reporting what happened. It involves investigating why a pattern matters, understanding what the evidence supports and translating findings into practical business decisions.

⸻

TECH STACK: Power BI | Power Query | DAX

PROJECT DOMAIN: Logistics | Supply Chain | Business Intelligence | Operational Analytics
