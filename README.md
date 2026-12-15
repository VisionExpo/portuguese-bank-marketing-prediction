# Portuguese Bank Marketing Prediction

This capstone predicts whether an existing banking customer is likely to subscribe to a term deposit during a marketing campaign.

## Business goal

Help a bank marketing team prioritize customers for outreach using information available before a call. The prediction target is `y`, where `yes` means the customer subscribed to a term deposit.

## Dataset

The project uses `bank-additional-full.csv` from the supplied PRCP-1000 archive. The raw data is intentionally excluded from version control. Place it at:

```text
data/raw/Data/bank-additional/bank-additional-full.csv
```

The verified download contains 41,188 rows and 21 columns.

## Leakage rule

`duration` is only known after the final marketing call. It can be used in a retrospective benchmark to show its effect, but it is excluded from the deployable pre-call model and from any customer-facing recommendation.

## Project layout

```text
notebooks/Portuguese_Bank_Marketing_Prediction.ipynb  # required single-submission notebook
data/raw/                                             # downloaded source archive and CSVs, ignored by Git
models/                                               # serialized model artifacts, ignored by Git
reports/                                              # generated figures and reports, ignored by Git
```

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Open `notebooks/Portuguese_Bank_Marketing_Prediction.ipynb` and run cells in order. The notebook will validate the expected raw-data path before analysis.

## Planned evaluation

The notebook will compare a simple baseline and at least two candidate classifiers using a stratified validation strategy. It will report class balance, precision, recall, F1 score, ROC-AUC, confusion matrix, and a model-comparison table. Results will only be recorded after execution.

## Delivery scope

1. Exploratory data analysis and data-quality checks.
2. Preprocessing pipeline for numeric and categorical features.
3. Leakage-aware benchmark and deployable model comparison.
4. Marketing-team recommendations grounded in validated model findings.
5. Challenges, decisions, and reasons in the same notebook.
