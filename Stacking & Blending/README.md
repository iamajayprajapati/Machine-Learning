# Stacking & Blending

Advanced ensemble methods that combine predictions from multiple base models using a meta-learner.

- **Stacking**: Base model predictions are used as input features to train a meta-model.
- **Blending**: A holdout validation set is used instead of cross-validation for generating meta-features.

## Notebooks

| Notebook | Description |
|----------|-------------|
| `Stacking.ipynb` | Stacking ensemble with multiple base classifiers and a meta-learner |
| `Stacking_mnist.ipynb` | Stacking applied to the MNIST digit classification task |

## Datasets

| File | Description |
|------|-------------|
| `heart.csv` | Heart disease dataset used in the stacking demo |
