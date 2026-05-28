[README.md](https://github.com/user-attachments/files/28362827/README.md)
# 💰 Paid Media Budget Optimizer
### Google Ads & Facebook Ads — Media Mix Modeling + Budget Allocation

[![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)](https://python.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.4-orange?logo=scikit-learn)](https://scikit-learn.org)
[![scipy](https://img.shields.io/badge/scipy-optimize-green)](https://scipy.org)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com)

---

## 🎯 Business Problem

Digital marketing teams managing multi-platform paid media budgets face a recurring question:

> *"If I have $X to spend today across Google Ads and Facebook Ads — what is the optimal split to maximize revenue?"*

Most teams answer this with gut feeling or last month's report. This project answers it with a **Media Mix Model (MMM)** and a **mathematical budget optimizer** — the same methodology used by growth teams at large-scale advertisers.

---

## 🗂️ Project Structure

```
paid-media-budget-optimizer/
│
├── data/
│   ├── generate_data.py          # Synthetic campaign data generator
│   └── campaigns_data.csv        # 3,648 rows of realistic daily data
│
├── notebooks/
│   ├── 01_EDA.ipynb              # Exploratory Data Analysis
│   ├── 02_Model.ipynb            # Media Mix Model + Optimization
│   └── 03_Simulator.ipynb        # Interactive Budget Scenario Simulator
│
├── outputs/                      # Charts exported from notebooks
│
├── requirements.txt
└── README.md
```

---

## 📓 Notebooks Overview

| # | Notebook | What it does | Key output |
|---|---|---|---|
| 1 | `01_EDA.ipynb` | ROAS, CPA, CTR analysis by platform & campaign. Seasonality patterns, weekly curves, correlation matrix. | Platform benchmarks, peak periods identified |
| 2 | `02_Model.ipynb` | Log-log Ridge Regression MMM with time-series CV. scipy SLSQP constrained optimization. Efficient frontier curve. | Optimal budget split, revenue lift quantified |
| 3 | `03_Simulator.ipynb` | Change one variable (`GOOGLE_PCT`), run the cell, get a full dashboard with predicted ROAS, CPA and revenue delta instantly. | Scenario comparison dashboard |

---

## 📊 Dataset

Synthetic daily campaign data covering **15 months** (Jan 2023 → Mar 2024), generated with realistic industry patterns:

| Attribute | Detail |
|---|---|
| Platforms | Google Ads, Facebook Ads |
| Campaigns | 8 total — Brand Search, Non-Brand Search, Display Remarketing, YouTube, Prospecting LAL, Retargeting, Lead Gen, Catalog Sales |
| Volume | 3,648 daily campaign-level records |
| Seasonality | Q4 peak, Black Friday spike (+45%), January slump, day-of-week curves |
| Metrics | Spend, Impressions, Clicks, CTR, CPC, Conversions, CVR, Revenue, ROAS, CPA |

> Data is synthetic and generated for portfolio purposes. All distributions are calibrated to realistic performance marketing benchmarks.

---

## 🤖 Methodology

### 1. Exploratory Data Analysis
Before modeling, the EDA notebook benchmarks each platform and campaign across all key performance indicators. It identifies which campaigns drive the highest ROAS, when seasonality peaks occur, and which metrics are most correlated with revenue — laying the analytical foundation for the model.

### 2. Media Mix Modeling (MMM)
The core model uses a **log-log transformation** on spend variables before fitting a Ridge Regression. This is the standard approach in MMM because:
- The log of spend captures **diminishing marginal returns** — doubling spend rarely doubles revenue
- Ridge regularization prevents overfitting on highly correlated media channels
- The coefficient on each log-spend variable is directly interpretable as the **spend elasticity** of that channel

**Validation:** 5-fold time-series cross-validation (TimeSeriesSplit) ensures no data leakage — future data never influences past predictions.

### 3. Budget Optimization
With the MMM trained, budget allocation becomes a **constrained optimization problem**:

```
Maximize:   predicted_revenue(google_spend, fb_spend)
Subject to: google_spend + fb_spend = total_budget
            google_spend >= 50
            fb_spend     >= 50
```

Solved with `scipy.optimize.minimize` using the **SLSQP** (Sequential Least Squares Programming) method — the right tool for smooth, constrained nonlinear optimization.

### 4. Efficient Frontier
The optimizer sweeps every possible split (5% → 95% Google) and plots the **revenue efficient frontier** — showing exactly where the revenue curve peaks and how sensitive results are to small budget shifts.

### 5. Scenario Simulator
A no-code interface built on top of the model: change `GOOGLE_PCT`, run the cell, and instantly see a three-panel dashboard with budget allocation pie, revenue comparison bar, and ROAS delta.

---

## 📈 Key Results

```
Current allocation  →  ~57% Google Ads  |  ~43% Facebook Ads
Optimal allocation  →  ~68% Google Ads  |  ~32% Facebook Ads

Predicted revenue lift : +8.3%
Budget shift required  : ~$500/day moved from Facebook → Google
Blended ROAS change    : 2.14x → 2.32x
```

The model finds that Google Ads has a higher spend elasticity in this dataset — meaning each incremental dollar reallocated to Google generates more revenue than leaving it on Facebook. The efficient frontier confirms a clear peak and shows the curve is relatively flat ±5% around the optimum, giving budget managers a safe operating range.

---

## 🔮 Planned Improvements

This is a living project. Upcoming iterations will include:

### Short Term
- **Adstock / Carryover effects** — model the lagged impact of past spend (impressions today affect conversions next week). Currently the model treats each day as independent.
- **Saturation curves (Hill function)** — replace the log transform with a proper S-curve saturation model per channel, which is more accurate at high spend levels.
- **More channels** — add TikTok Ads, LinkedIn Ads, and Programmatic as separate input variables.

### Medium Term
- **Bayesian MMM (PyMC)** — replace Ridge Regression with a full Bayesian model to get credible intervals around predictions, not just point estimates. Uncertainty quantification matters for budget decisions.
- **Attribution comparison** — run last-click, linear, and data-driven attribution side by side against the MMM output to show how attribution model choice changes the recommended split.
- **Real API data** — connect Google Ads API and Meta Marketing API to pull live campaign data, making the optimizer operational rather than illustrative.

### Long Term
- **Multi-touch attribution model** — build a Shapley-value based attribution model on impression-level data.
- **Automated budget pacing** — integrate with ad platform APIs to push the optimal daily budget split automatically.
- **Streamlit dashboard** — wrap the simulator in a web app so non-technical stakeholders can run scenarios without opening a notebook.

---

## 🚀 How to Run (Google Colab)

1. Download the repository as a `.zip` and extract it
2. Go to [colab.research.google.com](https://colab.research.google.com)
3. **File → Upload notebook** → select any `.ipynb` file
4. **Runtime → Run all** (`Ctrl+F9`) — all dependencies install automatically
5. In `03_Simulator.ipynb`, edit `GOOGLE_PCT` in the simulator cell and press `Shift+Enter` to explore scenarios

No local environment setup required.

---

## 🛠️ Tech Stack

| Library | Role |
|---|---|
| `pandas` / `numpy` | Data wrangling and feature engineering |
| `scikit-learn` | Ridge Regression, StandardScaler, TimeSeriesSplit, metrics |
| `scipy.optimize` | SLSQP constrained budget optimization |
| `matplotlib` / `seaborn` | Static charts and correlation heatmap |
| `plotly` | Interactive trend visualization |

---

## 👤 About

Built by a **Marketing Scientist** specializing in performance marketing analytics, media mix modeling, and data-driven budget allocation.

- 📊 Focus: Paid acquisition, ROAS optimization, attribution modeling, growth analytics
- 🧠 Stack: Python, SQL, scikit-learn, Google Ads API, Meta Ads API
- 📫 [LinkedIn](#) | [Portfolio](#)

---

*All data is synthetic and generated for portfolio demonstration purposes. Patterns and benchmarks are calibrated to realistic paid media performance ranges.*
