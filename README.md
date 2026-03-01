# Facebook Ads Performance Analysis

This project focuses on analyzing marketing data from Facebook advertising campaigns. The primary objective was to investigate spending patterns, Return on Marketing Investment (ROMI), and identify correlations between key performance indicators (KPIs).

## 📊 Project Workflow:
1. **2021 Time-Series Analysis:** Visualized daily spend and ROMI using a **rolling mean** (7-day window) to smooth out daily fluctuations and identify underlying trends.
2. **Campaign Benchmarking:** Grouped and visualized total costs and average ROMI for each campaign, sorted from highest to lowest performance.
3. **Distribution Analysis:** Employed **box plots** and histograms to analyze the variance in daily ROMI and identify statistical outliers.
4. **Correlation Study:** Created a **heatmap** to determine the relationships between numerical metrics such as clicks, impressions, costs, and conversion value.
5. **Regression Modeling:** Visualized the relationship between `total_spend` and `total_value` using Seaborn’s **lmplot** to assess budget efficiency.

## 🛠 Tech Stack:
* **Python** (Pandas) — Data manipulation and cleaning.
* **Matplotlib** & **Seaborn** — Data visualization.
* **Jupyter Notebook** — Development environment.

## 📈 Key Insights:
* A strong positive correlation ($0.98$) was found between advertising spend and total conversion value.
* Campaigns were ranked by efficiency, identifying which ones are the best candidates for budget scaling.
* Through the analysis of various indicators, the relationship between advertising costs and the final result was clearly established and visualized.
* ROMI distribution analysis via box plots identified campaigns with stable performance versus those with high variability in results.
* By comparing CPC and CPM metrics, the most cost-effective traffic acquisition channels were identified.
* Through the analysis of various indicators, the relationship between advertising costs and the final result was clearly established and visualized.