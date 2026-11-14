# Assessments & Technical Evaluations

This repository contains completed technical evaluations and project assessments.

---

## 🚀 Avaloka AI Engineering Hackathon (Nov 2026)
- **Directory:** [`Avaloka_Hackathon_Analysis/`](./Avaloka_Hackathon_Analysis/)
- **Mission:** Customer Churn & Retention Analysis using Avaloka's multi-agent data science swarm.
- **Key Deliverables:**
  - 📊 **Executive Decision Report:** [`executive_report.html`](./Avaloka_Hackathon_Analysis/executive_report.html)
  - 📈 **Model Evaluation Report:** [`evaluation_report.html`](./Avaloka_Hackathon_Analysis/evaluation_report.html)
  - 🔬 **Technical Methodology:** [`technical_report.html`](./Avaloka_Hackathon_Analysis/technical_report.html)
  - 📋 **Governed Model Card:** [`model_card.md`](./Avaloka_Hackathon_Analysis/model_card.md)
  - 🐍 **Reproducible Pipeline:** [`analysis.py`](./Avaloka_Hackathon_Analysis/analysis.py) & [`analysis.ipynb`](./Avaloka_Hackathon_Analysis/analysis.ipynb)
  - 📁 **Dataset:** [`ecommerce_customer_churn.csv`](./Avaloka_Hackathon_Analysis/ecommerce_customer_churn.csv) (1,500 rows, 20 features)
- **Key Results:**
  - Evaluated **Gradient Boosting** (ROC-AUC: 0.707, CV: 0.758), Random Forest, and Logistic Regression.
  - Passed all governance & validation checks (Target Leakage, Data Sufficiency, Split Validity, Overfitting).
  - Economic Multiplier: **11.1x** (compressed ≈12.8 human manual analysis hours into automated agent execution).

---

## 🛠️ Round 1 Assessments
- [`event_scheduler.py`](./event_scheduler.py) — Interval overlap detection & room allocation using min-heaps ($O(N \log N)$).
- [`lru_cache.py`](./lru_cache.py) — O(1) Cache eviction with hash map and doubly linked list.
