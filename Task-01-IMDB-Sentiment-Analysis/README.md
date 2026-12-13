# IMDB Movie Reviews Sentiment Analysis

## Project Overview
This project uses Machine Learning to classify IMDB movie reviews as Positive or Negative.

It was developed as part of my Machine Learning internship.

## Dataset
- Dataset: IMDB Dataset of 50K Movie Reviews
- Total Reviews: 50,000
- Classes: Positive and Negative

## Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## Methodology
1. Data loading and exploration.
2. Text cleaning and preprocessing.
3. Sentiment label encoding.
4. Train-test split (80% training, 20% testing).
5. Text feature extraction using CountVectorizer.
6. Model training using Logistic Regression.
7. Model evaluation and custom predictions.

## Model Performance
- Model: Logistic Regression
- Feature Extraction: CountVectorizer
- Maximum Features: 10,000
- Training Samples: 40,000
- Testing Samples: 10,000
- Test Accuracy: **88.12%**

## Custom Predictions
The model correctly classified 4 out of 5 custom reviews.

One incorrect prediction occurred with the sentence:
"The movie was not bad at all."

This highlights a limitation in understanding negation and context.

## Conclusion
This project provided practical experience in text preprocessing, feature extraction, and machine learning classification using Python and Scikit-learn.
