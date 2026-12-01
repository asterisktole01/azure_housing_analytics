# Philippine Foreclosure Affordability Analysis — Azure ETL Pipeline

## Overview

An end-to-end Azure data engineering project analyzing which income brackets in the Philippines can afford to own a home, using foreclosed property listings scraped from major Philippine banks. The project follows a medallion architecture (Bronze → Silver → Gold) and delivers insights through an interactive Power BI dashboard.

## Business Impact & Key Findings

* **Identified High-Growth Corridors:** Discovered that while Metro Manila dominates volume (4.1M families), adjacent provinces like Cavite and Rizal present the highest practical homeownership opportunity, driven by strong income surpluses under Pag-IBIG guidelines.
* **Affordability Gap Analysis:** Modeled a standard 35% Debt-to-Income (DTI) cap to reveal that Metro Manila properties leave families with a monthly income deficit, whereas provinces like Cavite offer average surpluses of ₱7,115 for House & Lots.
* **Inventory Strategy:** Highlighted a market drop-off in supply for Duplex and Lot-with-Improvement properties (<320 units), allowing real estate stakeholders to identify underserved property segments.

## Architecture

* **Ingestion:** Azure Data Factory (ADF) for orchestration
* **Storage:** Azure Data Lake Storage Gen2 (ADLS Gen2), organized in a medallion layout
* **Transformation:** Databricks (PySpark) for cleaning, standardization, and modeling
* **Presentation:** Power BI dashboard for interactive analysis

## Data

* ~30,000 foreclosed property listings scraped from 13 Philippine banks
* Custom Python scraper (Jupyter-based) with checkpoint/resume logic and browser-mimicking headers to handle large-scale, resilient scraping
* Supplementary data: Philippine Standard Geographic Code (PSGC) for geography, and family income data by region

## Medallion Layers

### Bronze

* Raw scraped listings loaded via SQL Server, with data quality issues resolved (embedded newlines, UTF-8 currency symbol encoding, bulk insert failures)

### Silver

* Cleaned and standardized listings
* Data quality issues addressed: duplicate source columns, null price-per-sqm values, inconsistent floor/lot area fields, uniform low-cardinality fields dropped from modeling

### Gold (Star Schema)

* `dim_geography` — conformed geography dimension from PSGC
* `housing_fact` — listing-grain fact table (includes days-listed, first-seen date)
* `fact_household` — geography-grain family income data
* `fact_affordability` — geography-grain, comparing Pag-IBIG vs. bank loan affordability side-by-side

## Output: Interactive Power BI Dashboard

The Gold layer feeds into a Power BI dashboard that translates complex data into actionable insights for homebuyers and real estate analysts:

* **Macro Market Overview:** Visualizing national income vs. expense, and highlighting the top 10 highest-income provinces alongside family population density.
* **Foreclosure Market Supply:** Breaking down inventory by property type, revealing that Townhouses and House & Lots dominate supply, while highlighting the highest/lowest median price points geographically.
* **Affordability & Income Gap Analysis:** Comparing median property prices against local family incomes using Pag-IBIG (35% DTI) and standard bank financing rules to calculate exact monthly income surpluses or deficits.

![Slide 1: Affordability analysis and income gaps by province](visual/slide_1.png)

*Slide 1: Affordability analysis and income gaps by province.*

![Slide 2: National income averages, family population density, and top-earning provinces](visual/slide_2.png)

*Slide 2: National income averages, family population density, and top-earning provinces.*

![Slide 3: Foreclosure property supply and median price breakdown by region and property type](visual/slide_3.png)

*Slide 3: Foreclosure property supply and median price breakdown by region and property type.*

## Skills Demonstrated

Azure Data Factory, ADLS Gen2, Databricks (PySpark), medallion architecture, dimensional/star schema design, data quality troubleshooting, web scraping, Power BI
