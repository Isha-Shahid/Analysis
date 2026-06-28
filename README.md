# 📊 Employee Sentiment Analysis

## 📌 Project Overview

This project analyzes employee email messages to evaluate sentiment and engagement using Natural Language Processing (NLP). The goal is to classify messages into Positive, Negative, and Neutral categories and derive insights such as employee rankings, sentiment trends, and potential flight risks.

---

## 🎯 Objectives

* Perform sentiment labeling on email messages
* Conduct Exploratory Data Analysis (EDA)
* Calculate monthly sentiment scores per employee
* Rank employees based on sentiment
* Identify flight risk employees
* Build a linear regression model for sentiment trends

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* TextBlob
* Scikit-learn

---

## 📂 Project Structure

```
project/
│── analysis.ipynb
│── README.md
│── report.docx
│── data/
│── visualizations/
```

---

## ⚙️ Setup Instructions

1. Clone the repository:

```
git clone <your-repo-link>
cd project
```

2. Install required libraries:

```
pip install pandas numpy matplotlib textblob scikit-learn
```

3. Run the notebook:

```
jupyter notebook analysis.ipynb
```

---

## 🚀 Methodology

### 1. Sentiment Labeling

Used TextBlob to classify email messages into:

* Positive
* Negative
* Neutral

---

### 2. Exploratory Data Analysis (EDA)

* Analyzed dataset structure
* Visualized sentiment distribution
* Observed trends over time

---

### 3. Monthly Sentiment Score

* Positive = +1
* Negative = -1
* Neutral = 0
* Aggregated scores per employee per month

---

### 4. Employee Ranking

* Top 3 positive employees per month
* Top 3 negative employees per month

---

### 5. Flight Risk Detection

* Employees with 4 or more negative emails within 30 days
* Identified using rolling window analysis

---

### 6. Predictive Modeling

* Built Linear Regression model
* Predicted sentiment trends over time

---

## 📊 Key Insights

* Most emails are neutral in tone
* Negative sentiment highlights potential issues
* Positive sentiment indicates engagement
* Some employees show repeated negative patterns (flight risk)

---

## 📈 Future Improvements

* Use advanced models like VADER or BERT
* Improve feature engineering
* Build classification models for higher accuracy

---

## ✅ Conclusion

This project demonstrates how NLP techniques can be applied to analyze employee communication, identify sentiment trends, and support decision-making in organizations.

---

## 👤 Author

**[Your Full Name]**
