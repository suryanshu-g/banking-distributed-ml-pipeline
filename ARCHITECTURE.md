# Architecture & Pipeline Design

## Why a distributed architecture?

Traditional single-machine processing (e.g. plain pandas) struggles with banking-scale data along three dimensions:

- **Volume** — millions of customer and transaction records.
- **Variety** — structured numeric fields (balance, age) alongside categorical fields (job, education, campaign outcome).
- **Velocity** — new customer interactions arriving continuously, not just in scheduled batches.

This project addresses all three using a layered, distributed pipeline.

---

## Phase 1 — Storage & Querying (Hadoop + Hive)

The raw `bank.csv` dataset is treated as it would be in a real banking data warehouse:

- **HDFS (Hadoop Distributed File System)** stores the data across a distributed, fault-tolerant file system rather than a single disk.
- **Hive** provides a SQL-like interface (HiveQL) on top of HDFS, allowing the data to be queried the same way an analyst would query a relational data warehouse — without needing to load everything into memory on one machine.

This phase simulates how a bank would manage its raw data repositories before any analysis happens.

---

## Phase 2 — Exploratory Data Analysis (Apache Spark)

`notebooks/phase2_eda.ipynb`

- Data is loaded into a **Spark DataFrame** (`spark.read.csv`) with schema inference.
- Data quality checks (nulls, duplicates), summary statistics, distribution plots, and groupBy-aggregate analyses (subscription rate by job, education, marital status, month, etc.) are all executed as **distributed Spark operations** — the same code would scale identically to millions of rows.
- Output: a set of validated business insights that directly inform feature selection in Phase 3.

---

## Phase 3 — Predictive Modeling (Spark ML)

`notebooks/phase3_predictive_modeling.ipynb`

- **Feature engineering pipeline** built with Spark ML `Pipeline`:
  `StringIndexer` → `OneHotEncoder` → `VectorAssembler` (→ `StandardScaler` for Logistic Regression only)
- **Models trained:** Logistic Regression, Decision Tree, Random Forest, Gradient Boosted Trees — all trained via Spark ML, so training is distributed across partitions.
- **Evaluation:** Accuracy, Precision, Recall, F1-score, ROC-AUC, and confusion matrices via `MulticlassClassificationEvaluator` / `BinaryClassificationEvaluator`.
- **Artifacts saved** (to be reused without retraining in later phases):
  - `preprocessing_pipeline/` — fitted Spark ML `PipelineModel`
  - `gbt_model/` — fitted `GBTClassificationModel`
  - `feature_names.json`, `label_mapping.json`, `deployment_summary.json`, `model_comparison.csv`

---

## Phase 4 — Real-Time Streaming (Spark Structured Streaming)

`notebooks/phase4_streaming_simulation.ipynb`

- Loads the **exact** preprocessing pipeline and GBT model saved in Phase 3 — no retraining, guaranteeing training/serving consistency.
- `spark.readStream` watches a directory for new incoming customer CSV files, matched against a predefined schema.
- Each new batch flows through: preprocessing pipeline → GBT model → probability extraction → business labeling (`prediction_label`, `marketing_priority`).
- Output sink: an in-memory Spark table (`customer_predictions`), queryable via Spark SQL in real time.

This demonstrates how a bank could plug live customer interaction data into an always-on scoring service.

---

## Phase 5 — Data Parallelism & Scalability

`notebooks/phase5_data_parallelism.ipynb`

- No new model is trained here — the goal is purely to demonstrate Spark's **data parallelism**.
- The original 4,521-row dataset is replicated 100× to simulate an enterprise workload → **452,100 rows**.
- Spark's `repartition()` is benchmarked across partition counts `[1, 2, 4, 8, 16]`, measuring wall-clock processing time and throughput for each configuration.
- The saved Phase 3 pipeline + GBT model are then reused to run distributed predictions across the full 452K-row dataset, confirming the production pipeline scales unmodified.

---

## End-to-End Data Flow

```
Raw CSV
   │
   ▼
HDFS + Hive  (Phase 1 — storage & SQL querying)
   │
   ▼
Spark DataFrame  (Phase 2 — EDA)
   │
   ▼
Spark ML Pipeline + Models  (Phase 3 — train, evaluate, save)
   │
   ├──────────────────────────────┐
   ▼                              ▼
Spark Structured Streaming   Data Parallelism Benchmark
(Phase 4 — real-time scoring) (Phase 5 — scale to 452K+ rows)
```

Phases 4 and 5 both **load, not retrain**, the artifacts from Phase 3 — this is intentional and mirrors how models are deployed in real production systems: train once, serve everywhere.
