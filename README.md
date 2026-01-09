# Predictive Maintenance: HDD Failure Forecasting (Backblaze Drive Stats)

Predict hard drive failures from daily S.M.A.R.T. telemetry using the public Backblaze Drive Stats dataset.  
This repo builds an end-to-end analytics and ML workflow on Google Cloud:

- Ingest zipped daily CSV snapshots into Google Cloud Storage (GCS)
- Load a date-partitioned, clustered BigQuery table (tens of GB scale)
- Curate model-specific datasets with labels for multiple failure horizons
- Train XGBoost classifiers (with and without history features)
- Backtest operational impact using unexpected breaks and false alarms (H1 2019)

## Why this project

Drive failure prediction is a reliability + telemetry problem where:
- the signal is noisy
- failures are rare
- strong ML metrics can still be unusable operationally

So the pipeline includes a production-style backtest that estimates how many failures you would miss and how many unnecessary maintenance actions you would trigger.

---

## Dataset

Backblaze publishes daily snapshots for each operational drive (one row per drive per day), including:
- drive identifiers (serial number, model)
- capacity and metadata
- failure label (1 means it was the last operational day before failure)
- S.M.A.R.T. attributes (vary by year, schema evolves over time)

Files are packaged as zipped CSVs (annual for early years, quarterly later).

---

## Architecture

1. Download zipped Drive Stats CSVs and stage raw files in GCS
2. Load raw snapshots into BigQuery as a date-partitioned and clustered table
3. Filter to a single model (default: ST4000DM000) to reduce cross-model behavior differences
4. Create labels and ML datasets for multiple horizons:
   - fail today
   - fail today or tomorrow
   - fail this week
   - fail this month
5. Train:
   - baseline SMART rule model (domain rule)
   - XGBoost models with:
     - last-value features (no history)
     - history aggregations (mean/var/min/max across window)
6. Backtest on H1 2019:
   - unexpected breaks (failed but not predicted)
   - false alarms (predicted but did not fail)

---

## Repo contents

Typical files used in the workflow:

- upload_to_gcs.sh  
  Downloads Backblaze zips, extracts CSVs, uploads to gs://<bucket>/hard-drive-failure/...

- GCStoBigQuery.py  
  Loads raw CSVs from GCS into BigQuery with schema updates enabled

- create_dataset.py  
  Filters to a target model, drops high-null columns, creates horizon labels, writes cleaned tables

- create_ml_datasets.py  
  Builds 50/50 class-split ML tables and a test_2019 table for backtesting

- train_and_eval.py  
  Trains XGBoost models and writes metrics + artifacts to train_results/

- test.py  
  Runs an operational backtest over H1 2019 and exports test_results.csv

- Exploratory_Visualizations.ipynb  
  EDA for SMART time series and near-failure behavior

- Model_Interpretability.ipynb  
  Feature importance and SHAP-based interpretability

If your repo structure differs, adjust paths in the commands below.

---

## Prerequisites

### GCP services
- Cloud Storage
- BigQuery
- Optional: Vertex AI / AI Platform Notebooks

### Local tools
- Python 3.10+ recommended
- gcloud and gsutil installed and authenticated

### Python packages
- pandas, numpy
- google-cloud-bigquery, google-cloud-storage
- xgboost
- scikit-learn
- shap (optional, for interpretability)

---

## Setup

### 1) Authenticate to GCP

```bash
gcloud auth login
gcloud config set project YOUR_PROJECT_ID
```

If you use a service account:

```bash
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account.json"
```

### 2) Create a GCS bucket

Pick the same region you will use for BigQuery.

```bash
gsutil mb -l us-central1 gs://YOUR_BUCKET_NAME
```

### 3) Create a BigQuery dataset

Use the same location as the bucket.

```bash
bq --location=US mk -d YOUR_DATASET
```

### 4) Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
pip install -U pip
```

If you have requirements.txt:

```bash
pip install -r requirements.txt
```

Otherwise:

```bash
pip install pandas numpy google-cloud-bigquery google-cloud-storage scikit-learn xgboost shap
```

---

## Quickstart

Set these variables once per terminal session:

```bash
export PROJECT="YOUR_PROJECT_ID"
export BUCKET="YOUR_BUCKET_NAME"
export DATASET="YOUR_DATASET"
```

### Step A: Download and upload Drive Stats to GCS

```bash
bash upload_to_gcs.sh "$BUCKET"
```

Expected behavior:
- downloads Backblaze zip files
- extracts CSVs (folder names vary by year/quarter)
- uploads into gs://$BUCKET/hard-drive-failure/...

This can take 10 to 15 minutes depending on network and disk.

### Step B: Load raw snapshots into BigQuery

```bash
python3 GCStoBigQuery.py --project="$PROJECT" --bucket="$BUCKET" --dataset="$DATASET"
```

This creates a partitioned table named all_data by default.

Notes:
- The schema evolves by year, so the loader enables field additions/relaxation.
- The table is partitioned by date and clustered by model and serial_number.

### Step C: Build a cleaned, labeled dataset for one model

```bash
python3 create_dataset.py --project="$PROJECT" --dataset="$DATASET" --model="ST4000DM000" --null_threshold=0.3
```

What this does:
- filters to one drive model
- drops columns with more than 30% nulls (configurable)
- adds derived labels for multiple horizons
- writes:
  - cleaned_data
  - cleaned_data_imputed

### Step D: Create ML tables and a test split

```bash
python3 create_ml_datasets.py --project="$PROJECT" --dataset="$DATASET" --table="cleaned_data"
```

Outputs:
- four ML tables with a 50/50 class split (one per horizon)
- test_2019 table used for backtesting (first half of 2019)

### Step E: Train models

```bash
python3 train_and_eval.py --project="$PROJECT" --dataset="$DATASET" --bq_source_tables="50_50_fail_today,50_50_fail_today_or_tomorrow,50_50_fail_this_week,50_50_fail_this_month"
```

Training time varies. End-to-end training for multiple horizons typically takes tens of minutes.

### Step F: Backtest operational impact

```bash
python3 test.py --bucket="$BUCKET"
```

This produces:
- progress logs per date range
- test_results.csv summarizing:
  - Unexpected Breaks
  - False Alarms
  - Initial False Alarms

---

## BigQuery tables

By default, the workflow creates:

- all_data  
  Raw, partitioned, clustered snapshots (large table)

- cleaned_data  
  Single-model filtered data with labels

- cleaned_data_imputed  
  Same as cleaned_data but with mode imputation for SMART columns

- 50_50_fail_today  
- 50_50_fail_today_or_tomorrow  
- 50_50_fail_this_week  
- 50_50_fail_this_month  
  ML-ready tables built from 10-day windows

- test_2019  
  Date-filtered test table for H1 2019 backtesting

If you change table names, pass them through CLI flags.

---

## Validation and data quality

This project includes lightweight validation steps in the pipeline logic:
- schema evolution handling during loads
- null-percentage based feature filtering
- label generation checks (sanity bounds on days-to-failure)
- consistent partitioning by date

Recommended additions if you extend the repo:
- a small pytest suite for label logic and window construction
- BigQuery assertions (row counts, null rates, key uniqueness) executed as CI checks

---

## Results and interpretation

There are two ways to interpret model performance:

1. Standard ML metrics (precision, recall, F1, AUC) from training runs
2. Operational backtest metrics on H1 2019
   - unexpected breaks: failures you missed
   - false alarms: maintenance you triggered unnecessarily

Use Model_Interpretability.ipynb to explore feature importance and SHAP explanations for individual predictions.

---

## Cost and performance notes

BigQuery storage and query costs depend on:
- how many years/quarters you ingest
- whether you run full table scans
- clustering effectiveness (model, serial_number)

Tips:
- keep dataset and bucket in the same region
- rely on date partition filters in queries
- when exploring, start with one model and a bounded date range

---

## Troubleshooting

Dataset location mismatch  
BigQuery dataset and GCS bucket must be in the same region.

Permission errors  
Verify your account/service account has:
- write access to the bucket
- BigQuery Job User
- BigQuery Data Editor (or equivalent dataset permissions)

Schema issues during load  
This workflow handles schema additions, but corrupted CSVs or unexpected formats can still break loads. Re-run the upload step and validate a few files manually.

---

## Roadmap (optional improvements)

- Hyperparameter tuning and calibrated probability thresholds per horizon
- Better class imbalance handling than naive downsampling
- Multi-model training with transfer learning or model embeddings
- Scheduled pipelines (Cloud Composer or Cloud Scheduler)
- A lightweight failure risk report service that queries BigQuery and returns summaries (API or chatbot)

---
