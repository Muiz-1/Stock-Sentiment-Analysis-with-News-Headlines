# Stock-Sentiment-Analysis-with-News-Headlines
This project predicts stock market movements (Up or Down) by analyzing the sentiment of daily news headlines. It leverages Natural Language Processing (NLP) techniques and a Random Forest Classifier to build a robust predictive model.

Key Features
Sentiment Analysis: Determines market sentiment from financial news headlines.

NLP Pipeline: Includes text preprocessing, cleaning, and feature extraction.

Machine Learning Model: Uses a RandomForestClassifier for high-accuracy predictions.

Feature Extraction: Implements a Bag-of-Words approach with CountVectorizer using bi-grams for better contextual understanding.

Performance Evaluation: Assesses the model using a confusion matrix, accuracy score, and a detailed classification report.

Dataset
The dataset consists of historical news headlines from 2000 to 2016. For each day, there are 25 top news headlines and a corresponding label:

1: The stock market went up.

0: The stock market stayed the same or went down.

The data is split into:

Training Set: Data from 2000-01-01 to 2014-12-31.

Testing Set: Data from 2015-01-01 to 2016-12-31.

Project Workflow
Data Loading: The dataset is loaded using Pandas.

Data Splitting: The data is divided into training and testing sets based on the date.

Text Preprocessing:

All news headlines for a given day are combined into a single document.

Punctuation is removed, and all text is converted to lowercase to ensure consistency.

Feature Extraction (Bag of Words):

The preprocessed text data is converted into a numerical format using CountVectorizer.

ngram_range=(2,2) is used to create bi-grams (pairs of adjacent words), which helps capture more context than single words alone.

Model Training:

A RandomForestClassifier with 200 estimators and the 'entropy' criterion is trained on the vectorized training data.

Prediction & Evaluation:

The trained model is used to make predictions on the unseen test data.

The model's performance is evaluated using standard classification metrics.

📊 Results
The model achieves a high accuracy in predicting stock market movements. Here are the evaluation metrics on the test set:

Accuracy Score: 84.13%

Confusion Matrix:

[[139  47]
 [ 13 179]]
True Positives (TP): 179 (Correctly predicted market went up)

True Negatives (TN): 139 (Correctly predicted market went down/stayed same)

False Positives (FP): 47 (Incorrectly predicted market went up)

False Negatives (FN): 13 (Incorrectly predicted market went down/stayed same)

Classification Report:

              precision    recall  f1-score   support

           0       0.91      0.75      0.82       186
           1       0.79      0.93      0.86       192

   micro avg       0.84      0.84      0.84       378
   macro avg       0.85      0.84      0.84       378
weighted avg       0.85      0.84      0.84       378
The model shows strong performance, especially in recall for predicting positive market movement (Label 1), indicating it's very good at identifying days when the market will indeed go up.
