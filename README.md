# 📊 Samsung Business Intelligence & Market Performance Dashboard

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Data-Analysis](https://img.shields.io/badge/Analytics-Data_Driven-blue?style=for-the-badge)](#)


An advanced, enterprise-grade interactive Power BI dashboard engineered to track, analyze, and optimize Samsung's global business operations, market share dynamics, product portfolio performance, and financial metrics. This business intelligence solution transforms multi-source tabular data into high-fidelity, actionable strategic insights.


An end‑to‑end Power BI analytics solution simulating Samsung Electronics' global supply chain — from raw material procurement to final customer sale — across 2 fiscal years, 5 fact tables, and 6 interactive report pages.

</div>


📌 Project Overview

This project is an end-to-end business intelligence solution built in Power BI that models the complete operational lifecycle of a consumer electronics company — using Samsung as the brand case study — from raw component procurement, through production and inventory, to shipment and final sales.

It is designed to answer the kinds of questions a real supply chain & commercial analytics team would ask:


💰 Where is revenue and profit actually coming from — by product, category, customer, and region?
🏭 Are our manufacturing plants producing efficiently, and where are defect rates concentrated?
🚢 Are shipments arriving on time, which carriers underperform, and why do delays happen?
📦 Is inventory sitting at healthy levels, or are SKUs breaching reorder points?
🤝 Which suppliers deliver the best quality at the best cost and lead time?


The dataset spans January 2023 – December 2024, covering 16 SKUs across 5 product categories, 7 global suppliers, 6 manufacturing/warehouse facilities, and 5 major retail/B2B accounts.


💡 Note: The underlying data is a realistic, fully-relational synthetic dataset built to mirror Samsung's real product lines, facilities, and supplier ecosystem — created specifically to showcase data modeling, DAX, and dashboard design skills end-to-end.




🖼 Live Dashboard Preview


Replace the placeholders below with real screenshots once exported from Power BI (File → Export → Export as image, or simply paste screenshots into assets/screenshots/).





💵 Commercial Performance




📱 Smartphones dominate the portfolio, contributing $98.7M (≈56%) of total revenue — more than all other categories combined.
👑 The Galaxy S24 Ultra is the single best-selling SKU at $34.5M in revenue, followed by the Galaxy Z Fold5 ($27.7M) and Galaxy Z Flip5 ($14.8M) — the foldable line alone generates over $42M.
🌍 Revenue is geographically balanced but USA leads with $72.8M (driven by Amazon + Best Buy), followed by India ($36.5M via Flipkart), Germany ($35.4M via MediaMarkt), and South Korea ($32.2M via Samsung's own direct channel).
🤝 Amazon.com Inc. is the top revenue account ($36.8M), narrowly ahead of Flipkart and Best Buy — the top 3 accounts are within 2% of each other, indicating a healthy, non-concentrated customer base.



🏭 Production & Quality


⚙️ 3.83M units were produced across both manufacturing plants over the period, with 24,102 defective units — an overall defect rate of 0.68%, well within typical consumer electronics tolerance (<1%).
🇰🇷🇻🇳 Production is split across Gumi (South Korea) — smartphones and appliances — and Thai Nguyen (Vietnam) for mobile assembly, reflecting Samsung's real-world manufacturing footprint.


🚚 Shipment & Logistics

StatusShare of Shipments✅ Delivered75.3%🚛 In Transit15.2%⏱️ Delayed7.6%🔄 Processing1.9%


📦 Across 7,500 shipments and 9 global carriers, the network maintains a strong 75.3% on-time-delivered rate, but ~1 in 13 shipments is delayed.
⚠️ The leading causes of delay are Carrier Capacity constraints and Documentation Issues, followed closely by Port Congestion and Customs Clearance — pointing to logistics-network and trade-compliance bottlenecks rather than product or factory issues.
💸 Total shipping spend across the period: $19.4M.


📦 Inventory Health


🔴 ~40% of inventory snapshots fall below the reorder point, signalling a meaningful restocking risk across the network if left unmanaged.
🟢 Only 2.2% of snapshots dip below the safety-stock threshold, meaning genuine stock-out risk is rare even though reorder triggers are frequently breached — restocking cadence, not safety buffers, is the area to optimize.


🔗 Procurement & Supplier Quality


🕒 Average supplier lead time: 11.5 days, with an average incoming quality score of 96.6% across all purchase orders — a healthy, reliable inbound supply base.
⚖️ Procurement spend of $78.1M is remarkably well-distributed across all 7 suppliers (each between $10.3M–$11.5M), reducing single-source dependency risk.
🏆 Taiwan Semiconductor Mfg (TSMC) and BOE Technology are the top two suppliers by quality-adjusted spend, consistent with their role as critical processor and display-panel partners.



🧩 Data Model

The dataset is structured as a clean star / constellation schema — five dimension tables radiating into a shared fact layer — enabling fast, flexible slicing across every business process from one unified model.


</div>
Grain & relationships:

Fact TableGrainConnects Tofact_sales1 row per sales line itemdim_date, dim_product, dim_customerfact_procurement1 row per purchase order linedim_date (order & delivery), dim_product, dim_supplierfact_production1 row per production batchdim_date, dim_product, dim_facilityfact_shipment1 row per shipmentdim_date (ship & delivery), dim_product, dim_facility, dim_customerfact_inventory1 row per product/facility/date snapshotdim_date, dim_product, dim_facility

All relationships are single-direction, one-to-many, flowing from dimensions into facts — the standard, performance-optimized Power BI modeling pattern.


🗂 Dataset Description

FileTypeRowsDescriptiondim_date.csvDimension731Full calendar table (year, quarter, month, week, weekday flags)dim_product.csvDimension16SKU catalog — Galaxy S/Z phones, Tab tablets, Neo QLED/OLED TVs, appliances, wearablesdim_customer.csvDimension5Key B2B/retail accounts with channel type, size & annual volumedim_facility.csvDimension6Manufacturing plants and regional distribution centersdim_supplier.csvDimension7Component suppliers with tier and quality ratingfact_sales.csvFact8,500Order-line sales with revenue, cost, profit & marginfact_procurement.csvFact2,200Purchase orders with cost, lead time & quality scorefact_production.csvFact4,500Production batches with output volume & defect ratefact_shipment.csvFact7,500Shipments with carrier, status, cost & delay reasonfact_inventory.csvFact1,152Daily stock snapshots vs. safety stock & reorder point


📂 Dashboard Pages

The .pbit template ships with 6 fully interactive report pages:

#PageWhat it Shows1🏠 HomeLanding/navigation page with branded cover and page navigator2📈 OverviewExecutive KPI summary — revenue, profit, margin, units sold — with category & regional breakdowns3🤝 SupplierSupplier spend, lead time, quality score trends, and order quantity by partner4🏭 Inventory & ProductionStock levels vs. safety stock/reorder point, production volume & defect-rate trend5🚚 ShipmentDelivery performance, carrier comparison, delay-reason breakdown, shipping cost trend6👥 CustomerRevenue & channel mix by account, country distribution, customer-level profitability

Each page uses cards, clustered bar/column charts, line & combo charts, donut charts, slicers, and custom navigation buttons, all tied together with cross-page filtering and a consistent Samsung-inspired visual theme.


🧮 DAX Measures Library

A dedicated Measures_Table houses all core calculations so the model stays clean and reusable. Highlights include:

daxTotal_Revenue       = SUM(fact_sales[net_revenue])
Total_Profit        = SUM(fact_sales[profit])
Profit_Margin %     = DIVIDE([Total_Profit], [Total_Revenue])

Growth_Revenue =
VAR Curr_Rev = [Total_Revenue]
VAR Prev_Rev = CALCULATE([Total_Revenue], SAMEPERIODLASTYEAR(dim_date[date].[Date]))
RETURN DIVIDE(Curr_Rev, Prev_Rev)

Delivered %          = DIVIDE([Total_Delivered_Shipment], [Total_Shipment])
Total_Delay          = CALCULATE([Total_Shipment], fact_shipment[status] = "Delayed")

Perfect_Order % =
VAR perfectOrder = CALCULATE([Total_Shipment],
                              fact_shipment[status] = "Delivered",
                              fact_production[defect_rate_pct] < 1)
RETURN DIVIDE(perfectOrder, [Total_Shipment])

Avg_Lead_Time        = AVERAGE(fact_procurement[lead_time_days])
Inventory_Value      = SUM(fact_inventory[stock_level])
Reorder_Point        = SUM(fact_inventory[reorder_point])

Other supporting measures: Total_Sales_Qty, Total_Sales_Cost, Order_Qty, Total_Shipment_Qty, Total_Delivered_Qty, Total_Qty_Delay, Defect_Rate, Avg_Defective, Safety_Stock, Shipment_Cost.


🛠 How This Project Was Built

The project followed a standard end-to-end BI development lifecycle:

1. Requirement framing — Defined the business questions a supply-chain & commercial analytics stakeholder would need answered (revenue drivers, delivery performance, inventory risk, supplier reliability).

2. Data architecture & generation — Designed a realistic relational dataset modeled on Samsung's actual product lines, manufacturing geography, and retail partners; structured it into 5 dimension and 5 fact tables connected by surrogate keys.

3. Data modeling in Power BI — Imported all CSVs into Power BI Desktop, built the star/constellation schema, set correct cardinalities and cross-filter directions, and validated relationship integrity.

4. Data transformation (Power Query) — Cleaned data types, handled nulls (e.g., blank delay_reason for non-delayed shipments), and created a dedicated date table marked as the official Date Table for time-intelligence functions.

5. DAX measure development — Built a centralized Measures_Table containing all KPIs (revenue, profit, margin, defect rate, on-time delivery, lead time, YoY growth, etc.) so every visual references a single source of truth.

6. Report & UX design — Designed a 6-page navigation structure (Home → Overview → Supplier → Inventory → Shipment → Customer) with a consistent brand theme, custom buttons, bookmarks, and tooltips.

7. Visualization selection — Matched each KPI to the most appropriate chart type (cards for headline KPIs, line charts for trends, donut charts for composition, clustered bars for comparisons).

8. Interactivity layer — Added slicers, cross-highlighting, drillthrough-ready hierarchies, and action buttons for seamless page-to-page navigation.

9. Validation — Cross-checked every DAX measure and visual total against raw aggregations of the source CSVs to confirm calculation accuracy.

10. Packaging — Published the final file as a Power BI Template (.pbit) so it can be re-opened, re-parameterized, and refreshed against the source data by anyone who clones this repo.


⚙️ Tech Stack

LayerToolData Modeling & VisualizationPower BI DesktopTransformationPower Query (M)CalculationsDAXSource DataCSV (relational star schema)Version ControlGit & GitHub



Disclaimer: "Samsung" and associated product names (Galaxy, Neo QLED, etc.) are trademarks of Samsung Electronics Co., Ltd. This is an independent, non-commercial analytics portfolio project and is not affiliated with or endorsed by Samsung. All underlying data is synthetic and created for educational/demonstration purposes only.
