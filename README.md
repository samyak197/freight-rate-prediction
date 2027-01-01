# Freight rate prediction

Predicts `posted_rate` for 12,000 loads in November and December 2025, trained on January to October.

The final model is LightGBM. Trained on January to August and tested on September and October, its average error is about $44 on normal prices, or $100 with the odd prices included.

## Run

```bash
python -m venv .venv
.venv\Scripts\activate        # Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=python3 notebooks/*.ipynb
```

This runs the five notebooks in order. You can also open them and run them one by one.

| Notebook | What it does |
|---|---|
| `01_explore` | Looks at the data and finds the problems |
| `02_cleaning` | Fixes weights, flags odd prices, matches new cities |
| `03_feature_selection` | Tests every column on later months |
| `04_training` | Compares four models and trains the final one |
| `05_predict` | Fills both prediction files and runs `score.py` |

## Check the output

```bash
python score.py --predictions validation_predictions.csv --december-predictions data/december_chart_inputs.csv
```

This checks the format of both files and saves `scorer_results/candidate_december.png`.
