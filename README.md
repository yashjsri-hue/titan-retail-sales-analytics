# TITAN – Retail Sales Analytics

## Project Overview

TITAN – Retail Sales Analytics is a practical retail data analytics project focused on analyzing sales performance, customer purchasing behavior, product category performance, and revenue distribution across sales channels and locations.

The project follows an end-to-end analytics workflow, including data cleaning, validation, KPI calculations, exploratory analysis, Power BI dashboard development, and business recommendations.

## Project Objectives

- Clean and validate retail sales data.
- Identify missing, duplicate, and invalid records.
- Calculate important retail business KPIs.
- Analyze revenue, sales channels, product categories, cities, and customer types.
- Develop an interactive Executive Performance Dashboard using Power BI.
- Translate analytical findings into actionable business recommendations.

## Tools & Technologies

- **MySQL:** Data storage and database management.
- **SQL:** Data validation and business analysis.
- **phpMyAdmin:** Database administration.
- **Power BI:** Interactive dashboard development.
- **DAX:** KPI calculations.
- **Microsoft Word:** KPI documentation and recommendation justification.
- **OBS Studio:** Presentation recording.
- **HandBrake:** Video compression.

## Dataset Overview

| Description | Value |
|---|---:|
| Total Records | 100 |
| Valid Revenue Records | 98 |
| Invalid Records Retained for Validation | 2 |
| Total Quantity Sold | 164 |
| Net Revenue | ₹11,88,195 |

**Revenue Calculation:**

`Net Revenue = Unit Price × Quantity × (1 − Discount Percentage / 100)`

The analysis uses valid records with positive unit prices and quantities for revenue-related calculations.

## Data Cleaning & Validation

The dataset was examined to identify data quality issues and ensure reliable analysis.

Key activities included:

- Identifying missing values.
- Checking duplicate records.
- Validating unit prices and quantities.
- Checking discount percentages.
- Retaining invalid records for transparent validation.
- Separating valid records for revenue calculations.
- Preparing the cleaned dataset for Power BI analysis.

## Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| Total Revenue | ₹1.19M |
| Valid Records | 98 |
| Total Quantity | 164 |
| Average Discount | 6.43% |
| Average Order Value | ₹12.12K |

The KPIs provide an executive-level overview of retail sales performance.

## Executive Performance Dashboard

![TITAN Executive Performance Dashboard](Executive_Performance_Dashboard.png)

The Power BI dashboard presents five key performance indicators and four supporting visualizations to communicate the most important business findings.

## Business Analysis & Insights

### 1. Revenue by Sales Channel

**Observation:**
- Store Revenue: ₹649,000 across 48 records.
- Online Revenue: ₹539,195 across 50 records.

**Insight:** Store sales generated higher revenue despite having fewer records than online sales.

**Recommendation:** Maintain strong store performance while exploring opportunities to improve online average order value and customer conversion.

### 2. Revenue by Product Category

**Observation:**
- Jewellery: ₹540,775
- Watches: ₹464,620
- Eyewear: ₹153,255
- Accessories: ₹29,545

**Insight:** Jewellery and Watches are the strongest revenue-generating categories.

**Recommendation:** Prioritize inventory planning and marketing for high-performing categories while reviewing the performance of Accessories.

### 3. Revenue by City

**Observation:** Bengaluru recorded the highest revenue at ₹346,040.

**Insight:** Bengaluru represents a strong regional sales market in the analyzed dataset.

**Recommendation:** Study customer preferences in Bengaluru and evaluate targeted regional marketing opportunities.

### 4. Revenue by Customer Type

**Observation:** Returning customers contributed ₹599,720 across 55 records.

**Insight:** Returning customers represent an important source of revenue.

**Recommendation:** Strengthen customer retention through loyalty initiatives, personalized offers, and repeat-purchase campaigns.

## Business Recommendations

1. Maintain the strong performance of physical stores while improving online sales effectiveness.
2. Focus inventory and marketing efforts on Jewellery and Watches.
3. Explore targeted marketing opportunities in Bengaluru.
4. Encourage repeat purchases through customer retention and loyalty strategies.

These recommendations are based on the observed results and represent proposed business actions.

## Repository Structure

| File | Description |
|---|---|
| `.gitignore` | Excludes unnecessary files from version control |
| `Executive_Performance_Dashboard.png` | Power BI dashboard screenshot |
| `KPI_Calculations.docx` | Calculations and explanations for each KPI |
| `Recommendations_Justification.docx` | Business recommendation justifications |
| `TITAN_Retail_Sales_Cleaned.csv` | Cleaned retail sales dataset |
| `TITAN_Retail_Sales_Hackathon.pbix` | Power BI dashboard file |
| `Titan Rec1 10Th Dec 2026.mp4` | Presentation recording |

## Key Learnings

- Data cleaning and validation.
- SQL-based retail business analysis.
- KPI development and DAX calculations.
- Power BI dashboard development.
- Sales performance and customer behavior analysis.
- Business observations, insights, and recommendations.
- Communicating analytical findings through a presentation.

## Project Outcome

Successfully analyzed a 100-record retail sales dataset, identified 98 valid revenue records, calculated key business KPIs, developed an interactive Power BI dashboard, and presented actionable business recommendations.

## Author

**MCA Data Science Graduate**

Skills: Python | SQL | MySQL | Power BI | Tableau | Excel | Data Analytics

---

*This project demonstrates practical data analytics skills through a complete retail sales analysis workflow, from data validation to business decision support.*