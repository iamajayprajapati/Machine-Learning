# Pipeline

Building end-to-end ML pipelines using sklearn's `Pipeline` and `ColumnTransformer` to chain preprocessing and modelling steps.

## Notebooks

| Notebook | Description |
|----------|-------------|
| `predict-without-pipeline.ipynb` | Manual preprocessing + prediction without a pipeline |
| `predict-using-pipeline.ipynb` | Same workflow refactored into a sklearn Pipeline |
| `titanic _without_using_pipeline.ipynb` | Titanic classification without pipeline |
| `titanic _using_pipeline.ipynb` | Titanic classification using a full sklearn Pipeline |

## Saved Models

| File | Description |
|------|-------------|
| `pipe.pkl` | Serialised Pipeline object |
| `models/clf.pkl` | Saved classifier model |
| `models/ohe_sex.pkl` | Saved OHE encoder for the Sex column |
| `models/ohe_embarked.pkl` | Saved OHE encoder for the Embarked column |

## Datasets

| File | Description |
|------|-------------|
| `train.csv` | Titanic training dataset |
