# My First Responsible NLP Project – IMDB Sentiment Analysis

This repository contains my first self‑taught Natural Language Processing (NLP) project: a classic sentiment classifier trained on the **IMDB Dataset of 50K Movie Reviews**. The goal is to build a clear, end‑to‑end baseline using TF‑IDF features and logistic regression and to use it as a starting point for thinking about more responsible and explainable NLP.

## Data

This project uses the **IMDB Dataset of 50K Movie Reviews**, a publicly available sentiment dataset hosted on Kaggle. 
The CSV file (`IMDB_Dataset.csv`) is not included in this repository so that the repo stays lightweight.

To reproduce the results:

1. Download the dataset from Kaggle (IMDB Dataset of 50K Movie Reviews).  
2. Place `IMDB_Dataset.csv` in the same directory.
3. Run the notebook cells in order.

The dataset contains 50,000 movie reviews, evenly split between positive and negative labels, which makes it well suited for training and evaluating a binary sentiment classifier.

## What this project does

I have done the following: 

- Loaded and explored the 50,000 labelled reviews to understand the columns and class balance.
- Designed a simple text‑cleaning function to normalise the reviews (lowercasing, removing HTML, stripping punctuation and extra spaces) and created a clean_review column.
- Split the data into training and test sets and converted the cleaned text into TF‑IDF features with a controlled vocabulary size.
- Trained a logistic regression classifier on these features and evaluated it with a classification report on the held‑out test set, achieving around 90% accuracy.
- Implemented a small predict_sentiment(text) helper so any new review string could be passed to the model and classified as "positive" or "negative".

As my first self‑directed NLP project, this work has helped me practise structuring a small but complete experiment, writing readable code and comments and seeing how classic NLP methods can act as a baseline for future more responsible and explainable models.
