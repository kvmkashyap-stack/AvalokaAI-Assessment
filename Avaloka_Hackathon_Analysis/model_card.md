# Model card — Predict 'Churn'

- **Mission:** `1b20b9ecf07b`
- **Task:** binary_classification
- **Target:** Churn
- **Primary metric:** roc_auc
- **Selected model:** gradient_boosting
- **Validation verdict:** PASS (max safe deployment level 4/4)

## Intended use

Decision support for the stated goal. Not a substitute for human judgement on high-stakes decisions.

## Performance

| Candidate | roc_auc | CV mean ± std |
|---|---|---|
| gradient_boosting | 0.7069 | 0.758 ± 0.036 |
| random_forest | 0.6998 | 0.766 ± 0.036 |
| logistic_regression | 0.6587 | 0.751 ± 0.025 |

## Training data

- Rows: 1200 train / 300 test
- Features: 18

## Limitations & ethical considerations

- Estimated manual effort and value are heuristics pending customer calibration.

## Validation checks

- **data_sufficiency** — PASS: ~50 rows/feature suggests >= 950 rows for 19 features.
- **target_leakage** — PASS: No feature is near-perfectly predictive of the target.
- **split_validity** — PASS: Used 'stratified_train_test' (1200 train / 300 test rows).
- **beats_baseline** — PASS: CV roc_auc 0.758 beats the prior baseline (0.500) by more than fold noise.
- **stability** — PASS: CV roc_auc = 0.758 +/- 0.036 (stable).
- **overfitting** — PASS: Holdout and CV scores are consistent.
