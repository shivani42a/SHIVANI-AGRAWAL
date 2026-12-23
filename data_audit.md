# Data audit

- Raw shape: **(4080, 21)**.
- Fully duplicated rows: **80**.

## Raw data types

| Column | dtype |
|---|---|
| order_id | object |
| customer_id | object |
| order_date | object |
| order_hour | int64 |
| city | object |
| city_tier | object |
| cuisine_category | object |
| membership_level | object |
| payment_mode | object |
| weather | object |
| items_count | int64 |
| order_value_inr | int64 |
| delivery_distance_km | float64 |
| promised_eta_min | int64 |
| actual_delivery_min | int64 |
| restaurant_rating | float64 |
| customer_age | float64 |
| customer_tenure_days | int64 |
| orders_last_90d | int64 |
| avg_order_value_inr | int64 |
| refund_requested | int64 |

## Missing values

| Column | Missing |
|---|---:|
| order_id | 0 |
| customer_id | 0 |
| order_date | 0 |
| order_hour | 0 |
| city | 0 |
| city_tier | 0 |
| cuisine_category | 0 |
| membership_level | 0 |
| payment_mode | 0 |
| weather | 0 |
| items_count | 0 |
| order_value_inr | 0 |
| delivery_distance_km | 0 |
| promised_eta_min | 0 |
| actual_delivery_min | 0 |
| restaurant_rating | 169 |
| customer_age | 195 |
| customer_tenure_days | 0 |
| orders_last_90d | 0 |
| avg_order_value_inr | 0 |
| refund_requested | 0 |

## Numeric describe

|       |   order_hour |   items_count |   order_value_inr |   delivery_distance_km |   promised_eta_min |   actual_delivery_min |   restaurant_rating |   customer_age |   customer_tenure_days |   orders_last_90d |   avg_order_value_inr |   refund_requested |
|:------|-------------:|--------------:|------------------:|-----------------------:|-------------------:|----------------------:|--------------------:|---------------:|-----------------------:|------------------:|----------------------:|-------------------:|
| count |     4080     |      4080     |          4080     |               4080     |           4080     |              4080     |            3911     |       3885     |               4080     |          4080     |              4080     |           4080     |
| mean  |       17.283 |         3.589 |           397.344 |                  4.132 |             36.512 |                50.958 |               4.084 |         40.798 |                557.574 |            10.913 |               370.72  |              0.107 |
| std   |        3.78  |         1.584 |           370.4   |                  2.369 |              9.917 |                18.84  |               0.492 |         13.889 |                293.422 |             5.775 |               184.174 |              0.309 |
| min   |       10     |         1     |            95     |                  0.4   |             15     |                13     |               2.5   |         18     |                  3     |             1     |               156     |              0     |
| 25%   |       14     |         2     |           244.75  |                  2.4   |             29     |                39     |               3.7   |         28     |                417.75  |             5     |               262     |              0     |
| 50%   |       18     |         3     |           312     |                  3.7   |             35     |                49     |               4.1   |         41     |                588     |            13     |               298.5   |              0     |
| 75%   |       20     |         5     |           430     |                  5.4   |             42     |                59     |               4.4   |         53     |                755     |            15     |               355     |              0     |
| max   |       23     |         9     |          8874     |                 14     |             80     |               290     |               5     |         65     |               1309     |            22     |               963     |              1     |

## Cleaning decisions

- Exact duplicates are removed, keeping the first row; the resulting table has 4,000 rows and unique order IDs.
- `restaurant_rating` missing values are filled with the median (4.1), a robust central value that is not pulled by extreme ratings.
- `customer_age` missing values are filled with the median (41.0), a robust age statistic that preserves a plausible central age without using the target.
- `is_high_value_order` flags values outside the 1.5×IQR fences. The flagged values are retained because high-value orders are valid business events and may be important risk signals; deleting them would erase the very cases to monitor.
- `distance_band` edges in km: (-∞, 2], (2, 5], (5, 8], (8, +∞), labelled Short, Medium, Long, Very long.
- Membership is ordinal: Basic=0, Silver=1, Gold=2. Alphabetical integer encoding would not preserve the business progression and could imply a false order.
- Scaling is performed in the modelling pipeline, fitted on training data only, so test observations do not influence scale parameters. Cleaning and customer segmentation are computed on all rows by design; this is a known simplification and potential leakage risk for strict prospective evaluation.