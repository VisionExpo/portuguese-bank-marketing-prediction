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

The notebook compares a baseline, logistic regression, a random forest and gradient boosting. Each is tuned with `RandomizedSearchCV` on the same five stratified folds of the training data, using PR-AUC because only 11.27% of customers subscribed. Models within one standard error of the best are then separated by forward validation: train on earlier calls, test on the calls that follow. The final scores come from a 20% stratified test set.

The main model excludes `duration` (known only after the call) and `campaign` (a final call count, unknown when the call list is made). It keeps `contact`, `month` and `day_of_week`, which the bank knows or chooses before dialling.

A full run takes about 6 minutes on 4 CPU cores. It also saves the final model, fitted on all records, to `models/term_deposit_model.joblib`.

## Results

Test set of 8,236 customers, 928 of whom subscribed:

| Model | PR-AUC | ROC-AUC | Precision | Recall | F1 | Accuracy |
|---|---|---|---|---|---|---|
| Baseline (always the average rate) | 0.113 | 0.500 | 0.000 | 0.000 | 0.000 | 0.887 |
| Logistic regression | 0.451 | 0.801 | 0.443 | 0.592 | 0.506 | 0.870 |
| **Random forest (production model)** | **0.487** | **0.812** | **0.468** | **0.599** | **0.526** | **0.878** |
| Gradient boosting | 0.488 | 0.813 | 0.459 | 0.613 | 0.525 | 0.875 |

Random forest and gradient boosting tie in cross-validation (0.467). The random forest was chosen on forward validation, before looking at the test set. It also does better on later calls (0.521 against 0.441).

Precision, recall, F1 and accuracy use a cut-off chosen on the training data. Random forest confusion matrix:

| | Model: do not prioritise | Model: call first |
|---|---|---|
| Did not subscribe | 6,677 | 631 |
| Subscribed | 372 | 556 |

- **Benefit:** the best-scored 20% of customers contain 66% of subscribers, a rate 3.3 times the average.
- **Expect less on a new campaign:** when trained on earlier calls and tested on later ones, the top 20% subscribed at about 1.9 times the average rate.
- **Main limitation:** within a single month, ROC-AUC falls to 0.582. Much of the score comes from recognising good periods, not good customers.
- **Effect of `duration`:** adding it would raise cross-validated PR-AUC from 0.467 to 0.660, but it cannot be used before a call.

The notebook ends with the marketing recommendations, the challenges and reasons, and a final conclusion with next steps.

## Delivery scope

1. Exploratory data analysis and data-quality checks.
2. Preprocessing pipeline for numeric and categorical features.
3. Leakage-aware benchmark and deployable model comparison.
4. Marketing-team recommendations grounded in validated model findings.
5. Challenges, decisions, and reasons in the same notebook.
