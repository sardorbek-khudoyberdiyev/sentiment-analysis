# Sentiment Analysis

## Project Goal

The goal of this project is to build a machine learning model that classifies IMDB movie reviews as positive or negative.

This is a Natural Language Processing project because the input data is human language.

## Dataset

This project uses the IMDB movie review dataset.

The dataset contains:

```text
50,000 rows
2 columns
```

Columns:

```text
review
sentiment
```

The target column is:

```text
sentiment
```

Target values:

```text
positive
negative
```

## Project Workflow

This project follows a beginner NLP machine learning workflow:

1. Load the dataset
2. Explore the data
3. Check missing values
4. Analyze target distribution
5. Clean text data
6. Encode target labels
7. Convert text into numeric features with TF-IDF
8. Split data into training and testing sets
9. Train Logistic Regression
10. Train Naive Bayes
11. Evaluate both models
12. Compare model performance
13. Write final findings

## Text Cleaning

The review text was cleaned before model training.

Cleaning steps:

- Converted text to lowercase
- Removed HTML tags
- Removed punctuation and special characters
- Removed extra spaces

Example:

```text
Original:
<br /> This Movie was AMAZING!!!

Cleaned:
this movie was amazing
```

## Target Encoding

The target column `sentiment` was converted into numeric format:

```text
negative = 0
positive = 1
```

Machine learning models need numeric labels, so this conversion was required before training.

## Feature Extraction with TF-IDF

Raw text cannot be used directly by traditional machine learning models, so the cleaned reviews were converted into numeric features using TF-IDF.

TF-IDF means Term Frequency-Inverse Document Frequency.

It gives importance scores to words based on how useful they are in the dataset.

The TF-IDF vectorizer used:

```text
max_features = 5000
stop_words = english
```

This means the model used the top 5,000 word features and removed common English stop words.

## Models Used

Two models were trained and compared:

1. Logistic Regression
2. Multinomial Naive Bayes

## Model Results

| Model | Accuracy | F1-score |
|---|---:|---:|
| Logistic Regression | 0.8865 | 0.89 |
| Naive Bayes | 0.8512 | 0.85 |

## Best Model

The best model in this project was:

```text
Logistic Regression
```

It achieved the highest accuracy and F1-score.

## Key Findings

- The dataset contains 50,000 IMDB movie reviews.
- The dataset is balanced, with positive and negative reviews appearing in equal amounts.
- Text cleaning was necessary before feature extraction.
- TF-IDF successfully converted movie reviews into numeric features.
- Logistic Regression achieved about 88.65% accuracy.
- Naive Bayes achieved about 85.12% accuracy.
- Logistic Regression performed better overall.
- Both models performed well on positive and negative reviews.

## Project Structure

```text
sentiment-analysis/
├── data/
│   ├── raw/
│   │   └── IMDB Dataset.csv
│   └── processed/
├── notebooks/
│   └── model.ipynb
├── models/
│   └── .gitkeep
├── src/
│   └── .gitkeep
├── README.md
└── requirements.txt
```

## Tools Used

- Python
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- Jupyter Notebook
- Git and GitHub

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/sardorbek-khudoyberdiyev/sentiment-analysis.git
cd sentiment-analysis
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Open Jupyter Notebook

```bash
jupyter notebook
```

Then open:

```text
notebooks/model.ipynb
```

## What I Learned

In this project, I practiced:

- working with text data
- cleaning raw movie reviews
- removing HTML tags and punctuation
- encoding sentiment labels
- converting text into numeric features using TF-IDF
- training text classification models
- evaluating models with accuracy, confusion matrix, precision, recall, and F1-score
- comparing Logistic Regression and Naive Bayes
- building a beginner NLP project

## Next Improvements

Possible future improvements:

- Save the best model using `joblib`
- Create a prediction script
- Build a Streamlit sentiment analysis app
- Try different TF-IDF settings
- Try n-grams
- Try more advanced NLP models
- Deploy the sentiment analysis app online

