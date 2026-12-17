# 📩 SMS Spam Detection

## 📌 Project Overview

SMS Spam Detection is a Machine Learning-based project that classifies SMS messages as either **Spam** or **Ham (Not Spam)**.

This project uses Natural Language Processing (NLP) techniques and machine learning algorithms to analyze text messages and identify unwanted or fraudulent messages.

## 🎯 Objectives

- To identify and classify spam and legitimate SMS messages.
- To apply Natural Language Processing (NLP) techniques.
- To clean and preprocess SMS text data.
- To convert text messages into numerical features.
- To train a machine learning model for spam classification.
- To evaluate the performance of the trained model.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📂 Project Structure

SMS-Spam-Detection/
│
├── dataset/
│   └── spam.csv
│
├── SMS_Spam_Detection.ipynb
│
├── requirements.txt
│
└── README.md

## 📊 Dataset

The project uses the SMS Spam Collection Dataset.

The dataset contains SMS messages classified into two categories:

- **Ham:** Legitimate messages that are not spam.
- **Spam:** Unwanted promotional or fraudulent messages.

### Dataset Columns

| Column | Description |
|--------|-------------|
| label | Category of the message (Spam/Ham) |
| message | Actual SMS text |

## ⚙️ Project Workflow

### 1. Data Collection
Collect the SMS Spam Collection dataset containing spam and legitimate messages.

### 2. Data Preprocessing
- Remove unnecessary columns.
- Handle missing values.
- Remove duplicate records.
- Convert text into lowercase.
- Remove punctuation and special characters.
- Perform tokenization.
- Remove stop words.
- Apply stemming where required.

### 3. Exploratory Data Analysis (EDA)
Analyze the dataset to understand:
- Spam and Ham message distribution.
- Common words in spam messages.
- Common words in ham messages.
- Patterns in SMS messages.

### 4. Feature Extraction
Convert text messages into numerical representations using:
- CountVectorizer
- TF-IDF Vectorizer

### 5. Model Training
Train machine learning classification algorithms such as:
- Naive Bayes
- Multinomial Naive Bayes
- Logistic Regression
- Support Vector Machine (SVM)

### 6. Model Evaluation
Evaluate the trained model using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

### 7. Prediction
Provide an SMS message as input and classify it as Spam or Ham.

## 🔍 How It Works

1. User enters an SMS message.
2. The message undergoes text preprocessing.
3. The processed text is converted into numerical features.
4. The trained machine learning model analyzes the features.
5. The model predicts whether the message is Spam or Ham.
6. The prediction is displayed.

## 🚀 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/SMS-Spam-Detection.git
