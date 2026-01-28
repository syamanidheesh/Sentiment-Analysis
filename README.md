# Emotion Analysis using NLP

This project demonstrates emotion classification from text comments using Natural Language Processing (NLP) and Machine Learning techniques. The goal is to classify comments into emotions such as anger, fear, joy, etc., using Naive Bayes and Support Vector Machine (SVM) models.

## 📌 Project Overview

The workflow of this project includes the following steps:

### 1️⃣ Data Loading & Preprocessing
- Convert all text to lowercase
- Remove URLs, numbers, and special characters
- Tokenization
- Stopword removal
- Text cleaning and normalization

### 2️⃣ Feature Extraction
- TF-IDF Vectorization to transform text into numerical features suitable for machine learning

### 3️⃣ Model Training
- Multinomial Naive Bayes
- Linear Support Vector Machine (SVM)

### 4️⃣ Model Evaluation
- Model comparison using Accuracy and F1-score
- Selection of the best-performing model

## 📂 Dataset

The dataset `nlp_dataset.csv` contains the following columns:

| Column Name | Description |
|-------------|-------------|
| Comment | Textual user comment |
| Emotion | Associated emotion label |

### Sample Data:

| Comment | Emotion |
|---------|---------|
| i seriously hate one subject to death... | fear |
| im so full of life i feel appalled | anger |

## 🛠️ Technologies Used

- **Python 3**
- **pandas** – Data manipulation
- **nltk** – Natural Language Toolkit (tokenization, stopword removal)
- **scikit-learn** – Machine learning (TF-IDF, Naive Bayes, SVM, metrics)
- **Google Colab** – Execution environment

## 📊 Results

| Model | Accuracy | F1-score |
|-------|----------|----------|
| Naive Bayes | 90.82% | 0.908 |
| SVM | 95.29% | 0.953 |

## ✅ Conclusion

The Support Vector Machine (SVM) model outperformed Naive Bayes in terms of both accuracy and F1-score. Hence, SVM is recommended for emotion classification in this context.
