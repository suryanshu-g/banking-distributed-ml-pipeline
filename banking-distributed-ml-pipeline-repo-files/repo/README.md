# 🏦 Distributed Banking Analytics & Predictive ML Pipeline

*An end-to-end distributed data engineering and machine learning project built on Hadoop, Hive, and Apache Spark — covering storage, exploratory analysis, predictive modeling, real-time streaming, and large-scale data parallelism.*

[![Apache Spark](https://img.shields.io/badge/Apache%20Spark-4.0-E25A1C?logo=apachespark&logoColor=white)](https://spark.apache.org/)
[![Hadoop](https://img.shields.io/badge/Hadoop-HDFS%20%2F%20Hive-66CCFF?logo=apachehadoop&logoColor=white)](https://hadoop.apache.org/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📖 Project Overview

Modern banks generate enormous volumes of customer data — demographics, account balances, loan histories, campaign interactions — every single day. Making sense of that data at scale requires more than a spreadsheet or a single-machine script; it requires a **distributed data architecture**.

This project simulates a real-world banking data environment using the **Bank Marketing dataset** (4,521 customer records, 17 features), and builds a complete distributed pipeline across five phases:

| Phase | Focus | Tools |
|---|---|---|
| **Phase 1** | Data warehousing — storing and querying banking data at scale | Hadoop HDFS, Hive |
| **Phase 2** | Exploratory Data Analysis — uncovering customer & campaign patterns | Apache Spark |
| **Phase 3** | Predictive modeling — predicting term deposit subscriptions | Spark ML |
| **Phase 4** | Real-time transaction/customer scoring | Spark Structured Streaming |
| **Phase 5** | Scaling to enterprise-size data via data parallelism | Spark (RDD/DataFrame partitioning) |

🎥 **Full video walkthrough:** see [`video/README.md`](video/README.md) for the link.

---

## 🎯 Objectives

1. **Data Analysis & Management** — Use Hadoop and Hive to store and query large-scale banking data.
2. **Exploratory Data Analysis (EDA)** — Use Spark to uncover trends, patterns, and anomalies in customer behavior.
3. **Predictive Modeling** — Use Spark ML to predict whether a customer will subscribe to a term deposit.
4. **Real-Time Transaction Analysis** — Use Spark Structured Streaming to score incoming customer records the moment they arrive.
5. **Data Parallelism** — Benchmark and optimize Spark's partitioning strategy on a simulated enterprise-scale (452K+ row) dataset.

---

## 🗂️ Dataset

**Source:** Bank Marketing Dataset (`bank.csv`) — 4,521 records, 17 columns.

| Column | Description |
|---|---|
| `age` | Age of the customer |
| `job` | Job type |
| `marital` | Marital status |
| `education` | Education level |
| `default` | Has credit in default? |
| `balance` | Account balance |
| `housing` | Has a housing loan? |
| `loan` | Has a personal loan? |
| `contact` | Contact communication type |
| `day` / `month` | Last contact date |
| `duration` | Last contact duration (seconds) |
| `campaign` | # of contacts during this campaign |
| `pdays` | Days since last contact from a previous campaign (`-1` = never contacted) |
| `previous` | # of contacts before this campaign |
| `poutcome` | Outcome of the previous campaign |
| `y` | **Target** — did the customer subscribe to a term deposit? |

See [`data/README.md`](data/README.md) for details on obtaining the dataset.

---

## 🏗️ Architecture

```
                ┌────────────────────┐
                │   bank.csv (raw)   │
                └─────────┬──────────┘
                          │
                 ┌────────▼─────────┐
      Phase 1 →  │  Hadoop HDFS/Hive │   (storage & SQL querying)
                 └────────┬─────────┘
                          │
                 ┌────────▼─────────┐
      Phase 2 →  │   Apache Spark    │   (exploratory data analysis)
                 └────────┬─────────┘
                          │
                 ┌────────▼─────────┐
      Phase 3 →  │     Spark ML      │   (feature engineering + model training)
                 └────────┬─────────┘
                          │
              ┌───────────┴────────────┐
              │                        │
     ┌────────▼─────────┐   ┌──────────▼───────────┐
Phase 4 → Spark Structured │   Phase 5 → Data Parallelism │
     │  Streaming (real-  │   │  (partition tuning at    │
     │  time scoring)     │   │  452K+ row scale)        │
     └─────────────────────┘   └───────────────────────────┘
```

Phases 4 and 5 **reuse** the exact preprocessing pipeline and trained model saved at the end of Phase 3 — no retraining — which mirrors how a model is actually deployed in production.

Full write-up: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)

---

## 📊 Key Results

### EDA Highlights (Phase 2)
- Dataset is clean — **0 missing values, 0 duplicates**.
- Target is imbalanced — **88.5% "no"** vs **11.5% "yes"**.
- Retired customers & students had the **highest subscription rates** (~23%); blue-collar workers the lowest (~7%).
- Customers with **tertiary education** and **no housing loan** subscribed more often.
- Best campaign months: **October, December, March**. Worst (despite highest volume): **May**.
- Numerical features showed **low multicollinearity** (only `pdays`/`previous` correlated at ~0.58).

### Model Comparison (Phase 3)

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.8929 | 0.5778 | 0.2626 | 0.3611 | 0.8813 |
| Decision Tree | 0.8917 | 0.5536 | 0.3131 | 0.4000 | 0.4696 |
| Random Forest | 0.8952 | 0.7143 | 0.1515 | 0.2500 | 0.9133 |
| **Gradient Boosted Trees (Selected)** | 0.8917 | 0.5375 | **0.4343** | **0.4804** | 0.9033 |

**Gradient Boosted Trees** was selected as the final model — it delivers the best recall and F1-score for the positive (subscriber) class while maintaining a strong ROC-AUC, which matters most for a marketing use case where *finding* likely subscribers is the goal.

### Real-Time Streaming (Phase 4)
- Loads the saved Phase 3 pipeline + GBT model — no retraining.
- Scores incoming customer records in real time via `spark.readStream`.
- Outputs a subscription probability, a Yes/No label, and a **marketing priority tag** (High ≥ 80%, Medium ≥ 50%, Low otherwise).

### Data Parallelism Benchmark (Phase 5)
- Simulated an enterprise-scale dataset by replicating `bank.csv` → **452,100 rows**.
- Benchmarked partition counts `[1, 2, 4, 8, 16]`.

| Partitions | Time (sec) | Throughput (rows/sec) |
|---|---|---|
| 1 | 4.6963 | 96,267 |
| 2 | 2.5536 | 177,044 |
| **4** | **1.7963** | **251,684** |
| 8 | 1.8646 | 242,465 |
| 16 | 3.6035 | 125,461 |

- **4 partitions** gave the best throughput — a **~62% reduction** in processing time versus a single partition.
- Beyond 8 partitions, scheduling overhead outweighed parallelism gains.
- The saved GBT model then scored all 452,100 rows in **~3.56 seconds**, proving the pipeline scales without any code changes.

Full details: [`docs/RESULTS.md`](docs/RESULTS.md)

---

## 🛠️ Tech Stack

- **Storage & Querying:** Hadoop HDFS, Apache Hive
- **Distributed Processing:** Apache Spark (PySpark)
- **Machine Learning:** Spark ML (Logistic Regression, Decision Tree, Random Forest, Gradient Boosted Trees)
- **Streaming:** Spark Structured Streaming
- **Visualization:** Matplotlib, Seaborn
- **Environment:** Google Colab / Jupyter Notebook

---

## 📁 Repository Structure

```
banking-distributed-ml-pipeline/
├── README.md                          ← you are here
├── LICENSE
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── phase2_eda.ipynb
│   ├── phase3_predictive_modeling.ipynb
│   ├── phase4_streaming_simulation.ipynb
│   └── phase5_data_parallelism.ipynb
├── docs/
│   ├── ARCHITECTURE.md
│   └── RESULTS.md
├── data/
│   └── README.md
├── models/
│   └── README.md
└── video/
    └── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/banking-distributed-ml-pipeline.git
cd banking-distributed-ml-pipeline
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Get the dataset
Download `bank.csv` (see [`data/README.md`](data/README.md)) and place it wherever your notebook's file path points to (each notebook currently reads from a Google Drive path — update this if running locally or via HDFS).

### 4. Run the notebooks in order
1. `notebooks/phase2_eda.ipynb`
2. `notebooks/phase3_predictive_modeling.ipynb`
3. `notebooks/phase4_streaming_simulation.ipynb`
4. `notebooks/phase5_data_parallelism.ipynb`

> Phase 1 (Hadoop/Hive warehousing) is documented in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## 🎥 Video Walkthrough

A full recorded explanation covering the problem, architecture, EDA, modeling, streaming, and parallelism results is available here → [`video/README.md`](video/README.md)

---

## 🔮 Future Improvements

- Replace the CSV-folder streaming source with a real message queue (Kafka) and add checkpointing for fault tolerance.
- Hyperparameter tuning on the Gradient Boosted Trees model to further improve recall given the class imbalance.
- Deploy on a multi-node cloud Spark cluster (Databricks / EMR / Dataproc) instead of a single local session.
- Add automated CI to validate notebooks run end-to-end.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## 🙋 Author

Built as part of a distributed machine learning coursework project on banking analytics.
Feel free to connect or open an issue if you have questions.
