# Saved Model Artifacts

Phase 3 (`notebooks/phase3_predictive_modeling.ipynb`) saves the following artifacts, which are then **reused without retraining** in Phase 4 (streaming) and Phase 5 (data parallelism):

```
models/
├── preprocessing_pipeline/     # Fitted Spark ML PipelineModel (StringIndexer, OneHotEncoder, VectorAssembler)
├── gbt_model/                  # Fitted GBTClassificationModel (Gradient Boosted Trees)
├── feature_names.json          # List of 51 engineered feature names
├── label_mapping.json          # {"0": "no", "1": "yes"}
├── model_comparison.csv        # Accuracy / Precision / Recall / F1 / ROC-AUC for all 4 models
└── deployment_summary.json     # Recommended model + key metrics for deployment
```

## Why these aren't committed to the repo

Spark ML model directories (`preprocessing_pipeline/`, `gbt_model/`) are saved as Parquet/metadata folders that can be tens of megabytes and contain many small binary part-files — not ideal for Git. They're excluded via `.gitignore`.

## Regenerating the artifacts

Run `notebooks/phase3_predictive_modeling.ipynb` end-to-end. The final cells save everything to:

```python
PROJECT_DIR = "/content/drive/MyDrive/BankMarketingProject"
MODEL_DIR = os.path.join(PROJECT_DIR, "models")
```

Update `PROJECT_DIR` to point at this repo's `models/` folder (or your preferred storage location — HDFS in a full production setup) if you want Phases 4 and 5 to load from a local path instead of Google Drive.

## Deployment Summary (from Phase 3)

```json
{
    "recommended_model": "Gradient Boosted Trees",
    "business_objective": "Predict customer subscription to term deposits",
    "best_recall": 0.4343,
    "best_f1": 0.4804,
    "roc_auc": 0.9033
}
```
