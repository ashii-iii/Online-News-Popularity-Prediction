# Online News Popularity Prediction

The aim of this project was to predict how many shares an online news article would receive, based on its content and metadata.

I worked with the UCI Online News Popularity dataset, which had 39,644 rows in my notebook. The target was highly skewed, so I used a log transformation to make it easier for the models to learn. After dropping the URL and shares columns, I had 59 input features.

## What I did

- Explored the data and applied `log1p` to the target.
- Split the data into 80% training and 20% testing.
- Trained Linear Regression, Ridge Regression and Random Forest models.
- Compared RMSE and R², then looked at feature importance and actual vs. predicted shares.

## Results

| Model | RMSE (log scale) | R² |
| --- | ---: | ---: |
| Linear Regression | 0.8720 | 0.1262 |
| Random Forest | 0.8499 | 0.1699 |
| Ridge Regression | Rerun needed | Rerun needed |

Random Forest gave better results than the linear baseline in my original run. I had originally scaled the test data separately for Ridge. This is now corrected so the scaler fits only on the training set. The old Ridge scores have been removed until that section is rerun.

The original Random Forest and Linear Regression results are shown above. A time-based split would be useful for a future experiment, since article popularity changes over time.

## How to run

1. Download [Online News Popularity](https://doi.org/10.24432/C5NS3V) from UCI and place `OnlineNewsPopularity.csv` in the notebook folder.
2. Install the libraries with `pip install -r requirements.txt`.
3. Open [online_news_popularity.ipynb](online_news_popularity.ipynb) in Jupyter or Colab and run the cells.

**Libraries:** Python, Pandas, NumPy, Scikit-learn and Matplotlib.

**Dataset:** Fernandes, K., Vinagre, P., Cortez, P., & Sernadela, P. (2015). Online News Popularity [Dataset]. UCI Machine Learning Repository. [DOI: 10.24432/C5NS3V](https://doi.org/10.24432/C5NS3V). CC BY 4.0.
