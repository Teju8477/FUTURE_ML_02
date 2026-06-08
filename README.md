# Support Ticket Classification & Prioritization

## Project Overview

This project uses Natural Language Processing (NLP) and Machine Learning to automatically classify customer support tickets and predict their priority levels.

The system helps organizations reduce manual ticket sorting, improve response times, and streamline customer support operations.

## Problem Statement

Support teams receive a large number of customer tickets daily. Manually categorizing and prioritizing these tickets is time-consuming and can delay responses to critical issues.

This project aims to automate:
- Ticket Category Classification
- Priority Prediction

## Dataset

Customer Support Ticket Dataset

Features Used:
- Ticket Subject
- Ticket Description

Target Variables:
- Ticket Type
- Ticket Priority

Total Records: 8,469

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Seaborn

## Project Workflow

1. Data Collection
2. Data Cleaning
3. Text Preprocessing
4. TF-IDF Feature Extraction
5. Ticket Category Classification
6. Priority Prediction
7. Model Evaluation

## Text Preprocessing

The following preprocessing steps were applied:

- Lowercasing
- Stopword Removal
- Punctuation Removal
- Text Cleaning

Ticket Subject and Ticket Description were combined into a single text feature before processing.

## Feature Engineering

TF-IDF (Term Frequency-Inverse Document Frequency) was used to convert textual ticket data into numerical features suitable for machine learning models.

## Models Used

### Ticket Classification
- Logistic Regression
- Multinomial Naive Bayes

### Priority Prediction
- Logistic Regression

## Results

### Ticket Type Classification

Accuracy: 19.7%

### Priority Prediction

Accuracy: 26.4%

Evaluation Metrics:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Business Impact

This solution can help organizations:

- Automatically categorize support tickets
- Identify urgent issues faster
- Reduce manual workload
- Improve customer response times
- Increase operational efficiency

## Future Improvements

- Use advanced NLP models such as BERT
- Apply hyperparameter tuning
- Incorporate additional ticket metadata
- Improve performance with larger and more diverse datasets

## Conclusion

This project demonstrates an end-to-end NLP workflow for support ticket classification and prioritization using TF-IDF and machine learning techniques. The solution showcases how AI can assist support teams in handling customer issues more efficiently.