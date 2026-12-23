# CN7030 — Machine Learning on Big Data

This repository brings together the two coursework files supplied for the **Machine Learning on Big Data** module:

1. **Weekly practical portfolio** — practical work covering Weeks 3–10.
2. **Group coursework** — a PySpark multiclass sentiment-analysis project using Amazon Fine Food Reviews.

## Repository structure

```text
CN7030_Machine_Learning_on_Big_Data/
├── group_coursework/
│   └── amazon_fine_food_reviews_multiclass_sentiment.html
├── weekly_portfolio/
│   └── weekly_machine_learning_portfolio.pdf
├── README.md
└── .gitignore
```

## 1. Weekly practical portfolio

File: `weekly_portfolio/weekly_machine_learning_portfolio.pdf`

The supplied portfolio contains practical work on:

| Week | Topic |
|---|---|
| Week 3 | Linear Regression — House Price Prediction |
| Week 4 | Logistic Regression |
| Week 5 | Multiclass Classification |
| Week 6 | Clustering on Multiple Datasets |
| Week 7 | Naive Bayes Spam Classification |
| Week 8 | Manual Perceptron Spam Classification |
| Week 9 | Bitcoin Forecasting |
| Week 10 | IMDB Sentiment Analysis |

The portfolio PDF's cover page displays the module code **CN7023**. It is included here as the weekly portfolio that you confirmed belongs with this CN7030 repository. The original PDF has been preserved without changing its contents.

## 2. Group coursework — Amazon Fine Food Reviews

File: `group_coursework/amazon_fine_food_reviews_multiclass_sentiment.html`

The group project applies machine-learning methods to classify Amazon Fine Food Reviews into three sentiment classes:

- Negative: ratings 1–2
- Neutral: rating 3
- Positive: ratings 4–5

The submitted HTML includes work on:

- Loading and exploring the dataset with PySpark
- Missing-value and duplicate handling
- Text cleaning, tokenisation, stop-word removal and stemming
- Unigram and bigram features, HashingTF and IDF
- Feature assembly and class-imbalance handling
- Training and evaluating Logistic Regression, Multinomial Naive Bayes and Random Forest
- Hyperparameter tuning and model evaluation
- Confusion matrices and ethical considerations, including bias

### Reported model results

The following are the weighted evaluation results reported in the submitted coursework:

| Model | Accuracy | Weighted precision | Weighted recall | Weighted F1 |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.8367 | 0.8310 | 0.8367 | 0.8337 |
| Multinomial Naive Bayes | 0.8034 | 0.8151 | 0.8034 | 0.8089 |
| Random Forest | 0.7803 | 0.7530 | 0.7803 | 0.6840 |

These values are reproduced from the submitted coursework and are not independently re-evaluated here.

## Technologies and methods

- Python
- Apache Spark / PySpark
- Spark ML
- Natural Language Processing (NLP)
- TF-IDF and text feature engineering
- Classification and model evaluation

## Viewing the files

- Open the HTML group coursework in a web browser. Download the file first if GitHub does not render it as expected.
- Open the weekly portfolio PDF directly in GitHub or download it.

## Notes

This repository preserves the two supplied coursework artefacts. It does not claim that the original submitted files have been converted into standalone, reproducible source-code notebooks. Check the original coursework and your university's submission guidance before sharing publicly.
