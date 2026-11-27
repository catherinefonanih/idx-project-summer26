# IDX Exchange — Data Analyst Internship (Summer 2026)

## Overview
During my Summer 2026 Data Analyst internship at **IDX Exchange**, I worked with residential Multiple Listing Service (MLS) datasets (`CRMLSListing` and `CRMLSSold`) to clean, engineer, and visualize real estate market data. Using Python, SQL, and Tableau, I built an end-to-end data pipeline—from raw data ingestion and outlier filtering to interactive public dashboards focused on market trends and competitive analysis.

---

## Data Privacy & Repository Notes
> **Confidentiality Notice:** Because the underlying CRMLS datasets contain proprietary and confidential real estate listing information, **no raw or processed data files are included in this repository**. All data folders were explicitly excluded via `.gitignore` to maintain strict data security and compliance, leaving only the preprocessing scripts, SQL queries, and dashboard deliverables tracked in version control.

---

## Tech Stack & Tools
* **Languages:** Python (Pandas, NumPy), SQL
* **Visualization:** Tableau Public
* **Collaboration & Version Control:** Git, GitHub, Slack

---

## Week-by-Week Breakdown

### **Week 1: Monthly Dataset Aggregation**
* Configured local development environments, GitHub repositories (with `.gitignore` rules for confidential data directories), and team workflows via Slack.
* Concatenated all datasets by month (`CRMLSListing` and `CRMLSSold`) using SQL, and filtered all property types to residential properties. For the rest of the project, the dataset only contained this property type, but by the end, for the final tableau workbooks, they were filtered down even more to a specific subtype.

### **Weeks 2–3: Exploratory Data Analysis & Macroeconomic Enrichment**
* Conducted initial exploratory data analysis (EDA) in Python to identify missing values, formatting inconsistencies, and potential data quality bottlenecks.
* Built a Python EDA script to inspect unique property types, apply initial filtering logic, generate null-count summary tables, and flag columns with >90% missing values.
* Produced numeric distribution summaries (min, max, mean, median, and percentiles) across key metrics (`ClosePrice`, `LivingArea`, and `DaysOnMarket`) and exported the filtered intermediate datasets locally.
* Fetched live national 30-year fixed mortgage rate data (`MORTGAGE30US`) from the St. Louis Federal Reserve (FRED), resampled the weekly series to monthly averages, and merged it onto both the sold and active listing datasets via a year-month transaction key[cite: 2].

### **Weeks 4–5: Data Cleaning and Preparation**
* Standardized date formats, resolved inconsistent string entries, and handled null/missing values across listing and sold records.
* Performed geospatial school district mapping to enrich property records with location-based educational metadata.
* Validated cleaned subsets to ensure alignment between active listings and historical sold data.

### **Week 6: Feature Engineering**
* Created key real estate market indicators and time-series variables to measure listing performance and pricing dynamics.
* Engineered core metrics including list-to-sale price ratios, days-on-market (DOM) intervals, and temporal aggregations (monthly/quarterly trends) for downstream modeling and visualization.

### **Week 7: Outlier Detection and Data Quality**
* Implemented Interquartile Range (IQR) filtering methods in Python to systematically detect and flag extreme price and property anomalies.
* Generated finalized, analysis-ready local datasets (`w7_listings_filtered.csv` and `w7_sold_filtered.csv`) to ensure statistical reliability and prevent skew in visual reporting.

### **Weeks 8–10: Tableau Dashboard Development**
* Designed, built, and published two interactive Tableau Public workbooks:
  * **`market_analysis.twbx`:** Explores broader regional housing trends, pricing shifts, inventory levels, and seasonal dynamics.
  * **`competitive_analysis.twbx`:** Compares property segments, school district performance, and key pricing ratios to surface actionable market insights.
* Refined visual hierarchy, filtering controls, and tooltips for stakeholder usability and final presentation.

### **Weeks 11–12: Dashboard Publishing & Final Presentation**
* Finalized and published both interactive workbooks (`market_analysis.twbx` and `competitive_analysis.twbx`) to **Tableau Public**[cite: 1].
* Delivered a **5-minute live presentation** walking through the dashboards, methodology, and key real estate insights in specific cities
* Organized and documented final scripts and deliverables in GitHub for wrap-up and portfolio reference.
---

## Key Deliverables
* **Preprocessing & Analysis Pipeline:** Python scripts and SQL queries for data cleaning, geospatial mapping, feature engineering, and IQR outlier filtering *(processed local outputs `w7_listings_filtered.csv` and `w7_sold_filtered.csv` excluded from repo for confidentiality)*.
* **`market_analysis.twbx`:** Interactive Tableau workbook tracking macro real estate market trends. (For the purpose of this project, it was filtered by property subtype and city during the presentation)
* **`competitive_analysis.twbx`:** Interactive Tableau workbook benchmarking property segments, companies, individuals, and pricing metrics.
* **5-Minute Live Presentation:** End-of-internship walkthrough of the interactive dashboards and key findings. (For the purpose of this project, it was filtered by property subtype and city during the presentation)
---

## Conclusion & Key Takeaways
Working with real-world MLS data this summer taught me how much thoughtful prep work happens before a single chart ever gets made. Raw real estate data comes messy. Because of the missing fields, inconsistent formatting, and extreme price outliers, I learned firsthand why strong SQL querying, careful data cleaning, and statistical filtering (like IQR) are very essential before jumping into visualization.
I also loved seeing the analytical and creative sides of data come together. Building the Tableau dashboards pushed me to think not just about whether the numbers were accurate, but how to design visuals that actually tell a clear, intuitive story for someone exploring the market. Overall, this internship gave me real confidence in dealing with a messy dataset from start to finish.
