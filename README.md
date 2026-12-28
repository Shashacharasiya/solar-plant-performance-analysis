# Solar Plant Performance and Financial Analysis

## Project Overview

This project analyses the operational and financial performance of 12 solar mini-grid plants belonging to the fictional Dhoopkiran Mini-Grids network over a 120-day observation period between July and October 2026.

The objective is to identify underperforming solar plants, estimate energy shortfalls and diesel backup costs, and provide data-driven maintenance recommendations.

## Tools and Technologies

- Google Sheets
- Microsoft Excel file format
- GitHub
- Descriptive Statistics
- Data Visualization

## Project Objectives

- Clean and preprocess raw energy generation data.
- Integrate plant specifications, weather data and backup cost information.
- Calculate expected energy generation and Performance Index.
- Perform statistical anomaly detection for selected plants.
- Identify underperforming solar plants.
- Estimate financial losses associated with energy shortfalls through backup costs.
- Build an interactive spreadsheet-based analytical dashboard.
- Provide actionable maintenance recommendations.

## Dataset Description

| Dataset | Description |
|---|---|
| plant_daily_log.csv | Daily energy generation readings |
| plants.csv | Plant specifications and capacity |
| block_irradiance.csv | Solar irradiance data |
| backup_cost_card.csv | Diesel backup cost rates |
| field_notes.md | Operational and maintenance records |

## Data Analysis Methodology

### 1. Data Cleaning

- Duplicate removal
- Plant ID standardization
- Numerical data correction
- Missing value and negative reading checks
- Data completeness assessment

### 2. Statistical Analysis

- Mean calculation
- Standard deviation
- Three-sigma anomaly detection for selected plants
- Energy generation trend analysis

### 3. Data Integration

Used VLOOKUP and SUMIFS to combine daily energy generation records with plant specifications and solar irradiance data.

### 4. Performance Evaluation

Expected Energy = Solar Irradiance × Array Capacity × Design Performance Ratio

Performance Index = Actual Energy / Expected Energy

Energy Shortfall = MAX(0, Expected Energy − Actual Energy)

Estimated Backup Cost = Energy Shortfall × Applicable Backup Rate

Performance classification:

- Below Target: PI < 0.97
- Within Target: PI between 0.97 and 1.03
- Above Target: PI > 1.03

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Plants Analysed | 12 |
| Expected Plant-Day Records | 1,440 |
| Recorded Plant-Days | 1,424 |
| Missing Records | 16 |
| Data Completeness | 98.89% |
| Total Actual Energy | 426,834.70 kWh |
| Total Expected Energy | 432,327.98 kWh |
| Total Daily Energy Shortfall | 11,067.88 kWh |
| Total Estimated Backup Cost | ₹3,62,102.21 |
| Plants Below Target | 3 |
| Plants Within Target | 8 |
| Plants Above Target | 1 |

## Key Business Insights

- MG-06 recorded the lowest average Performance Index of approximately 0.941.
- MG-09 incurred the highest estimated backup cost of ₹95,436.08.
- MG-04, MG-06 and MG-09 were identified as high-priority plants for maintenance investigation.
- These three plants contributed ₹2,54,757.04, representing 70.36% of the total estimated backup cost.
- MG-11 recorded above-target performance, suggesting the need to verify meter accuracy and design specifications.

## Maintenance Recommendations

| Plant | Recommended Action | Priority |
|---|---|---|
| MG-09 | Inspect solar panels and inverter | High |
| MG-06 | Investigate energy losses | High |
| MG-04 | Check shading and panel cleanliness | High |
| MG-11 | Verify meter accuracy and design specifications | Medium |
| MG-07 | Monitor performance after inverter replacement | Medium |
| MG-12 | Monitor performance after cooling fan repair | Medium |

## Dashboard and Visualizations

The project includes:

- Plant-wise Performance Index chart
- Estimated backup cost comparison
- Plant performance distribution chart
- Daily energy generation trend charts
- Key performance indicators
- Plant-wise summary
- Business insights and maintenance recommendations
### Performance Dashboard

![Dashboard](dashboard.png)

### Plant-wise Performance Summary

![Plant Summary](plant_summary.png)

### Business Insights

![Business Insights](business_insights.png)

### Project Conclusion

![Project Conclusion](project_conclusion.png)


Dashboard screenshots and the completed analysis spreadsheet are available in this repository.

## Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Data Integration
- Spreadsheet Formulas
- KPI Development
- Dashboard Creation
- Financial Analysis
- Business Problem Solving
- Data Storytelling

## Limitations

- Backup costs are estimates rather than verified actual expenditure.
- Missing plant-day records may affect the overall performance assessment.
- Maintenance recommendations require technical inspection before confirming the underlying causes.
- Statistical anomaly detection was performed on selected plants rather than all 12 plants.

## Conclusion

This project demonstrates how data analytics can support operational and financial decision-making in the renewable energy sector.

By identifying underperforming plants and analysing estimated backup costs, the project provides a data-driven approach to prioritizing maintenance, improving energy generation and potentially reducing operational expenses.

## Author

**Shashank Kumar**

BCA Data Science Student

Aspiring Data Scientist | Data Analytics Enthusiast

This project was completed as an independent learning and portfolio project.
