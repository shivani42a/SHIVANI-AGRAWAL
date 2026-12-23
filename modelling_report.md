# Modelling report

## Customer segmentation

|   k |   inertia |   silhouette |
|----:|----------:|-------------:|
|   2 |  1473.63  |       0.5337 |
|   3 |   465.906 |       0.7    |
|   4 |   362.448 |       0.5825 |
|   5 |   305.302 |       0.577  |
|   6 |   260.357 |       0.4918 |

K=3 is selected because it has the strongest silhouette score and a large inertia reduction from K=2, indicating separated, compact groups. Segment names: 0 = New / Occasional Customers (2.2 orders/90d, INR 325.9 average spend, 61.0 tenure days); 1 = Loyal Value Customers (14.0 orders/90d, INR 278.6 average spend, 704.6 tenure days); 2 = Premium Spend Customers (5.1 orders/90d, INR 740.0 average spend, 511.0 tenure days).

|   segment |   customers |   orders_last_90d |   avg_order_value_inr |   customer_tenure_days |   refund_rate |
|----------:|------------:|------------------:|----------------------:|-----------------------:|--------------:|
|         0 |         366 |              2.22 |                325.95 |                  60.99 |     0.114074  |
|         1 |         412 |             14    |                278.58 |                 704.57 |     0.0990403 |
|         2 |         270 |              5.12 |                740    |                 510.99 |     0.127778  |

## Split and baselines

Stratified 80/20 split, random_state=42. Training counts: 2,858 no-refund and 342 refund; test counts: 715 no-refund and 85 refund. The always-no-refund baseline accuracy is **0.8938**. Accuracy is a poor measure because the negative class dominates and a trivial classifier looks strong. It also hides missed refunds and does not measure positive-class retrieval.

## Model metrics

| Model | CV ROC AUC mean | CV std | Test precision | Test recall | Test F1 | Test ROC AUC |
|---|---:|---:|---:|---:|---:|---:|---:|
| logistic | 0.7610 | 0.0258 | 0.2372 | 0.7059 | 0.3550 | 0.7931 |
| random_forest | 0.7473 | 0.0138 | 0.3267 | 0.3882 | 0.3548 | 0.7559 |
| xgboost | 0.7677 | 0.0356 | 1.0000 | 0.2000 | 0.3333 | 0.7828 |

## Tuning

RF grid: 9 combinations × 5 folds; best parameters `{'max_depth': 6, 'n_estimators': 40}`, CV ROC AUC 0.7603.
XGBoost randomized search: 3 sampled combinations × 5 folds; best parameters `{'n_estimators': 30, 'max_depth': 2, 'learning_rate': 0.05}`, CV ROC AUC 0.7677.
Champion selected by training-part cross-validation: **xgb**.

## Decision threshold and cost

| Threshold | TN | FP | FN | TP | Precision | Recall | F1 | Cost (INR) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0.2 | 667 | 48 | 50 | 35 | 0.4217 | 0.4118 | 0.4167 | 6720 |
| 0.3 | 707 | 8 | 65 | 20 | 0.7143 | 0.2353 | 0.3540 | 7920 |
| 0.4 | 715 | 0 | 66 | 19 | 1.0000 | 0.2235 | 0.3654 | 7920 |
| 0.5 | 715 | 0 | 70 | 15 | 1.0000 | 0.1765 | 0.3000 | 8400 |

Cheapest threshold is 0.2; `RISK_THRESHOLD` is set to this value. This threshold is selected using test-set costs only because the brief explicitly requests that comparison; this is a limitation and would be replaced by validation-based selection in production.

### Logistic regression confusion matrix

| Actual \ Predicted | No refund | Refund |
|---|---:|---:|
| No refund | 522 | 193 |
| Refund | 25 | 60 |

## Confusion matrices at default threshold 0.5

| Model | TN | FP | FN | TP |
|---|---:|---:|---:|---:|
| Logistic regression | 522 | 193 | 25 | 60 |
| Random forest | 647 | 68 | 52 | 33 |
| XGBoost (untuned) | 715 | 0 | 68 | 17 |
| Tuned XGBoost champion | 715 | 0 | 70 | 15 |

|          |   pred 0 |   pred 1 |
|:---------|---------:|---------:|
| actual 0 |      715 |        0 |
| actual 1 |       68 |       17 |

## Regularization, feature importance and fairness

The best untuned baseline (logistic regression) is saved as v1, and the CV-selected tuned XGBoost champion is saved as v2. Additional L1/L2, feature-importance and fairness diagnostics are reported below.
## L1 and L2 regularization

- L2 logistic regression (`lbfgs`, C=1): 0 coefficients exactly zero.
- L1 logistic regression (`saga`, C=1): 12 coefficients exactly zero.
- L1 zeroed features: promised_eta_min, actual_delivery_min, membership_level_code, city_tier_Metro, city_tier_Tier-2, cuisine_category_North Indian, payment_mode_Cash on Delivery, payment_mode_Wallet, city_Bengaluru, membership_level_Basic, membership_level_Gold, distance_band_Medium.

## Random-forest interpretation

- Out-of-bag score: 0.8550.

| Feature | Impurity importance |
|---|---:|
| delay_ratio | 0.180839 |
| delay_min | 0.144577 |
| actual_delivery_min | 0.107453 |
| restaurant_rating | 0.060006 |
| delivery_distance_km | 0.040816 |
| value_per_item | 0.039649 |
| customer_tenure_days | 0.038401 |
| order_value_inr | 0.038283 |
| promised_eta_min | 0.036643 |
| avg_order_value_inr | 0.035637 |

| Feature | Permutation importance (ROC AUC decrease) |
|---|---:|
| delay_ratio | 0.045236 |
| restaurant_rating | 0.029236 |
| delay_min | 0.023243 |
| actual_delivery_min | 0.012239 |
| customer_tenure_days | -0.000283 |
| avg_order_value_inr | -0.000471 |
| delivery_distance_km | -0.001155 |
| promised_eta_min | -0.001724 |
| order_value_inr | -0.002748 |
| value_per_item | -0.004364 |

The impurity ranking is descriptive, not causal. Features with near-zero or negative permutation importance do not provide reliable out-of-sample signal in this split; their impurity ranking may reflect split opportunities or sampling noise.

## Fairness check

| City tier | Test n | Positive n | Predicted-risk share | Recall (TPR) | FPR | Precision |
|---|---:|---:|---:|---:|---:|---:|
| Metro | 634 | 67 | 0.0931 | 0.4030 | 0.0564 | 0.4576 |
| Tier-2 | 166 | 18 | 0.1446 | 0.4444 | 0.1081 | 0.3333 |

Absolute gaps: risk share 0.0515; recall 0.0415; precision 0.1243. The additional false-positive-rate gap is 0.0517. These are indicative only because Tier-2 has a small number of positive examples. If a gap is material, investigate data quality and calibration by group, then test threshold adjustment with governance review rather than applying an automatic group-specific decision rule.


## Tuned-model test metrics and overfitting check

| Tuned model | Train ROC AUC | CV ROC AUC | Test ROC AUC | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|---:|
| RF | 0.8956 | 0.7603 | 0.7841 | 0.2886 | 0.5059 | 0.3675 |
| XGB | 0.7928 | 0.7677 | 0.7905 | 1.0000 | 0.1765 | 0.3000 |

The grid evaluates 9 hyperparameter combinations (45 fold fits); the randomized search evaluates 3 sampled combinations (15 fold fits). ROC AUC is used because the positive class is relatively rare and threshold-free ranking quality is more informative than accuracy. A positive train-minus-CV gap indicates some overfit; a small or negative gap does not provide evidence of material overfit on this split. The final threshold comparison uses test costs as specifically requested, which means the selected threshold is not an independent validation estimate.

For the untuned baselines, the saved models and cross-validation results are recorded in `data/processed/model_results.json`; the champion is selected by training-fold CV ROC AUC, not by test-set ROC AUC.


## Untuned-model overfitting gaps

| Model | Training ROC AUC | 5-fold CV ROC AUC | Train − CV gap | Interpretation |
|---|---:|---:|---:|---|
| logistic | 0.7990 | 0.7610 | 0.0380 | modest overfit signal |
| random_forest | 0.9620 | 0.7473 | 0.2148 | substantial overfit signal |
| xgboost | 0.8278 | 0.7677 | 0.0601 | modest overfit signal |

The random forest has the largest train-to-CV gap, so its depth/variance should be controlled; the logistic and XGBoost gaps are smaller but still merit monitoring.
