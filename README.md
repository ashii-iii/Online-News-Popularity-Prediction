# Online News Popularity Prediction

The aim of this project was to predict how many social media shares an online news article would receive, based on its content and metadata.

I used the UCI Online News Popularity dataset and compared three regression models. I wanted to see whether a model that could capture nonlinear relationships would perform better than a simple linear baseline.

## Dataset

The CSV in my original notebook contained 39,644 articles and 61 columns. The columns include information such as title length, content length, number of keywords, sentiment and other article statistics.

I dropped the URL and the target column (`shares`) from the input features, leaving 59 features.

## Approach

### Data preprocessing

The number of shares was highly right-skewed, since most articles had relatively few shares while a few received a lot of attention. Applying `log1p` helped reduce the skew.

| Target | Skewness |
| --- | ---: |
| Original number of shares | 33.96 |
| Log-transformed shares | 1.03 |

I used an 80:20 train/test split with random state 14. Scaling was only needed for the Ridge model, and the scaler is fitted on the training data before transforming the test set.

### Models

- **Linear Regression:** A simple baseline to check how much of the target variance could be explained by linear relationships.
- **Ridge Regression:** A regularized version of Linear Regression, using alpha = 0.1.
- **Random Forest:** A model made up of multiple decision trees, using 203 estimators in the original notebook. I used it to capture relationships that a linear model might miss.

I compared the models using RMSE and R² on the held-out test set. Since I trained on log-transformed shares, the metrics below are measured in log space.

## Results

| Model | RMSE (log scale) | R² |
| --- | ---: | ---: |
| Linear Regression | 0.8720 | 0.1262 |
| Random Forest | 0.8499 | 0.1699 |
| Ridge Regression | Rerun needed | Rerun needed |

Random Forest performed better than the linear baseline in my original run, although the modest R² shows that a lot of the variation in article popularity is still unexplained.

The original Ridge implementation fitted the test scaler separately. I corrected the preprocessing so it uses the training-fitted scaler. I have removed the old Ridge values until that corrected section is rerun. The other results are retained from my original run.

### Actual vs. predicted shares

I converted both the predictions and test targets back to the original shares scale using `expm1` to see how closely the model's predictions matched actual popularity.

![Random Forest actual vs. predicted shares](figures/actual-vs-predicted.png)

This plot comes from the original notebook. The red line represents perfect predictions; points further from the line represent larger errors.

### Feature importance

The Random Forest importance estimates showed that keyword-performance features and self-referenced article shares were among the important inputs. Feature importance shows which features the model used, not that those features necessarily cause more shares.

## What I'd improve

I'd like to test a chronological split to see how well the model works on newer articles, and check that all features would actually be available when making a prediction. I also want to finish the corrected Ridge evaluation before comparing all three models.

## How to run

1. Download the CSV from the [UCI Online News Popularity dataset](https://doi.org/10.24432/C5NS3V) and save it as `OnlineNewsPopularity.csv` beside the notebook.
2. Install the packages:

   ```bash
   pip install -r requirements.txt
   ```

3. Open [online_news_popularity.ipynb](online_news_popularity.ipynb) in Jupyter or Google Colab and run the cells from top to bottom.

The dataset itself is not included in this repository.

**Libraries:** Python, Pandas, NumPy, Scikit-learn and Matplotlib.

**Dataset:** Fernandes, K., Vinagre, P., Cortez, P., & Sernadela, P. (2015). Online News Popularity [Dataset]. UCI Machine Learning Repository. [DOI: 10.24432/C5NS3V](https://doi.org/10.24432/C5NS3V). CC BY 4.0.
