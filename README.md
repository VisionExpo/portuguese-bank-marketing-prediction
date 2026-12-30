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

## Evaluation

The notebook compares a baseline, logistic regression and a random forest. The model is chosen by five-fold stratified cross-validation on the training data, using PR-AUC because only 11.27% of customers subscribed. The final scores come from a 20% stratified test set.

The main model excludes `duration` (known only after the call) and `campaign` (a final call count, unknown when the call list is made). It keeps `contact`, `month` and `day_of_week`, which the bank knows or chooses before dialling.

## Results

Test set of 8,236 customers, 928 of whom subscribed:

| Model | PR-AUC | ROC-AUC | Precision | Recall | F1 | Accuracy |
|---|---|---|---|---|---|---|
| Baseline (always the average rate) | 0.113 | 0.500 | 0.000 | 0.000 | 0.000 | 0.887 |
| Logistic regression | 0.451 | 0.801 | 0.452 | 0.578 | 0.507 | 0.874 |
| **Random forest (selected)** | **0.479** | **0.809** | **0.480** | **0.581** | **0.526** | **0.882** |

Precision, recall, F1 and accuracy use a cut-off chosen on the training data. Random forest confusion matrix:

| | Model: do not prioritise | Model: call first |
|---|---|---|
| Did not subscribe | 6,725 | 583 |
| Subscribed | 389 | 539 |

- **Benefit:** the best-scored 20% of customers contain 66% of subscribers, a rate 3.3 times the average.
- **Expect less on a new campaign:** when trained on earlier calls and tested on later ones, the top 20% subscribed at 1.8 to 2.0 times the average rate.
- **Main limitation:** within a single month, ROC-AUC falls to 0.577. Much of the score comes from recognising good periods, not good customers.
- **Effect of `duration`:** adding it would raise cross-validated PR-AUC from 0.465 to 0.647, but it cannot be used before a call.

The notebook ends with the marketing recommendations, and the challenges, decisions and reasons.

## Delivery scope

1. Exploratory data analysis and data-quality checks.
2. Preprocessing pipeline for numeric and categorical features.
3. Leakage-aware benchmark and deployable model comparison.
4. Marketing-team recommendations grounded in validated model findings.
5. Challenges, decisions, and reasons in the same notebook.
