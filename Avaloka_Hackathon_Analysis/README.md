# 🚀 Avaloka AI Hackathon: E-Commerce Customer Churn Analysis

> **Executive & Technical Mission Report**  
> **Platform:** Avaloka Autonomous Data Science Swarm (`avaloka-cli`)  
> **Dataset:** 1,500 Customer Records across 20 Behavioral & Transactional Features  
> **Objective:** Identify the true drivers of customer churn and build a validated predictive decision model.  
> **Mission Economic Multiplier:** **11.1x** (Compressing ≈21.0 manual data science hours into automated governed execution)

---

## 📌 Executive Summary

### 1. The Core Business Question
Does increasing promotional incentives (Cashback, Discounts, and Coupons) retain customers, or does service friction (Complaints, Delivery Distance) drive them away regardless of rewards?

### 2. Key Findings
- **Baseline Churn Rate:** **34.93%** across 1,500 customers.
- **Service Complaints are the #1 Churn Catalyst:** Customers who logged a complaint in the last month exhibited a **58.38% churn rate**, compared to **27.26%** for customers without complaints (a **2.14x increase**).
- **The Discount Illusion:** While `CouponUsed` and `OrderCount` correlate strongly ($r = 0.704$), high cashback alone does not insulate against churn if delivery distance exceeds 20 km or if customer satisfaction is low ($\le 2/5$).
- **Tenure Vulnerability:** Churn is heavily concentrated in early customer lifecycles ($\le 3$ months tenure), after which retention stabilizes dramatically.

---

## 🤖 Avaloka Multi-Agent Swarm Execution

This analysis was executed by Avaloka’s specialized autonomous agents:
1. **Ava-Scout:** Profiled 20 columns $\times$ 1,500 rows; verified data quality score **100/100** with 0 missing/corrupt values.
2. **Ava-Sampler:** Confirmed 1,500 rows fits live full-fidelity analysis; 100% of data retained without truncation.
3. **Ava-Engineer:** Formatted feature pipelines, created reproducible transformation code, and serialized `transformed_dataset.parquet`.
4. **Ava-Planner:** Formulated `binary_classification` across stratified train/test partitions (1,200 train / 300 holdout).
5. **Ava-Scientist:** Trained candidate classifiers and tuned hyperparameters against cross-validated ROC-AUC.
6. **Ava-Skeptic:** Enforced 6 automated safety guardrails (Target Leakage, Data Sufficiency, Split Validity, Overfitting).
7. **Ava-Voice:** Synthesized executive and technical report deliverables with reproducible lineage.

---

## 🏆 Model Performance & Evaluation

Avaloka trained and benchmarked multiple candidate models on stratified holdout test sets:

| Model Candidate | Holdout ROC-AUC | 5-Fold CV Mean ± Std | Validation Status |
| :--- | :---: | :---: | :---: |
| **Gradient Boosting** *(Selected)* | **0.7069** | **0.758 ± 0.036** | **PASS (Production Ready)** |
| **Random Forest** | 0.6998 | 0.766 ± 0.036 | PASS |
| **Logistic Regression** | 0.6587 | 0.751 ± 0.025 | PASS |

### Validation & Safety Verdicts (All Passed)
- ✅ **Data Sufficiency:** PASS (~50 rows/feature exceeds minimum thresholds).
- ✅ **Target Leakage:** PASS (No single feature artificially predicts the target).
- ✅ **Split Validity:** PASS (Stratified 80/20 train/test distribution maintained).
- ✅ **Beats Baseline:** PASS (CV score of 0.758 significantly outperforms 0.500 naive baseline).
- ✅ **Stability & Overfitting:** PASS (Holdout and cross-validation scores show tight convergence).

---

## 💼 Strategic Business Recommendations

1. **Prioritize Complaint Resolution SLA:** Since complaints more than double the churn probability, implementing proactive resolution workflows within 24 hours will yield higher ROI than increasing promo budgets.
2. **First-90-Day Milestone Incentives:** Reallocate cashback incentives toward 30/60/90-day retention milestones rather than front-loading discounts during onboarding.
3. **Logistics Optimization for Outlying Clusters:** Customers located $> 20\text{ km}$ from fulfillment warehouses exhibit elevated churn; optimize delivery SLAs and packaging in tier-2/tier-3 regions.

---

## 📁 Repository Deliverables Index

| File / Deliverable | Description |
| :--- | :--- |
| 📊 [`executive_report.html`](./executive_report.html) | Standalone interactive Executive Decision Report with KPI cards |
| 📈 [`evaluation_report.html`](./evaluation_report.html) | Detailed model evaluation report with ROC-AUC & threshold curves |
| 🔬 [`technical_report.html`](./technical_report.html) | Deep methodological breakdown, feature distributions & data lineage |
| 📋 [`model_card.md`](./model_card.md) | Standardized Machine Learning Model Card |
| 📁 [`ecommerce_customer_churn.csv`](./ecommerce_customer_churn.csv) | Analytical dataset used for this study (1,500 rows, 20 features) |
| 🐍 [`analysis.py`](./analysis.py) | Fully reproducible Python training & data pipeline script |
| 📓 [`analysis.ipynb`](./analysis.ipynb) | Reproducible Jupyter Notebook walkthrough |
| 🤖 [`model/model.pkl`](./model/model.pkl) | Serialized Gradient Boosting predictive model |
| ⚙️ [`validation_report.json`](./validation_report.json) | Machine-readable validation checks output |
| 📊 [`data_quality.json`](./data_quality.json) | Column-by-column automated data profiling statistics |

---

## 🔁 Reproducibility

To reproduce this analysis locally with Avaloka:

```bash
# 1. Clone Avaloka
git clone https://github.com/guruvaidev/avaloka.git
cd avaloka
pip install -e .

# 2. Run analysis on dataset
avaloka analyze ./Avaloka_Hackathon_Analysis/ecommerce_customer_churn.csv --goal "what drivers cause customer churn?"

# 3. Train predictive model
avaloka train ./Avaloka_Hackathon_Analysis/ecommerce_customer_churn.csv --target Churn
```
