# European Fuel Analysis Dashboard

[![Live Demo](https://img.shields.io/badge/Demo-Live-brightgreen.svg)](https://adbcoding.pythonanywhere.com/)
[![Plotly](https://img.shields.io/badge/Plotly-%233F4F75.svg?style=for-the-badge&logo=plotly&logoColor=white)](https://plotly.com/)
[![Pandas](https://img.shields.io/badge/Pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Python](https://img.shields.io/badge/python-%233670A0.svg?style=for-the-badge&logo=python&logoColor=ffdd54)](https://www.python.org/)


Have you ever wondered how the gasoline and diesel prices differ in countries inside the European Union, and how they are correlated with the oil's price? This project tries to answer this question giving a simple dashboard to track the relationship between crude oil, taxation policies, and retail fuel prices in the EU.

## 📊 Dashboard Structure

An interactive live version is consultable at this [link](https://adbcoding.pythonanywhere.com/). The dataset is updated each Thursday at 10:30 UTC +1, through automated GitHub actions. 

![Dashboard Preview](assets/dashboard.gif)

The dashboard is structured in three dedicated analytical pages, managed via Dash Pages (`pages/`) and styled with `dash-bootstrap-component` and custom CSS.

### 1. 🔍 Overview 

The front page provides high-level situational awareness for any selected country and fuel type:
* **Metric KPI Cards:** Immediate readout of the latest retail fuel price (€/L), tax component (€/L), estimated cost for a 50-litre fill-up (€), and price divergence against the EU benchmark average.
* **Geopolitical Event Trajectory:** Contextual line chart tracking national fuel price movement against the EU average before and after significant geopolitical markers (e.g., the 2026 USA-Iran conflict), reporting the exact % price shift over the period.
* **Pump Price Decomposition:** Horizontal stacked bar chart separating the net fuel cost (pre-tax) from duties and VAT, accompanied by an automated rank statement indicating where the country stands among all EU Member States.
* **50-Litre Tank Impact:** Visual comparison between the current cost of a full tank and its pre-crisis average.
* **EU Comparative Benchmarking:** Grouped bar chart comparing pump prices, pre-tax values, and tax components against EU-wide averages.

### 2. 🗺️ Map

An interactive spatial exploration module allowing cross-sectional comparisons across Europe:
* **EU High-Level Indicators:** Cards displaying the current EU-wide average prices and percentage increases against 10-week moving averages for both Gasoline and Diesel.
* **Historical Timeline Slider:** Interactive scrubber covering historical weekly records from 2005 to the present, enabling instantaneous historical replay.
* **8 Analytical Metric Layers:**
  - Retail Prices: *Gasoline*, *Diesel*
  - Pre-Tax Prices: *Gasoline Pre-tax*, *Diesel Pre-tax*
  - Taxation Burdens: *Gasoline Tax Component*, *Diesel Tax Component*
  - Weekly Variation: *Gasoline % Change*, *Diesel % Change*
* **Choropleth Map:** Color-coded thematic map of Europe (ISO-3 based) with custom scales for Gasoline (greens) and Diesel (oranges).
* **Ranked Member State Bar Chart:** Horizontal bar chart ranking countries for the selected week. Includes a **Decompose Price Components** toggle to inspect pre-tax versus tax distributions, with sorting by either component.

### 3. 📈 Charts

The advanced analytical laboratory of the platform:
* **Historical Price Explorer:**
  - Multi-country and multi-fuel simultaneous comparisons.
  - Granular price type filtering: *Full Retail Price*, *Pre-Tax Price*, or *Tax Component*.
  - Custom date range picker for targeted epoch investigations.
  - Optional overlays: **Brent Crude Oil** in €/L (secondary Y-axis), **EU Benchmark Average**, and **Event Markers** with rich hover details.
* **Secondary Market Dynamics:**
  - **Weekly Price Change (%):** Relative price velocity compared with Brent crude percentage variations and a zero reference line.
  - **Difference to EU Average:** Direct monetary premium or discount relative to the European average (€/L).
  - **Rolling Volatility:** 4-week rolling standard deviation tracking market instability across countries.
  - **Methodology Accordion:** In-app explanations of mathematical and statistical formulations.
* **Correlation Analysis:**
  - Scatter plot with Ordinary Least Squares (**OLS**) linear regression trendline for customizable X and Y series.
  - Full **Pearson Correlation Heatmap Matrix** displaying pairwise correlation coefficients across all selected fuel types, countries, and crude oil.
* **Geopolitical & Fiscal Events Impact:**
  - Evaluates short-term price variations following major historical shocks (OPEC decisions, Middle East tensions, national excise tax cuts).
  - Filterable by event category, top N impacts (5, 10, 15), and fuel type.
  - Interactive, paginated **Data Table** cataloging all recorded historical events.
* **Euro Area Inflation Overlay (ECB HICP):**
  - Incorporates the European Central Bank Harmonised Index of Consumer Prices.
  - Dual-axis time-series visualization comparing Eurozone annual inflation rates against national retail fuel trajectories.


## 🛠️ Data Sources & Pipeline
 
*  **Gasoline and diesel** data  from the [Weekly Oil bulletin](https://energy.ec.europa.eu/data-and-analysis/weekly-oil-bulletin_en) published by the European Commission.
*  **Brent** price and **EUR/USD** change are extracted from Yahoo Finance and used to express crude oil prices in euros and investigate their relationship with retail fuel prices.
*  **Inflation benchmark** data from the HICP annual inflation rate in the Euro Area, published by the [European Central Bank](https://data.ecb.europa.eu/data/datasets/HICP/HICP.M.U2.N.000000.4D0.ANR).
*  **Events** data, used for comparison and impact of real world events, with event description and categorization assisted by ChatGPT. More focus was put on the recent USA-Iran conflict and on the Italian economic policies regarding fuel taxes.

## 💻 Tech Stack 

The dashboard and the analysis are all conducted using Python and its libraries. 
* **yfinance** was used to retrieve the historical price of Brent oil and the exchange rate for the conversion in Euros.
*  **pandas** was used for the data processing stage.
*  **plotly dash** was used to construct the dashboard and deploy it on cloud.


## 🚀 Reproduction

Follow these steps to run the dashboard locally. The creation of a python virtual environment is highly recommended. \
(*Python 3.x version is required*)

1. Copy the repository on your device
    
    ```
    git clone https://github.com/adb-coding/fuel-analysis.git
    cd fuel-analysis
    ```
2. Install the required libraries 
    
    ```
    pip install -r requirements.txt
    ```

3. Run the script

    ```
    python app.py
    ```
    and access the dashboard at the link showed in the terminal window.

  
## 📝 Scope & Limitations

The data was extracted from the European Commission site, to later proceed with data cleaning and tidying. Some inconsistencies across data registration might come directly from the methodology used by each Member State in measuring their domestic market and in their reporting to the European Commission.

In the analysis, only the Euro95 and Diesel fuels are considered, while the Liquid Gas prices were not accounted, due to the lack and inconsistent data across Countries.

The scope of this project is therefore to have a simple but effective dashboard to compare the evolution and the statistical relationship between crude oil and its derived fuel products, and analyze the taxation policies applied by Eurpean Union members.

The goal was also to increase the awareness of the general European situation, to understand the effect of such price increases on all Member States.

The focus on fiscal and taxation policies was entirely on the Italian domestic market taken to reduce or limit uncontrolled price increases, assessing the effective result of such tax cuts.

Some features, like better event analysis, comprehensive of also other Countries' domestic markets, have yet to be implemented, leaving room for substantial improvements.
