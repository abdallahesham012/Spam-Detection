# Spam Detection using Machine Learning

This notebook implements a **spam detection system** using **machine learning and natural language processing (NLP)** techniques.  
The goal is to classify text messages as **Spam** or **Ham (Not Spam)**.

---

## Project Description

Spam detection is a classic **binary text classification** problem.  
In this project, text data is preprocessed, transformed into numerical features, and used to train a machine learning classifier capable of distinguishing spam messages from legitimate ones.

---

## Workflow Overview

1. **Data Loading**
   - Load labeled text message dataset

2. **Text Preprocessing**
   - Lowercasing
   - Removing punctuation and stopwords
   - Tokenization

3. **Feature Extraction**
   - Bag of Words / TF-IDF vectorization

4. **Model Training**
   - Train a machine learning classifier

5. **Evaluation**
   - Measure model performance using accuracy and classification metrics

---

## Technologies Used

- **Python**
- **scikit-learn**
- **Pandas**
- **NumPy**
- **NLTK**
- **Matplotlib**
- **Jupyter Notebook**

---

## Notebook Content

- Text preprocessing pipeline
- Feature vectorization
- Model training and evaluation
- Performance metrics visualization

---
   ```bash
   pip install numpy pandas scikit-learn nltk matplotlib
