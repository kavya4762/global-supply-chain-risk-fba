# Predicting and Managing Supply Chain Disruption Risk in Global Shipping

**1503520 – Fundamentals of Business Analytics | MSc Business Analytics, University of Sharjah | Fall 2026–2027**
Instructor: Prof. M. Adel Serhani

An end-to-end analytics project on 5,000 international shipments (Jan 2024 – Dec 2025). We clean and engineer the data, then apply **descriptive, predictive and prescriptive** techniques to answer: *which shipments are most exposed to disruption, why, and what can managers do about it?* Results are presented in an interactive Power BI dashboard.

**Interactive dashboard:** https://kavya4762.github.io/global-supply-chain-risk-fba/

---

## Team

| Member | Student ID | Contribution |
|---|---|---|
| Maryam MHD Ali Sharif | U26100189 | EDA, Logistic Regression, Linear Regression, Random Forest Regressor comparison |
| Kavya Govardanan | U26100203 | Feature Engineering, Association Rules Mining, Decision Tree, SVM, Portfolio Model, Power BI |
| Maritza Tabina BT Rudi Bastian | U26104563 | K-means Clustering, Forecasting, Decision Analysis, Data Visualization, Power BI |

---

## Repository Structure

```
global-supply-chain-risk-fba/
├── index.html                              # Project website hosting the Power BI dashboard
├── dataset/
│   ├── global_supply_chain_risk_2026.csv   # Raw dataset (Kaggle)
│   ├── supply_chain_engineered dataset.csv # Cleaned data + 16 engineered features (30 columns)
│   └── model_inputs_X.csv                  # Numeric, one-hot encoded model inputs (32 columns)
└── models/
    ├── eda_feature_engineering.py          # Cleaning, validation, outliers, feature engineering, EDA
    ├── regression.py                       # Logistic regression, linear regression, random forest
    ├── asso_dt_svm_pf.py                   # Association rules, decision tree, SVM, portfolio model
    ├── kmeansforecastingdecisionanalysis.py# K-means, forecasting, decision analysis
    └── outputs/                            # Exported tables and figures
```

---

## Dataset

- **Source:** [Global Supply Chain Risk and Logistics 2024–2026 (Kaggle)](https://www.kaggle.com/datasets/nudratabbas/global-supply-chain-risk-and-logistics-2024-2026/)
- **Size:** 5,000 shipments, 14 attributes, 64 routes (8 origin ports × 9 destination ports)
- **Targets:** `Disruption_Occurred` (binary, 61.3% disrupted) and `Lead_Time_Days` (modelled as `Log_Lead_Time`)
- **Note:** The data appears to be at least partly synthetic (e.g. every hurricane shipment was disrupted), so findings should be read as patterns in this dataset and a demonstration of method.

### Data preparation highlights
- No missing values or duplicates; 14 logical validation checks all passed.
- 518 lead-time outliers (10.4%) were **kept**: they are slow modes meeting storms and hurricanes, not errors. Skew was handled with a log transform.
- 16 engineered features: date parts, route, `Log_Lead_Time`, six band columns, `Days_per_1000km`, `Is_Hurricane`, `Severe_Weather`.
- Lead time is never used as an input for predicting disruption, to avoid data leakage.
- All classifiers share one stratified 80/20 split (`random_state = 42`): 4,000 train / 1,000 test.

---

## Methods

| Phase | Technique | Script |
|---|---|---|
| Descriptive | K-means route clustering, association rules (Apriori), time-series forecasting (Holt-Winters) | `kmeansforecastingdecisionanalysis.py`, `asso_dt_svm_pf.py` |
| Predictive | Logistic regression, linear regression, random forest, decision tree, SVM | `regression.py`, `asso_dt_svm_pf.py` |
| Prescriptive | Decision analysis (mode, carrier, origin port), portfolio optimisation, what-if analysis | `kmeansforecastingdecisionanalysis.py`, `asso_dt_svm_pf.py`, Power BI |
| Visualization | Two-page interactive Power BI dashboard | `index.html` |

**Stack:** Python (pandas, NumPy, scikit-learn, statsmodels, SciPy, matplotlib) in Google Colab; Microsoft Power BI.

---

## Key Findings

| Area | Result |
|---|---|
| Weather | Disruption rate: 37% (clear) → 80% (storm) → **100% (hurricane)**. The main driver across all seven techniques. |
| Geopolitical risk | Disruption rises from 45% (low) to 74% (severe); roughly doubles the odds per 1 SD. |
| Transport mode | Changes **speed, not disruption**. Air averages 1.6 days vs 39.9 for Sea; disruption is ~61% for every mode. |
| Carrier reliability | High-reliability carriers: 57.3% expected disruption vs 64.8% for Low, a ~7.5 pp reduction. The most practical lever. |
| Clustering | Two route profiles chosen by silhouette score (0.214): 44 faster/less exposed routes and 20 slow, weather-exposed routes. |
| Disruption models | Logistic regression is best: **74.1% accuracy, ROC-AUC 0.829** (baseline 61.3%). Without hurricanes: 67.5% accuracy, AUC 0.742. |
| Lead-time models | Linear regression R² = 0.929 (MAE 3.99 days); random forest R² = 0.99 (MAE 0.96 days). |
| Forecast | Average lead time projected to stay stable at roughly 9.4–11.0 days for Jan–Jun 2026, with wide uncertainty. |
| Portfolio (assumed costs) | A balanced 60% Rail / 40% Road mix beats the current mix on cost, time and weather exposure. |

**Recommendation:** combine weather and geopolitical risk into an early-warning logistic risk score at booking time, favour high-reliability carriers on risky lanes, and use the lead-time model to set realistic delivery promises.

---

## Power BI Dashboard

1. **Supply Chain Disruption Risk Dashboard** – KPI cards (volume, disruption rate, average lead time, very slow share, carrier reliability), disruption by weather and risk band, lead-time forecast with confidence interval, fuel price trend, and the decision payoff matrix.
2. **Route Optimizer & What-If Analysis** – pick an origin and destination, adjust the speed-vs-cost priority and shipment weight, and get recommended mode, estimated cost, lead time and disruption rate.

Access it through the project website: https://kavya4762.github.io/global-supply-chain-risk-fba/

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/kavya4762/global-supply-chain-risk-fba.git
   cd global-supply-chain-risk-fba
   ```
2. Install the dependencies:
   ```bash
   pip install pandas numpy scikit-learn statsmodels scipy matplotlib mlxtend
   ```
3. Run the scripts in `models/` in this order, since later scripts reuse the prepared files:
   1. `eda_feature_engineering.py`
   2. `regression.py`
   3. `asso_dt_svm_pf.py`
   4. `kmeansforecastingdecisionanalysis.py`
4. The scripts were developed in Google Colab, so update the file paths at the top of each script to point to the `dataset/` folder if running locally.

The two prepared files are always joined on `Shipment_ID`, never by row position.

---

## Assumptions and Limitations

- The dataset has no cost, price or capacity data. The **portfolio model uses assumed freight rates** (USD per tonne-km: Air 0.60, Road 0.10, Rail 0.04, Sea 0.015), clearly labelled as illustrative and adjustable in the Power BI what-if page.
- Only 24 months of history, so seasonal forecasts should be interpreted cautiously.
- Route-level differences were not stable between 2024 and 2025 (57–101 shipments per route).
- Roughly half of the disruption models' accuracy comes from the hurricane rule; models should be validated on new shipments before real-world use.

**Future work:** real cost data, longer history, live risk feeds, and mixed-mode (e.g. air + rail) transport routes.

---

## References

- Dataset: Kaggle, *Global Supply Chain Risk and Logistics 2024–2026*
- Pedregosa, F. et al. (2011). Scikit-learn: Machine Learning in Python. *JMLR*, 12, 2825–2830.
- Seabold, S. and Perktold, J. (2010). statsmodels: Econometric and statistical modeling with Python. *Proceedings of the 9th Python in Science Conference.*
- Microsoft. [Power BI documentation](https://learn.microsoft.com/power-bi/)
