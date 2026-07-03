# Detailed Results

## Phase 2 — EDA Key Findings

- Dataset: **4,521 rows, 17 columns** — no missing values, no duplicate records.
- Target distribution: **88.48% "no"**, **11.52% "yes"** → imbalanced target variable.
- **Job:** Retired (23.48%) and student (22.62%) customers had the highest subscription rates; blue-collar the lowest (7.29%).
- **Marital status:** Divorced (14.58%) and single (13.96%) customers subscribed more than married customers (9.90%).
- **Education:** Tertiary education customers subscribed most (14.30%) vs. primary education least (9.44%).
- **Housing loan:** Customers without a housing loan subscribed more (15.34% vs. 8.60%).
- **Previous campaign outcome:** Customers with a prior successful outcome had by far the highest subscription probability.
- **Campaign timing:** Best months — October, December, March. Worst — May (highest contact volume, lowest conversion).
- **Previous contacts:** Subscribers averaged 1.09 previous contacts vs. 0.47 for non-subscribers.
- **pdays:** Subscribers had a longer average gap since previous contact (68.64 days vs. 36.01 days).
- **Correlation:** Numerical features were largely uncorrelated (low multicollinearity); the strongest pair was `pdays`/`previous` at 0.58.
- Outliers in `balance` and `duration` were **retained**, treated as genuine high-value/high-engagement customer behavior rather than data errors.

---

## Phase 3 — Model Performance

Train/test split: 80/20, class balance preserved in both (train: 3,240 "no" / 422 "yes"; test: 760 "no" / 99 "yes").

Feature engineering produced **51 engineered features** from 7 numerical + 9 categorical (one-hot encoded) columns.

| Model | Accuracy | Precision (Yes) | Recall (Yes) | F1 (Yes) | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.8929 | 0.5778 | 0.2626 | 0.3611 | 0.8813 |
| Decision Tree | 0.8917 | 0.5536 | 0.3131 | 0.4000 | 0.4696 |
| Random Forest | 0.8952 | 0.7143 | 0.1515 | 0.2500 | **0.9133** |
| **Gradient Boosted Trees** | 0.8917 | 0.5375 | **0.4343** | **0.4804** | 0.9033 |

**Selected model: Gradient Boosted Trees**
- Highest Recall and F1-score for the positive class (correctly identifying likely subscribers matters more than raw accuracy for a marketing use case).
- Strong ROC-AUC, close to Random Forest's best-in-class score.
- Random Forest was rejected despite its top accuracy/AUC because its recall (15.15%) was too low — it would miss the majority of real subscribers.
- Decision Tree was rejected due to its very low ROC-AUC (0.4696), indicating poor class separation despite a competitive F1.

**Top predictive features** (validated against EDA findings): call `duration`, previous campaign outcome (`poutcome`), account `balance`, customer `age`, and campaign timing (`month`, `day`).

---

## Phase 4 — Streaming Demo

- Loaded artifacts: preprocessing pipeline (12 stages), GBT model, 51 feature names, label mapping (`0 → no`, `1 → yes`).
- Deployment metadata carried over from Phase 3: Recall = 0.4343, F1 = 0.4804, ROC-AUC = 0.9033.
- Demo batch of 3 simulated customers streamed through the pipeline in real time, e.g.:

| age | job | marital | balance | prediction | probability | priority |
|---|---|---|---|---|---|---|
| 35 | management | married | 4500 | NO | 0.1166 | Low Priority |
| 52 | technician | married | 1200 | YES | (higher probability) | Medium/High Priority |

Marketing priority thresholds: **High ≥ 0.80**, **Medium ≥ 0.50**, **Low < 0.50**.

---

## Phase 5 — Data Parallelism Benchmark

Simulated dataset: **452,100 rows** (100× replication of the original 4,521-row dataset).

| Partitions | Processing Time (sec) | Throughput (rows/sec) |
|---|---|---|
| 1 | 4.6963 | 96,267 |
| 2 | 2.5536 | 177,044 |
| **4** | **1.7963** | **251,684** |
| 8 | 1.8646 | 242,465 |
| 16 | 3.6035 | 125,461 |

- Best configuration: **4 partitions**, ~62% faster than a single partition.
- Beyond 8 partitions, task scheduling overhead outweighs parallelism gains — more partitions is not always better.
- Distributed prediction using the saved GBT model across all 452,100 rows completed in **~3.56 seconds**, confirming the trained pipeline scales without modification.
