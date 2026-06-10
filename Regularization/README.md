# Regularization

Techniques for penalising model complexity to reduce overfitting. Covers Ridge (L2), Lasso (L1), and Elastic Net (L1 + L2) regularization.

## Subfolders

### Ridge Regularization (L2)
Penalises the sum of squared coefficients — shrinks all coefficients toward zero.

| Notebook | Description |
|----------|-------------|
| `Ridge Regularization/Ridge.ipynb` | Ridge regression implementation and intuition |
| `Ridge Regularization/ridge-regression-key-understandings.ipynb` | Key concepts and visualisations for Ridge |

### Lasso Regularization (L1)
Penalises the sum of absolute coefficients — can shrink coefficients to exactly zero (feature selection).

| Notebook | Description |
|----------|-------------|
| `lasso Regularization/lasso-regression.ipynb` | Lasso regression implementation |
| `lasso Regularization/lasso-regression-key-points.ipynb` | Key points and visualisations for Lasso |

### Elastic Net Regularization (L1 + L2)
Combines Ridge and Lasso penalties — useful when features are correlated.

| Notebook | Description |
|----------|-------------|
| `Elastic Net Regularization/elastic-net-regression.ipynb` | Elastic Net regression implementation |
