# 📊 Twitter Sentiment Analysis

**Oasis Infobyte Internship – Data Analytics Track | Level 1 | Task 4**

## 📌 Project Overview

This project focuses on analyzing Twitter data and classifying tweets into three sentiment categories: **Positive, Negative, and Neutral** using Natural Language Processing (NLP) and Machine Learning techniques.

The objective is to understand public opinions and demonstrate how machine learning can automatically identify sentiment in textual data.

## 🎯 Objectives

- Analyze and understand Twitter text data.
- Clean and preprocess raw textual data.
- Convert text into numerical features using TF-IDF.
- Build and train machine learning classification models.
- Evaluate model performance using standard classification metrics.
- Visualize sentiment distribution and frequently occurring words.
- Analyze incorrectly classified tweets.

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas & NumPy | Data manipulation and analysis |
| NLTK | Text preprocessing and tokenization |
| Scikit-learn | Feature extraction and machine learning |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| WordCloud | Visualizing frequent words |
| Jupyter Notebook | Development environment |

## 📂 Dataset

The project uses the **Twitter Entity Sentiment Analysis** dataset.

Dataset source: [Kaggle – Twitter Entity Sentiment Analysis](https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis)

The dataset contains tweet text and sentiment labels. For this project, the data was filtered to retain three sentiment categories:

- Positive
- Negative
- Neutral

The Irrelevant category was excluded from the classification task.

## ⚙️ Project Workflow

### 1. Data Loading and Exploration
- Loaded the Twitter training dataset using Pandas.
- Inspected dataset dimensions, columns, and missing values.
- Examined the distribution of sentiment classes.

### 2. Data Cleaning and Preprocessing
- Removed missing and empty text records.
- Converted text to lowercase.
- Removed URLs and punctuation.
- Tokenized text using NLTK.
- Removed stopwords while preserving important negative words such as "not" and "no".
- Removed unwanted tokens and created a cleaned text column.

### 3. Exploratory Data Analysis
- Visualized sentiment distribution using a bar chart.
- Generated separate WordCloud visualizations for Positive, Negative, and Neutral tweets.
- Identified frequently occurring words in each sentiment category.

### 4. Feature Extraction – TF-IDF

Used **TfidfVectorizer** to convert text into numerical feature vectors.

Configuration:
- Maximum features: 30,000
- N-gram range: (1, 2)
- Minimum document frequency: 2
- Maximum document frequency: 0.95

TF-IDF helps represent the importance of words based on their frequency within documents and across the dataset.

### 5. Model Training

The dataset was divided into:
- Training set: 80%
- Testing set: 20%

Two machine learning classifiers were implemented:

1. **Multinomial Naive Bayes**
2. **Logistic Regression**

### 6. Model Evaluation

Both models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## 📈 Model Performance

| Model | Accuracy |
|---|---:|
| Multinomial Naive Bayes | 79.35% |
| Logistic Regression | 84.69% |

**Best Performing Model: Logistic Regression**

Logistic Regression achieved an accuracy of 84.69%, outperforming Multinomial Naive Bayes on this test dataset.

## 🔍 Error Analysis

The Logistic Regression model incorrectly classified **1,867 tweets out of 12,197 test samples**.

Misclassification patterns included:
- Ambiguous or short text.
- Sarcasm and mixed sentiment.
- Context-dependent expressions.
- Slang and domain-specific vocabulary.
- Possible inconsistencies in dataset labels.

This analysis highlights some of the challenges involved in automatically understanding human language.

## 💡 Key Learnings

- Understanding real-world text preprocessing techniques.
- Applying NLP concepts using NLTK.
- Converting textual data into numerical representations with TF-IDF.
- Training and comparing machine learning classification models.
- Evaluating classification performance using multiple metrics.
- Interpreting confusion matrices and analyzing model errors.
- Communicating findings through visualizations.

## 🌍 Real-World Applications

Sentiment analysis can be useful for:
- Customer feedback analysis.
- Social media monitoring.
- Product and service review analysis.
- Brand reputation monitoring.
- Understanding public opinion.

## 🚀 Future Improvements

- Experiment with advanced NLP techniques.
- Explore additional machine learning models.
- Improve handling of sarcasm, emojis, and contextual expressions.
- Perform hyperparameter tuning.
- Experiment with deep learning models such as LSTM.

## 📁 Project Structure

```text
OIBSIP/
│
└── DataAnalytics-L1-SentimentAnalysis/
    │
    ├── README.md
    │
    ├── RahulJaiswal_Task4.ipynb
    │
    ├── twitter_training.csv
    │
    └── Screenshots/
        └── README.md
            ├── Sentiment Distribution Chart
            ├── Positive WordCloud
            ├── Negative WordCloud
            ├── Neutral WordCloud
            ├── Naive Bayes Confusion Matrix
            └── Logistic Regression Confusion Matrix
```



## 👨‍💻 Author

**Rahul Jaiswal**

Data Analytics Intern – Oasis Infobyte

GitHub: [15rahul10](https://github.com/15rahul10)

**Repository:** [OIBSIP](https://github.com/15rahul10/OIBSIP)

---

