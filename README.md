# DSA 2050A — Week 9: Model selection and defensible evaluation

**Members and student IDs:** Joseph Uthasyo (674146), Veronicah Mwichigi (673730), John Lyomoki (673396)  
**Submission:** One shared GitHub repository link per group  
**Course:** DSA 2050A Data Science Methodology  
**Week:** 9

## Group responsibilities
Complete the lab **in your existing groups**. Work together on one notebook and one repository. Record each member's concrete contribution in the table below. Each member should contribute visibly through Git commits or documented co-authored work.

| Group member | Student ID | Work completed | GitHub username or commit reference |
|---|---|---|---|
| Joseph Uthasyo | 674146 | Repository setup and coordination; data inspection and leakage reasoning (Steps 1-2); permutation importance (Step 8); final run and README | Jozee509N |
| John Lyomoki | 673396 | Leakage-safe pipeline, dummy baseline, model comparison and selection (Steps 3-6) | lyosticles |
| Veronicah Mwichigi | 673730 | Out-of-fold confusion matrix, error and subgroup analysis (Step 7) | Veronicahmwichigi |

The model-selection rationale and the final reflection were written and approved by all three members.

## Study objective
A fictional Kenyan internet provider wants to identify customers who are likely to cancel (churn). Our objective is to choose and defend one model using evidence from the development data only (training and cross-validation), and to keep the final test set untouched until the choice is frozen, so that the final score is an honest estimate of performance on new customers.

## Data statement
Synthetic fictional customer data created for teaching. No real customer records.

## Setup and reproduction
1. Open this folder in VS Code.
2. Create/select a Python environment (3.10–3.13 recommended).
3. In **Terminal → New Terminal**, run `python -m pip install -r requirements.txt`.
4. Open `notebooks/Week9_Model_Selection_Lab.ipynb` and **Select Kernel**.
5. Run each cell in order. Complete the rationale before the final-test cell.

## Prediction-time features and excluded fields
- Target: `churn` (1 = left; 0 = stayed).
- Excluded: `customer_id` (identifier), `cancellation_confirmed` (post-outcome leakage: it is only recorded after the customer has cancelled).
- Allowed features (8): `tenure_months`, `monthly_charges_kes`, `service_calls_90d`, `support_tickets_90d`, `plan_type`, `region`, `autopay` and `customer_segment`. These describe the customer's account and recent activity, and would all be known before a cancellation happens.

## Experiments and model selection
- Primary metric chosen before comparison: **F1**.
- CV: **5-fold stratified, shuffle=True, seed=42**, the same fold object for every model.

Best configuration per model family:

| Model | Best setting | Mean F1 | F1 std | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 | Mean precision | Mean recall |
|---|---|---|---|---|---|---|---|---|---|---|
| Logistic regression | C = 1 | 0.470 | 0.053 | 0.391 | 0.534 | 0.472 | 0.434 | 0.519 | 0.624 | 0.378 |
| Decision tree | max_depth = 3 | 0.398 | 0.049 | 0.392 | 0.457 | 0.316 | 0.437 | 0.391 | 0.566 | 0.318 |

Full candidate comparison from `reports/experiment_log.csv`:

| Model | Settings | Mean F1 | F1 std | Mean precision | Mean recall |
|---|---|---|---|---|---|
| Logistic regression | C = 0.1 | 0.465 | 0.054 | 0.625 | 0.371 |
| Logistic regression | C = 1 | 0.470 | 0.053 | 0.624 | 0.378 |
| Logistic regression | C = 10 | 0.470 | 0.053 | 0.624 | 0.378 |
| Decision tree | max_depth = 3 | 0.398 | 0.049 | 0.566 | 0.318 |
| Decision tree | max_depth = 5 | 0.382 | 0.023 | 0.583 | 0.287 |
| Decision tree | max_depth = 8 | 0.372 | 0.051 | 0.495 | 0.300 |

Baseline (majority-class dummy): mean accuracy 0.665, mean F1 0.000.

- **Chosen model:** Logistic regression
- **Tuned hyperparameters:** C = 1 (`model__C = 1`)
- **Mean/SD CV F1:** 0.470 / 0.053
- **Why this choice:** We chose logistic regression (C = 1) because it had the highest mean F1 under the same 5-fold stratified CV used for every candidate (0.470 vs 0.398 for the best decision tree, max_depth = 3). The 0.072 gap is larger than the fold standard deviation of either model (0.053 and 0.049), so it is unlikely to be noise, and the two models had similar variability. Logistic regression also had higher mean recall (0.378 vs 0.318) and higher mean precision (0.624 vs 0.566), so it caught more churners with a better share of correct alerts. All candidates beat the majority-class baseline, which looked good on accuracy (0.665) but scored 0.0 F1 because it never predicts churn. The depth-5 tree was the most stable (std 0.023), but its mean F1 was lower (0.382), so we did not trade performance for stability. Logistic regression is also simpler and easier to explain. C = 1 and C = 10 tied, so we kept C = 1, the more regularised setting.

The rationale frozen before the final test is saved in `reports/frozen_selection.json`.

## Error and subgroup analysis

### Out-of-fold confusion matrix (development data)

| Actual \ Predicted | Stay | Churn |
|---|---|---|
| Stay | 1,605 | 205 |
| Churn | 566 | 344 |

![Development out-of-fold confusion matrix](reports/development_confusion_matrix.png)

- **False positives (205):** customers flagged as high risk who actually stayed. The provider would spend a retention offer on someone who was not leaving.
- **False negatives (566):** customers predicted to stay who actually churned. The provider loses these customers without any attempt to keep them.
- Churn recall is only about 0.38 (precision about 0.63), so roughly 62% of churners are missed. Errors are concentrated in missed churners rather than false alarms.

### New vs Established customers

| Segment | Customers | Actual churners | Recall | Precision | False negatives |
|---|---|---|---|---|---|
| New | 452 | 261 | 0.782 | 0.652 | 57 |
| Established | 2,268 | 649 | 0.216 | 0.593 | 509 |

Recall is not worse for new customers; it is considerably worse for **established** customers. The model finds about 78 of every 100 churners among new customers but only about 22 of every 100 among established customers. Established customers account for 509 of the 566 false negatives (about 90%), so that is where the errors are concentrated.

We interpret this cautiously. Both groups are reasonably large, but they differ a lot in size and in churn rate (about 58% of new customers churned against about 29% of established customers). The recall gap may partly reflect these different base rates. These are out-of-fold results on the development data, not an untouched test, so we do not claim to know why the model behaves differently across the two groups.

### Business implications
Most churners go undetected, especially among established customers, who make up most of the customer base. A retention campaign driven by this model would reach many new at-risk customers but miss most at-risk established ones. The provider should treat the model as a screening aid, not a complete churn detector, and should consider a lower decision threshold or a separate approach for established customers, weighing the cost of a wasted offer against the cost of a lost customer.

## Permutation importance
Computed on a held-out 25% slice of the development data (F1 scoring, 5 repeats). Full table: `reports/permutation_importance.csv`.

| Rank | Feature | Mean F1 decrease | Std |
|---|---|---|---|
| 1 | `tenure_months` | 0.079 | 0.024 |
| 2 | `support_tickets_90d` | 0.035 | 0.016 |
| 3 | `customer_segment` | 0.018 | 0.006 |
| 4 | `monthly_charges_kes` | 0.016 | 0.023 |
| 5 | `plan_type` | 0.015 | 0.015 |
| 6 | `region` | 0.006 | 0.013 |
| 7 | `service_calls_90d` | 0.003 | 0.007 |
| 8 | `autopay` | 0.002 | 0.017 |

![Permutation importance](reports/permutation_importance.png)

The two most relied-upon features are **`tenure_months`** (0.079) and **`support_tickets_90d`** (0.035). Shuffling tenure removes more than twice as much F1 as shuffling support tickets, so the model relies on how long a customer has been with the provider more than on anything else.

**Association is not causation.** A high score means this model uses the feature to predict churn, not that changing tenure or support tickets would make customers stay or leave. Tenure may simply be associated with other factors, and the data is synthetic.

Limitations of permutation importance: correlated features share importance (for example tenure and customer segment, since new customers presumably have short tenure), which can understate both; and the estimates come from a single held-out slice, with standard deviations as large as the mean for several features, so only the top few rankings are reliable.

## Final test (run once only)
The frozen model (logistic regression, C = 1) was refit on all development data and evaluated once on the final test set (680 customers, 228 churners).

| Metric | Development CV | Final test |
|---|---|---|
| F1 | 0.470 (std 0.053) | **0.449** |
| Precision | 0.624 | **0.585** |
| Recall | 0.378 | **0.364** |
| Accuracy | 0.72 (out-of-fold) | **0.700** |

| Actual \ Predicted | Stay | Churn |
|---|---|---|
| Stay | 393 | 59 |
| Churn | 145 | 83 |

The test F1 is about 0.02 lower than the CV mean. This is smaller than the fold-to-fold standard deviation (0.053), so we do not consider it concerning: the model generalised reasonably. The main weakness carried over: recall is still low (0.364), and 145 of the 228 churners were missed. `reports/frozen_selection.json` was written before `reports/final_metrics.json`, the final test was run once, and no result from it was used to change the model.

## Limitations and ethics
1. **Synthetic data.** The records are generated for teaching, so patterns in them may not reflect real customer behaviour, and results should not be assumed to transfer to a real provider.
2. **Modest and uneven performance.** Recall is low overall (about 0.36-0.38), and far lower for established customers (0.22) than for new ones (0.78). Using the model as-is could leave most established at-risk customers without any retention effort.
3. **No time dimension.** Cross-validation used random splits of one snapshot, so we cannot tell how the model behaves as customer behaviour, prices or competition change (temporal drift).
4. **Limited search.** We compared two model families with three settings each and kept the default decision threshold; other models or thresholds might perform better.
5. **Importance is not causation** (see above), so the features the model relies on should not be treated as levers for reducing churn.

**Before real use:** validate the model on out-of-time data, choose the decision threshold using the real cost of a lost customer against the cost of a retention offer, and monitor recall (including for each customer segment) after launch. Retention decisions should have human review, customer data must be handled under data-protection rules, and the model must not be used to deny or worsen service to any group.

## Final reflection
1. **Why should models share folds?** So that differences in score reflect the models and not the luck of the split. Every model was trained and validated on the same five splits (one fixed `StratifiedKFold`), which makes the comparison fair.
2. **What does F1 measure?** The harmonic mean of precision and recall. For churn it balances catching churners against wasting offers on customers who would stay. Unlike accuracy it ignores true negatives, so it is not inflated by the majority class (the dummy model had 0.665 accuracy but 0.0 F1).
3. **Where do errors concentrate?** In missed churners: 566 false negatives against 205 false positives, and about 90% of the false negatives (509 of 566) are established customers.
4. **What is the highest-reliance feature?** `tenure_months`, with a mean F1 decrease of 0.079 when shuffled. This shows the model relies on it, not that tenure causes churn.
5. **Why is the final-test score not a tuning tool?** If we used it to pick or adjust a model, information from the test set would shape our decisions and the score would no longer be an unbiased estimate for new customers. We froze the choice first, ran the test once, and would document any problem as a limitation rather than fix it.

## Evidence checklist
- [x] Executed notebook with explanations
- [x] `reports/experiment_log.csv`
- [x] `reports/subgroup_metrics.csv`
- [x] `reports/permutation_importance.csv`
- [x] `reports/frozen_selection.json` created before test
- [x] `reports/final_metrics.json` generated once
- [x] Two generated PNG charts
- [x] Meaningful commits or co-authorship evidence for all group members
- [x] Completed group contribution table with names and student IDs

## Final group review
- [x] One team member verified the notebook runs from start to finish
- [x] Group discussed and approved the written model-selection rationale
- [x] No one used final-test scores to revise the model
- [x] One representative will submit the shared URL to the course LMS

## GitHub repository URL
https://github.com/Jozee509N/DSA2050-Week9-Lab