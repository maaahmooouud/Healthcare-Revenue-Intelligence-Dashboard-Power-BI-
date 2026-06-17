# Healthcare Revenue Intelligence Dashboard (Power BI)

## 📌 Project Overview
This project delivers a robust, end-to-end Business Intelligence solution tailored for healthcare financial operations. The objective is to transform raw transactional and appointment data into strategic insights—enabling executives to monitor financial leakage, track billing efficiency, and optimize collection rates across multiple facilities.

## 📊 Business Metrics & Real-time Results
Based on the synthesized healthcare dataset, the dashboard uncovers the following high-level financial indicators:
* **Total Gross Billed:** $2.13M (Total revenue generated)
* **Total Net Collected:** $1.99M (Actual revenue realized)
* **Total Financial Leakage:** $143.64K (Revenue lost due to claims/denials)
* **Collection Efficiency Rate:** 93.27% (Overall collection performance)

## 🏗️ Data Architecture & Modeling
The solution is built upon a optimized **Star Schema** to ensure fast query performance and clean data separation:
* **Fact Tables:** `Fact_Transactions`, `Fact_Appointments` (and their respective staging environments).
* **Dimension Tables:** `Dim_Doctor` (Specialties), `Dim_Facility` (Locations), `Dim_Payer` (Insurance entities), and a centralized `Dim_Date`.
* **Best Practices applied:** All business logic is isolated into a dedicated `_Measures` table using professional DAX calculations.

## 🧮 Key DAX Measures Implemented
* **Collection Rate:** ```dax
  Collection Rate = DIVIDE(SUM(STG_Fact_Transactions[Net_Collected_SAR]), SUM(STG_Fact_Transactions[Gross_Billed_SAR]), 0)
