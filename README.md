# 📧 SMS Spam Detection System

A complete machine learning and deep learning project for detecting spam messages in SMS texts using multiple classification models, advanced text preprocessing, feature engineering, and evaluation techniques.

This project was developed as a bachelor's diploma thesis and includes:
- Exploratory Data Analysis (EDA)
- NLP preprocessing pipeline
- Classical machine learning models
- Deep learning with Bidirectional LSTM
- Hyperparameter tuning
- Model evaluation and visualization
- Interactive prediction function

---

# 🚀 Features

- SMS spam classification using 5 different models
- Advanced preprocessing with:
  - Tokenization
  - Stopword removal
  - POS tagging
  - Lemmatization
- TF-IDF vectorization with unigrams and bigrams
- Handcrafted numerical text features
- Bidirectional LSTM neural network
- GridSearchCV hyperparameter optimization
- Rich visualizations and error analysis
- Interactive spam prediction function

---

# 🧠 Models Used

## Classical Machine Learning Models
- Multinomial Naive Bayes
- Logistic Regression
- Linear SVM
- Random Forest

## Deep Learning Model
- Bidirectional LSTM (TensorFlow / Keras)

---

# 📂 Dataset

The project uses the **UCI SMS Spam Collection Dataset**.

Dataset source:
https://archive.ics.uci.edu/ml/datasets/sms+spam+collection

The dataset contains:
- 5,574 SMS messages
- Two classes:
  - Ham (non-spam)
  - Spam

---

# 🔧 Technologies & Libraries

## Python Libraries
- pandas
- numpy
- matplotlib
- seaborn
- nltk
- scikit-learn
- tensorflow / keras
- wordcloud

---

# ⚙️ Installation

## 1. Clone the repository

```bash
git clone https://github.com/your-username/sms-spam-detection.git
cd sms-spam-detection
```

## 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn nltk scikit-learn tensorflow wordcloud
```

## 3. Download NLTK resources

```python
import nltk

nltk.download('punkt')
nltk.download('stopwords')
nltk.download('wordnet')
nltk.download('averaged_perceptron_tagger')
```

---

# ▶️ Running the Project

Open the notebook:

```bash
jupyter notebook sms_spam_detection_system.ipynb
```

Run all notebook cells sequentially.

---

# 🧹 Text Preprocessing Pipeline

The preprocessing pipeline includes:

1. Lowercasing
2. Removing URLs
3. Removing punctuation
4. Tokenization
5. Stopword removal
6. POS tagging
7. Lemmatization

---

# 🏗️ Feature Engineering

## Classical Models
- TF-IDF vectorization
- Unigrams + bigrams
- Handcrafted statistical features

## LSTM Model
- Token sequences
- Padding
- Vocabulary limitation
- Embedding layer

---

# 📊 Evaluation Metrics

Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Additional analysis includes:
- Training curves
- Probability distributions
- Error analysis

---

# 🔍 Interactive Prediction

The notebook includes a reusable function:

```python
predict_message("Congratulations! You won a free iPhone.")
```

Example output:
- Spam / Not Spam prediction
- Probability score

---

# 📈 Visualizations Included

- Class distribution
- Word frequency analysis
- Word clouds
- Confusion matrices
- Training curves
- Model comparison charts
- Probability distributions

---

# 📌 Project Structure

```text
sms_spam_detection_system.ipynb   # Main notebook
README.md                         # Project documentation
```

---

# 🎯 Project Goals

- Compare classical ML and deep learning approaches
- Improve spam detection accuracy
- Reduce false positives
- Build a complete NLP classification pipeline

---

# 📚 Academic Context

This project was created as part of a bachelor's diploma thesis focused on spam detection in electronic messages using machine learning methods.

---

# 📜 License

This project is intended for educational and research purposes.
