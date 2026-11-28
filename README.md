# Fake-news-detection
Fake News Detection using linguistic and semantic features

Overview

Fake News Detection is a machine learning project designed to classify news articles as Fake or Real using Natural Language Processing (NLP) and machine learning techniques.

The project explores different approaches to text classification, including TF-IDF-based feature extraction, linguistic features, and semantic embeddings, to analyze and classify news content.

Objectives

Detect fake and real news articles using machine learning.

Apply NLP techniques for text preprocessing and feature extraction.

Explore the impact of linguistic features on classification performance.

Compare traditional text-based approaches with semantic embedding-based approaches.

Evaluate models using accuracy, precision, recall, and F1-score.

Models Implemented

1. TF-IDF Baseline Model

Uses Term Frequency–Inverse Document Frequency (TF-IDF) to convert news articles into numerical feature vectors and Logistic Regression to classify them as Fake or Real.

2. TF-IDF + Linguistic Features

Combines TF-IDF text features with linguistic characteristics such as:

Word count

Sentence count

Average word length

Average sentence length

Uppercase ratio

Number of exclamation marks

Number of question marks

Digit count

URL count

Text length

3. Semantic Embedding Model

Uses the pretrained all-MiniLM-L6-v2 Sentence Transformer to generate semantic representations of news articles, followed by Logistic Regression for classification.

Dataset

The project uses the ISOT Fake News Dataset, consisting of two files:

Fake.csv – Fake news articles

True.csv – Real news articles

The dataset is combined, preprocessed, and labeled for supervised machine learning.

Labels:

0 – Fake News

1 – Real News

Performance Results

The models were evaluated using a train-test split of 80:20.

Model

Accuracy

Macro F1-Score

TF-IDF Baseline

99.21%

99.20%

TF-IDF + Linguistic Features

99.09%

99.09%

Semantic Embeddings

94.87%

94.83%

The TF-IDF baseline achieved the highest performance among the three experimental approaches on the test dataset.

Technologies Used

Python

Pandas

NumPy

Scikit-learn

NLTK

Sentence Transformers

Matplotlib

Streamlit

Joblib
