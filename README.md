# Data Science Portfolio — Foundations

A collection of six foundational data science projects spanning Python EDA, statistical hypothesis testing, regression, classification, clustering, and gradient-boosted ensembles. Each subfolder is a standalone, reproducible project with its own README, notebook, and requirements.

> **Looking for the more advanced projects?** Deep learning, computer vision, MLOps, and Generative AI / RAG live in their own dedicated repos — see [my profile](https://github.com/ADESHINAAJ).

## 📁 Projects in this repo

| # | Project | Domain | Techniques |
|---|---|---|---|
| 1 | [FoodHub Data Analysis](./01-foodhub-data-analysis) | Food delivery | Python, EDA, business insights |
| 2 | [E-News Express A/B Testing](./02-enews-express-ab-testing) | News portal / marketing | t-test, z-test, chi-square, ANOVA |
| 3 | [ReCell Used-Device Pricing](./03-recell-price-prediction) | Refurbished electronics | Linear regression, VIF, OLS diagnostics |
| 4 | [ReneWind Imbalanced Classification](./06-renewind-imbalanced-classification) | Wind energy / predictive maintenance | SMOTE, sklearn Pipelines, model tuning |
| 5 | [Trade Ahead Stock Clustering](./07-trade-ahead-stock-clustering) | Equity research | K-means, hierarchical clustering |
| 6 | [Online Purchase Prediction](./08-online-purchase-prediction) | E-commerce | Logistic Regression, Random Forest, XGBoost |

## 🚀 Getting started

```bash
# Clone the repo
git clone https://github.com/ADESHINAAJ/data-science-portfolio.git
cd data-science-portfolio

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate          # macOS/Linux
venv\Scripts\activate            # Windows

# Install dependencies (covers all sub-projects)
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook
```

Each project subfolder also has its own `requirements.txt` if you want to install only what a single project needs.

## 📂 Folder convention

Every project folder follows the same shape:

```
NN-project-name/
├── README.md             # The project write-up (problem, approach, outcome, links)
├── *.ipynb               # The full notebook
├── requirements.txt      # Project-specific dependencies
└── data/
    └── README.md         # Where to find the dataset
```

## 📫 Author

**Adeyemi** — [github.com/ADESHINAAJ](https://github.com/ADESHINAAJ) · [Jamex2007@gmail.com](mailto:Jamex2007@gmail.com)
