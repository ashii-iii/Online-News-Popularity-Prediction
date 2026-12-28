# Online News Popularity Prediction

An ML regression project predicting the number of social media shares for online articles using content and metadata features. It compares a linear baseline with regularized and nonlinear models.

## Method

- Load and explore the dataset (39,644 rows and 61 original columns in the notebook).
- Drop `url` and `shares` from the features, leaving 59 input columns.
- Transform the target with `log1p` (original skewness 33.96; transformed skewness 1.03).
- Split into 80% training and 20% testing, using random seed 14.
- Train Linear Regression, Ridge Regression and Random Forest.
- Evaluate on held-out data using RMSE and R² in log space; visualize back-transformed predictions and feature importance.

## Original notebook results

| Model | RMSE (log scale) | R² |
| --- | ---: | ---: |
| Linear Regression | 0.8720 | 0.1262 |
| Random Forest | 0.8499 | 0.1699 |
| Ridge Regression | Pending rerun | Pending rerun |

Random Forest performed better than the linear baseline in the original held-out evaluation. The Ridge evaluation has been corrected so the test set uses the training-fitted scaler, and its old scores have been removed. Rerun the revised notebook to produce updated Ridge metrics. The other values were retained from the original notebook, not newly computed.

## Reproduce the project

1. Install dependencies: `pip install -r requirements.txt`.
2. Download the CSV from the [UCI Online News Popularity dataset](https://doi.org/10.24432/C5NS3V) and put `OnlineNewsPopularity.csv` alongside the notebook.
3. Open `online_news_popularity.ipynb` in Jupyter or Google Colab and run cells from top to bottom.

The dataset is not bundled. Results can vary by library version. Random splitting is useful for an initial comparison; a time-based split would be a helpful next step for a realistic forecasting evaluation. Some metadata features may also depend on when they were calculated, so their suitability for prospective prediction should be checked.

**Dataset attribution:** Fernandes, K., Vinagre, P., Cortez, P., & Sernadela, P. (2015). *Online News Popularity* [Dataset]. UCI Machine Learning Repository. [DOI: 10.24432/C5NS3V](https://doi.org/10.24432/C5NS3V). CC BY 4.0.

## Tools

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Jupyter/Google Colab.
