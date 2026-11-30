# Predicting Movie Gross from Social Media and Movie Features

Can social media engagement predict a movie's box-office gross? This project compares Linear Regression and a Random Forest Regressor on 231 movies from 2014–2015, using social media signals (views, likes, dislikes, comments, aggregate followers, sentiment) plus movie features (budget, screens, ratings, genre, sequel) to predict `Gross` in US dollars.

## Results

| Model | MAE ($) | RMSE ($) | R² |
| --- | --- | --- | --- |
| Linear Regression | 43,235,848.68 | 81,787,751.17 | -0.2732 |
| **Random Forest Regressor** | **23,784,636.86** | **35,045,411.80** | **0.7662** |

Linear Regression's negative R² means it does worse than predicting the mean gross for every movie — the relationship is not linear. The Random Forest explains about 77% of the variance in the test set (80/20 split, `random_state=42`).

### What drives the predictions?

Feature importances from the Random Forest:

| Feature | Importance |
| --- | --- |
| Screens | 0.6746 |
| Budget | 0.0615 |
| Likes | 0.0518 |
| Ratings | 0.0482 |
| Aggregate Followers | 0.0469 |
| Dislikes | 0.0288 |
| Sentiment | 0.0267 |
| Views | 0.0238 |
| Comments | 0.0190 |
| Sequel | 0.0120 |
| Genre | 0.0068 |

Screens — how widely a movie opened — dominates. Social media signals matter, but they are secondary to distribution scale. Note that screens and budget partly reflect a studio's expectations for a film, so this is a predictive signal, not proof that opening wider *causes* higher gross.

## Files

- `social_media_analysis.ipynb` — the full analysis, executed end to end
- `data/social_media2.xlsx` — the dataset (231 movies, 2014–2015)
- `requirements.txt` — Python dependencies

## How to run

```bash
pip install -r requirements.txt
jupyter notebook social_media_analysis.ipynb
```

## Method notes

- Missing values are filled with the training-set mean; features are standardised. The train-test split happens **before** imputation and scaling, so no test information leaks into preprocessing.
- `Genre` is stored as a numeric code in the source file (no codebook was supplied), and `Sequel` is the sequel number (1 = first film).
- No hyperparameter tuning or cross-validation was done — a single 80/20 split was used.

## Limitations and next steps

- Only 231 movies from 2014–2015, so results may not generalise to other years or markets.
- No genre codebook, so genre effects cannot be interpreted.
- Next steps: cross-validation, Random Forest tuning (trees, depth, min samples), trying gradient boosting, and testing whether social media features alone predict gross without screens and budget.
