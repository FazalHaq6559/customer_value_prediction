# Predicting 30-Day Customer Value

Predicts each existing customer's net product revenue over the next 30 days from past transactions.

## Data
UCI Online Retail II (CC BY 4.0): https://doi.org/10.24432/C5CG6D
Download the workbook and save it as `Data/online_retail.xlsx`.

## Setup
    pip install -r requirements.txt

## Run order (from the repository root)
1. `Data_wrangling.ipynb` (reads `online_retail.xlsx` from the root and creates `cleaned_transactions.csv`; keep copies of both in the root and in `Data/`)
2. `Data_Exploration.ipynb`, `EDA.ipynb`
3. `Feature_Engineering.ipynb` (first full-history features, kept for reference)
4. `Modeling.ipynb` (snapshots, models, evaluation, plots)
5. `python src/make_report_figures.py` (report figures)

## Key results (mean of six time-based folds)
| Model | MAE | RMSE |
|---|---|---|
| 90-day average | 158.4 | 787.8 |
| Tweedie LightGBM + features | 148.5 | 759.5 |
