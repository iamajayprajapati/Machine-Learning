# Machine Learning Notes

A comprehensive collection of machine learning notes, implementations, and experiments — organised by topic. Each folder contains Jupyter notebooks covering theory, worked examples, and sklearn implementations.

## Topics

| Folder | Description |
|--------|-------------|
| [Gathering Data](./Gathering%20Data/) | Loading data from CSVs, JSON, APIs, and web scraping |
| [EDA](./EDA/) | Exploratory data analysis — univariate, bivariate, and automated profiling |
| [Handling](./Handling/) | Date/time features and mixed-type variables |
| [Missing Value univariate](./Missing%20Value%20univariate/) | Simple imputation — mean, median, mode, random sample |
| [Missing Value multivariate](./Missing%20Value%20multivariate/) | KNN imputer and MICE (IterativeImputer) |
| [Outliers](./Outliers/) | Outlier detection and removal — IQR, percentiles, Z-score |
| [Encoding](./Encoding/) | One-hot encoding, ordinal encoding, ColumnTransformer |
| [Encoding Numerical data](./Encoding%20Numerical%20data/) | Binarization and discretization of continuous features |
| [Feature Engineering](./Feature%20Engineering/) | Feature scaling (normalization, standardization), construction, and splitting |
| [Function Transformer](./Function%20Transformer/) | Log and power transformations to handle skewed distributions |
| [Gradient Descent](./Gradient%20Descent/) | BGD, SGD — step-by-step derivation and animated visualisations |
| [Linear Regression](./Linear%20Regression/) | Simple linear regression from scratch and with sklearn |
| [Multiple Linear Regression](./Multiple%20Linear%20Regression/) | Multiple features — normal equation and sklearn |
| [Polynomial Regression](./Polynomial%20Regression/) | Non-linear regression using polynomial features |
| [Regularization](./Regularization/) | Ridge (L2), Lasso (L1), and Elastic Net regularization |
| [Logistic Regression](./Logistic%20Regression/) | Binary classification — perceptron trick, sigmoid, gradient descent |
| [Softmax Regression](./Softmax%20Regression/) | Multiclass logistic regression with softmax |
| [Classification Metrics](./Classification%20Metrics/) | Accuracy, precision, recall, F1, ROC-AUC, confusion matrix |
| [Decision Tree](./Decision%20Tree/) | Tree classifiers/regressors with dtreeviz visualisations |
| [Ensemble Learning](./Ensemble%20Learning/) | Bagging and voting ensembles |
| [Random Forest](./Random%20Forest/) | Random forest, OOB score, feature importance |
| [Boosting](./Boosting/) | AdaBoost, Gradient Boosting, XGBoost, CatBoost, LightGBM |
| [Stacking & Blending](./Stacking%20%26%20Blending/) | Meta-learning with stacked ensembles |
| [K Means](./K%20Means/) | K-Means clustering with elbow method |
| [Clustering](./Clustering/) | DBSCAN and hierarchical agglomerative clustering |
| [PCA](./PCA/) | Principal component analysis from scratch and on MNIST |
| [Pipeline](./Pipeline/) | End-to-end sklearn Pipelines with ColumnTransformer |

## Root Notebooks

| Notebook | Description |
|----------|-------------|
| `100 Days ML.ipynb` | 100-day machine learning challenge notebook |
| `end_to_end_ml.ipynb` | Full end-to-end ML project walkthrough |
| `Iris_Flower_Classification.ipynb` | Iris classification — a classic ML starter project |
| `K-Means.ipynb` | K-Means clustering demo |
| `t-SNE.ipynb` | t-SNE dimensionality reduction and visualisation |

## Tech Stack

- **Python** — NumPy, Pandas, Matplotlib, Seaborn
- **Scikit-learn** — preprocessing, models, pipelines, metrics
- **XGBoost / LightGBM / CatBoost** — gradient boosting libraries
- **dtreeviz** — decision tree visualisation
- **ydata-profiling** — automated EDA reports
- **Git LFS** — large dataset files tracked with Git Large File Storage
