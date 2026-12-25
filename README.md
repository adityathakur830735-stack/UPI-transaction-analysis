# UPI Transaction Analysis (2024)

Analysis of 250,000 UPI transactions: volume, failures and fraud, using Python (pandas, scikit-learn) and Power BI.

## Key numbers
| Metric | Value |
|---|---|
| Transactions | 250,000 |
| Total amount | ₹32.8 crore |
| Failure rate | 4.95% |
| Fraud rate | 0.192% |

- Monthly volume is steady (about 19.8K to 21.3K transactions).
- The busiest hour is 19:00; the quietest is 04:00.
- P2P is the most common transaction type (about 45%).

## Fraud model
| Model | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| LogisticRegression | 0.0018 | 0.3854 | 0.0035 | 0.5056 |
| RandomForest | 0.0028 | 0.0312 | 0.0052 | 0.4811 |

Both models perform about the same as random guessing (ROC-AUC near 0.5). The available features do not appear to predict `fraud_flag`, so these models should not be used to detect fraud.

## Project structure
```
data/        raw data (gzipped CSV)
src/         cleaning, EDA and model scripts
reports/     script outputs
images/      dashboard screenshot
dashboard/   Power BI file
```

## How to run
```bash
pip install -r requirements.txt
python src/01_clean_data.py
python src/02_eda.py
python src/03_fraud_model.py
```

## Note on dates
Timestamps are in `DD-MM-YYYY HH:MM` format. Set this explicitly (in Power BI, use an English (India) locale), otherwise many rows are parsed wrongly.
