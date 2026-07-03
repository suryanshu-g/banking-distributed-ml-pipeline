# Dataset

This project uses the **Bank Marketing dataset** (`bank.csv`) — 4,521 customer records, 17 columns.

The raw CSV file is **not committed to this repository** (kept out via `.gitignore`) to keep the repo lightweight and because the dataset is publicly available. Instructions to obtain it:

## Option 1 — UCI Machine Learning Repository (original source)
The dataset originates from the UCI Bank Marketing dataset:
https://archive.ics.uci.edu/dataset/222/bank+marketing

Download `bank.csv` (the smaller 4,521-row version used in this project, not the full `bank-additional-full.csv`).

## Option 2 — Kaggle mirror
Several Kaggle mirrors of the same dataset exist — search "Bank Marketing Dataset" and use the 4,521-row `bank.csv` variant to match the row counts referenced throughout this project's notebooks and README.

## Column Reference

| Column | Type | Description |
|---|---|---|
| `age` | integer | Age of the customer |
| `job` | string | Job type |
| `marital` | string | Marital status |
| `education` | string | Education level |
| `default` | string | Has credit in default? |
| `balance` | integer | Account balance |
| `housing` | string | Has a housing loan? |
| `loan` | string | Has a personal loan? |
| `contact` | string | Contact communication type |
| `day` | integer | Last contact day of the month |
| `month` | string | Last contact month |
| `duration` | integer | Last contact duration, in seconds |
| `campaign` | integer | # of contacts during this campaign |
| `pdays` | integer | Days since last contact from a previous campaign (`-1` = never contacted) |
| `previous` | integer | # of contacts before this campaign |
| `poutcome` | string | Outcome of the previous marketing campaign |
| `y` | string | **Target** — did the customer subscribe to a term deposit? (`yes`/`no`) |

## Setting up the file path

Each notebook currently reads the dataset from a Google Drive path (`/content/drive/MyDrive/bank.csv`), since the project was developed in Google Colab. If you're running locally or from HDFS, update the `spark.read.csv(...)` path in each notebook accordingly, e.g.:

```python
df = spark.read.csv("data/bank.csv", header=True, inferSchema=True)
```

or, if querying via Hive (Phase 1):

```sql
SELECT * FROM bank_marketing_db.bank_data;
```
