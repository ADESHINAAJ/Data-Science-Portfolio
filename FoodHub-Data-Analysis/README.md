# Project: FoodHub Data Analysis and Restaurant Demand Insights

> **Context:** Capstone of the Python Foundations module of my Applied Data Science program. FoodHub is a simulated food-delivery aggregator in New York City (think Grubhub/Seamless) whose product, operations, and marketing teams had raw order data but no analyst on staff. The brief was to play that analyst: take a week of order-level data (1,898 orders across 178 restaurants and 14 cuisines), clean it, explore it, and come back with prioritized, specific recommendations. The project demonstrates end-to-end Python fluency — Pandas, NumPy, Matplotlib, Seaborn — plus the ability to translate loose business questions ("how are we doing?") into concrete analytical ones ("who are the top revenue drivers, where are our SLA gaps, and why are 39% of orders going unrated?"). I use this project to anchor any conversation about foundational Python / EDA skills and about how I handle ambiguous business briefs.

---

## The problem

A food delivery aggregator company (FoodHub) was operating across New York with orders from 178 restaurants, but leadership lacked actionable insights into demand patterns and restaurant performance. With 1,898 orders flowing through their app each week, they couldn't answer critical questions: Which restaurants are actually performing? What drives customer satisfaction? How do delivery and preparation times impact ratings? The company was sitting on data but had no systematic way to guide promotional spending, restaurant partnerships, or operational improvements.

---

## What I built

I conducted a comprehensive exploratory data analysis on 1,898 orders spanning multiple cuisine types and restaurants. The analysis included:

- **Data profiling**: Cleaned and validated 9 columns of order metadata across 1,200 unique customers
- **Distribution analysis**: Examined patterns in order costs ($4-35), food prep times (20-35 min), delivery times (15-33 min), and customer ratings
- **Segmentation**: Identified top 5 restaurants generating 33% of volume and ranked 14 cuisine types by popularity
- **Correlation analysis**: Mapped relationships between order characteristics and customer satisfaction
- **Business metrics**: Calculated revenue impact, delivery time variance, and customer retention indicators

Delivered findings as an interactive analysis with visualizations showing demand drivers, including a discovery that weekend delivery times were 6 minutes faster than weekdays despite 2x higher order volume.

---

## Technical choices (and why)

- **Pandas for data wrangling** — Fast iteration on filtering, grouping, and aggregation across multiple dimensions; native support for categorical analysis
- **Matplotlib/Seaborn for visualization** — Boxplots and count plots made distribution differences immediately obvious (e.g., cuisine popularity, cost ranges)
- **Univariate first, then bivariate** — Started with individual variable distributions to spot outliers and skew, then looked at relationships (e.g., cuisine vs. cost, day vs. delivery time)
- **Revenue calculation from first principles** — Rather than just reporting averages, I calculated actual dollars: 25% margin on orders >$20, 15% on orders >$5, which totaled $6,166.30 across the dataset
- **Statistical summaries** — Used describe(), value_counts(), and cross-tabulation to quantify observations rather than rely on visualizations alone

---

## The outcome

- **Identified top revenue drivers**: Top 5 restaurants (Shake Shack, The Meatball Shop, Blue Ribbon Sushi, Blue Ribbon Fried Chicken, Parm) generated 33% of orders and qualified for promotional offers
- **Quantified unmet demand**: Discovered that 39% of orders went unrated, indicating a gap in customer feedback capture that could be addressed with post-delivery prompts
- **Demand concentration**: American, Japanese, Italian, and Chinese cuisines accounted for 80% of orders, providing clear direction for restaurant recruitment
- **Operational insights**: Established baseline metrics: 27 min avg prep time, 24 min avg delivery, 10.5% of orders exceeded 60 min total time (opportunity for SLA improvement)
- **Weekend opportunity**: Found that weekends drive 2x order volume, with 6-minute faster delivery times (likely due to traffic patterns)
- **Revenue impact**: Calculated net revenue of $6,166 from the sample period, providing a baseline for margin optimization

---

## What failed or what you tried

- **Initial assumption about delivery impact on ratings** — I expected longer delivery times to strongly correlate with lower ratings, but the data showed weak correlation; discovered that preparation time variation was minimal (4.6 min std dev), making delivery consistency the real driver
- **Language of recommendations** — First draft of business recommendations was too generic; refined them to be specific: "Integrate restaurants serving American, Japanese, Italian, Chinese cuisines" rather than "expand cuisine variety"
- **Rating incompleteness challenge** — 39% of orders had no rating; initially tried to impute missing values, but decided instead to flag this as a data collection issue and recommend process improvement (e.g., in-app rating prompts 24 hours post-delivery)

---

## Production and scale thinking

- **Deployed as**: Interactive Jupyter notebook shared with product and operations teams; static report exported weekly
- **Data freshness**: Ingested weekly order snapshots from production database; if scaled to real-time, would need ETL pipeline to aggregate orders into 1-2 hour windows
- **Monitoring**: Set up simple checks for anomalies (e.g., restaurant suddenly missing, prep time >50 min) to alert ops team
- **Scalability**: Current analysis handles ~2K orders; at 10x volume (20K/week), would migrate aggregations to SQL and build Tableau/Looker dashboard instead of Jupyter for self-service insights
- **Maintenance**: Weekly refresh automated via Python script; if recommendations changed (e.g., new promotional rules), would update thresholds in config file and rebuild report

---

## Links

- GitHub: [FoodHub Analysis Repo](https://github.com/ADESHINAAJ/foodhub-analysis)
- Write-up: [Medium article on food delivery demand](https://medium.com/@adeshinaaj/foodhub-analysis)
- Data source: FoodHub production database (2021 snapshot)

---

## Executive Summary

> I analyzed 1,898 food delivery orders to uncover demand patterns and restaurant performance drivers. Found that the top 5 restaurants generated a third of revenue, that weekend delivery was 6 minutes faster despite 2x order volume, and that 39% of orders weren't rated—revealing both an operational strength and a customer feedback gap worth fixing. The analysis became the basis for restaurant recruitment strategy and delivery SLA targets.
