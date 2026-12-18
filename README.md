# 🐦 Twitter Sentiment Prediction Using Logistic Regression

## 📌 Project Overview

This project focuses on analyzing Twitter data and predicting the sentiment of tweets using Machine Learning and Natural Language Processing (NLP) techniques.

The model classifies tweets into four sentiment categories:

- 😊 Positive
- 😞 Negative
- 😐 Neutral
- 🔍 Irrelevant

The project implements **Logistic Regression** and **XGBoost** classifiers and compares their performance to identify the better-performing model.

## 🎯 Problem Statement

Social media platforms generate massive amounts of textual data every day. Understanding public opinions and customer emotions manually is time-consuming.

This project aims to automate sentiment classification by developing a Machine Learning model that can identify the sentiment expressed in tweets.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| NLP | NLTK, WordCloud |
| Feature Extraction | CountVectorizer, Bag of Words |
| Machine Learning | Scikit-learn |
| Classification Models | Logistic Regression, XGBoost |
| Development Environment | Jupyter Notebook |

## 📂 Project Structure

```text
Twitter-Sentiment-Prediction/
│
├── Twitter/
│   └── Input/
│       ├── twitter_training.csv
│       └── twitter_validation.csv
│
├── Twitter Sentiment Prediction
│   using Logistic Regression.ipynb
│
└── README.md
```

## ⚙️ Project Workflow

### 1. Data Collection
- Load Twitter training and validation datasets.
- Assign appropriate column names.
- Explore the dataset structure and dimensions.

### 2. Exploratory Data Analysis (EDA)
- Analyze dataset information and data types.
- Identify missing and duplicate values.
- Examine sentiment distribution.
- Analyze tweet distribution across entities.
- Visualize sentiment patterns.

### 3. Data Preprocessing
- Convert tweets into lowercase.
- Remove unwanted special characters using Regular Expressions.
- Tokenize text using NLTK.
- Prepare text data for feature extraction.

### 4. Data Visualization
- Generate Word Clouds for each sentiment category.
- Visualize sentiment distribution.
- Analyze entity-wise tweet distribution.

### 5. Feature Extraction

Implemented Bag of Words (BoW) using Scikit-learn's `CountVectorizer`.

- Unigram feature extraction.
- N-gram feature extraction.
- N-gram range: (1, 4).
- Convert textual data into numerical feature vectors.

### 6. Model Training

Implemented and compared two classification algorithms:

**Logistic Regression**
- Baseline model using Unigram features.
- Improved model using N-gram features.
- Hyperparameter configuration using C, solver, and max_iter.

**XGBoost Classifier**
- Multi-class classification.
- Label encoding for target variables.
- Model training using extracted text features.

### 7. Model Evaluation

Evaluated model performance using:

- Accuracy Score
- Precision
- Recall
- F1-score
- Classification Report
- Confusion Matrix

## 📊 Model Performance Comparison

The following results were obtained from the notebook.

### Test Dataset Results

| Evaluation Metric | Logistic Regression | XGBoost |
|---|---:|---:|
| Accuracy | 90.08% | 84.88% |
| Weighted Precision | 90.26% | 85.14% |
| Weighted Recall | 90.08% | 84.88% |
| Macro F1-score | 89.88% | 84.46% |

### Validation Dataset Results

| Model | Validation Accuracy |
|---|---:|
| Logistic Regression | 98.60% |
| XGBoost | 95.80% |

**Best Performing Model:** Logistic Regression

Logistic Regression achieved better performance than XGBoost on the test dataset based on accuracy and macro F1-score.

*Note: Validation accuracy and test accuracy are measured on different datasets and should be interpreted separately.*

## 📈 Visualizations

The project includes the following visualizations:

1. Positive Sentiment Word Cloud.
2. Negative Sentiment Word Cloud.
3. Neutral Sentiment Word Cloud.
4. Irrelevant Sentiment Word Cloud.
5. Sentiment Distribution.
6. Entity-wise Tweet Distribution.
7. Logistic Regression and XGBoost Confusion Matrices.

## 🚀 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Twitter-Sentiment-Prediction.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Twitter-Sentiment-Prediction
```

### Step 3: Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn nltk wordcloud xgboost
```

### Step 4: Download NLTK Resources

```python
import nltk

nltk.download('stopwords')
nltk.download('punkt')
nltk.download('punkt_tab')
```

### Step 5: Prepare Dataset

Place the following CSV files inside `Twitter/Input/`:

- `twitter_training.csv`
- `twitter_validation.csv`

### Step 6: Run Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook:

`Twitter Sentiment Prediction using Logistic Regression.ipynb`

Run the cells sequentially.

## 🌍 Real-World Applications

- **Social Media Monitoring:** Understand public opinions and discussions.
- **Customer Feedback Analysis:** Identify customer satisfaction and dissatisfaction.
- **Brand Reputation Management:** Monitor public sentiment toward brands.
- **Product Review Analysis:** Analyze customer opinions about products.
- **Market Research:** Understand public reactions to products and services.
- **Business Intelligence:** Support data-driven business decisions.

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Exploratory Data Analysis (EDA).
- Natural Language Processing.
- Text Cleaning and Preprocessing.
- Tokenization and Stopword Removal.
- Bag of Words and N-gram Feature Extraction.
- Logistic Regression Classification.
- XGBoost Classification.
- Model Comparison and Evaluation.
- Data Visualization.

## 🔮 Future Enhancements

- Implement TF-IDF feature extraction.
- Experiment with advanced NLP techniques.
- Deploy the model using Flask or Streamlit.
- Develop a real-time sentiment prediction application.
- Explore advanced deep learning models for text classification.

## 👨‍💻 Author

**Karthikeyan S**

Machine Learning | Python | Data Analytics | NLP

## ⭐ Support

If you find this project useful, consider giving this repository a ⭐ on GitHub!

---

**Built with Python, Machine Learning, and Natural Language Processing.**
