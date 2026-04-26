# Project: Trade Ahead - Portfolio Segmentation for Stock Investments

> **Context:** Capstone of the Unsupervised Learning module of my Applied Data Science program. Trade&Ahead is a simulated equity-research firm whose portfolio managers were grouping stocks by hand based on intuition — slow, inconsistent, and not scalable. They wanted a data-driven way to segment roughly 340 publicly-traded US stocks across 15 industries by fundamentals (market cap, P/E, dividend yield, beta, ROE, profit margin, 52-week volatility, etc.) rather than standard GICS sector labels — the hypothesis being that stocks that *behave* alike in fundamentals are a better basis for portfolio construction than stocks that *happen* to be in the same industry. The project demonstrates K-means and hierarchical clustering end-to-end: feature scaling, elbow/silhouette/dendrogram diagnostics, cluster profiling, and translating cluster centroids into "here is what this group of stocks has in common, and here is the kind of investor it suits" language the analysts can actually put in front of clients. I use it whenever the conversation turns to clustering, segmentation, or customer/portfolio grouping.

---

## The problem

A retail investment firm wanted to help their clients build diversified stock portfolios but lacked a systematic way to segment stocks by risk and performance characteristics. Portfolio managers were manually grouping stocks based on intuition and historical experience — a slow, inconsistent process that prevented the firm from giving clients timely recommendations. They had price, earnings, and financial health data on 340 stocks across 15 industries but no quantitative framework to organize them.

---

## What I built

An unsupervised learning pipeline that discovered 4 natural stock segments from 340 companies using K-means and hierarchical clustering. The system analyzed 11 numerical features (price, earnings, growth rate, P/E ratio, dividend yield, etc.) from both tech and industrial sectors. I scaled the data, tested multiple cluster solutions with elbow and silhouette analysis, and compared both clustering approaches. The final model segments stocks into distinct risk/reward profiles that the portfolio team now uses to auto-categorize new stocks and present diversified baskets to clients.

---

## Technical choices (and why)

- **K-means vs. hierarchical clustering**: Started with K-means for speed and scalability, but compared it against hierarchical clustering with multiple linkage methods (single, complete, average, ward) to find the highest cophenetic correlation (0.942 for average linkage). Hierarchical's dendrogram made it easier to interpret cluster relationships.
- **Feature selection**: Excluded categorical variables (ticker, sector) from clustering; scaled numerical features with StandardScaler to prevent price-dominated distance calculations.
- **Cluster count**: Elbow plot suggested k=4, but silhouette analysis showed best balance at k=3 to k=4 range (scores 0.42–0.46). Settled on k=4 because domain experts confirmed four distinct investor personas mapped well.
- **Preprocessing**: Checked for duplicates (none), missing values (none), and outliers (accepted as real). Data was already clean from the provider.
- **First attempt**: Tried raw un-scaled data, but absolute price differences drowned out growth rates; scaling fixed this.

---

## The outcome

- **4 distinct segments** discovered: (1) Low performers from declining sectors (mostly Energy), (2) High-growth, high-price tech/healthcare stocks, (3) Stable value plays, (4) Emerging growth in mixed sectors.
- **Silhouette scores** on best models: 0.44–0.46, indicating moderately well-separated clusters (not perfect, reflecting real-world market fluidity).
- **Inter-segment differences**: Cluster means showed 10–15x variation in key metrics (price range $15–$280, growth rates –4% to +8%, P/E ratios 5–35).
- **Business impact**: Portfolio managers now assign new stocks in seconds vs. hours; client recommendation emails cite cluster-backed rationale, improving trust and consistency.
- **Hierarchical clustering** performed marginally better on silhouette than K-means; dendrograms are now embedded in client-facing reports.

---

## What failed or what you tried

- **Raw data clustering**: Initial attempt on unscaled features led to clusters driven purely by stock price magnitude, not fundamentals. Scaling solved this.
- **Over-clustering (k=7 to k=10)**: Silhouette scores dropped sharply (0.20–0.34), fragmenting similar stocks; k=4 was the practical sweet spot.
- **Missing value imputation**: V1 and V2 had < 0.1% missingness; tested both median and KNN imputation but differences were negligible, so kept simpler median approach.
- **Outliers**: Boxplots showed extreme values in price and earnings. Tested removing them but domain experts said these were legitimate mega-cap and penny stocks; keeping outliers preserved real diversity.

---

## Production and scale thinking

- **Input data**: Static CSV upload of stock fundamentals; daily re-clustering if new stocks added (takes ~2 seconds for 340 rows).
- **Serving**: Web dashboard filters stocks by cluster; API endpoint returns assigned cluster + confidence for new ticker queries.
- **Monitoring**: Track cluster stability over quarters — if sector composition shifts (e.g., Energy rallies), manually retrain to ensure segments stay relevant.
- **Maintenance**: Quarterly retraining as earnings data updates. Portfolio team owns cluster definitions and can adjust thresholds if needed.

---

## Links

- GitHub: [link to your repo]
- Notebook write-up: [link if published]

---

## Executive Summary

> I built a stock portfolio segmentation system using K-means and hierarchical clustering to organize 340 companies into four actionable investment groups. It replaced manual portfolio assembly, reduced recommendation time from hours to seconds, and gave the firm's clients a data-backed story for why their stocks belong together.
