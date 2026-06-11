# Phishing Website Detection using Decision Tree

## Project Overview

Phishing websites are fraudulent websites designed to steal sensitive information such as usernames, passwords, banking credentials, and personal data by impersonating legitimate websites. Detecting phishing websites is a critical cybersecurity challenge.

This project develops a Machine Learning-based phishing website detection system using a Decision Tree Classifier. The model analyzes various website and URL characteristics to classify websites as either legitimate or phishing.

---

## Problem Statement

Cybercriminals create fake websites that closely resemble trusted websites to deceive users into revealing confidential information. Manual detection is often difficult for users, leading to financial and data security risks.

The objective of this project is to build a machine learning model capable of automatically identifying phishing websites based on website-related features.

---

## Dataset

The project uses the Phishing Website Dataset containing over 11,000 website samples and 30 website security-related features.

### Dataset Features

Some important features include:

* SSLfinal_State
* URL_of_Anchor
* Prefix_Suffix
* web_traffic
* having_Sub_Domain
* age_of_domain
* Google_Index
* DNSRecord
* Page_Rank
* URL Length
* HTTPS Token
* Statistical Report

### Target Variable

* **1** → Legitimate Website
* **-1** → Phishing Website

---

## Project Workflow

1. Data Collection
2. Data Loading
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Feature Selection
6. Train-Test Split
7. Decision Tree Model Training
8. Model Evaluation
9. Feature Importance Analysis
10. Decision Tree Visualization
11. Model Saving
12. Future Deployment

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

---

## Exploratory Data Analysis

Several visualizations were created to understand the dataset:

* Target Distribution Analysis
* Correlation Heatmap
* Feature Correlation with Target
* Feature Importance Visualization
* Decision Tree Visualization

### Key Findings

The most influential indicators of website legitimacy were:

1. SSLfinal_State
2. URL_of_Anchor
3. Prefix_Suffix
4. web_traffic
5. having_Sub_Domain

These features significantly contributed to the model's decision-making process.

---

## Machine Learning Model

### Algorithm

Decision Tree Classifier

### Parameters

* random_state = 42
* max_depth = 5

---

## Model Performance

### Accuracy

92.49%

### Confusion Matrix

| Actual     | Predicted Phishing | Predicted Legitimate |
| ---------- | ------------------ | -------------------- |
| Phishing   | 820                | 136                  |
| Legitimate | 30                 | 1225                 |

### Classification Report

#### Phishing Websites (-1)

* Precision: 96%
* Recall: 86%
* F1-Score: 91%

#### Legitimate Websites (1)

* Precision: 90%
* Recall: 98%
* F1-Score: 94%

---

## Results

The Decision Tree model successfully classified phishing and legitimate websites with an accuracy of 92.49%.

The model demonstrated strong predictive performance and was particularly effective in identifying legitimate websites while maintaining high phishing detection capability.

---

## Project Structure

```text
Phishing_Website_Detection/
│
├── data/
│   └── phishing.csv
│
├── notebooks/
│   └── phishing_detection.ipynb
│
├── models/
│   └── decision_tree_model.pkl
│
├── images/
│   ├── confusion_matrix.png
│   ├── feature_importance.png
│   └── decision_tree.png
│
├── README.md
│
└── requirements.txt
```

## Installation

Clone the repository:

```bash
git clone <repository-url>
```

Move into the project directory:

```bash
cd Phishing_Website_Detection
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

---

## Future Improvements

* Random Forest Implementation
* XGBoost Implementation
* Hyperparameter Tuning
* Flask Web Application
* Real-Time URL Analysis
* Browser Extension Integration
* Cloud Deployment

---

## Learning Outcomes

This project provided practical experience in:

* Data Preprocessing
* Exploratory Data Analysis
* Decision Tree Classification
* Model Evaluation
* Cybersecurity Analytics
* Machine Learning Workflow
* Feature Importance Interpretation

---

## Author

Murshida Jabeen P K

Aspiring Data Analyst | Machine Learning Enthusiast | Cybersecurity Analytics
