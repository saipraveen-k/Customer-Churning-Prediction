

# Customer Churning Prediction

![Demo](docs/demo.gif)

A comprehensive machine learning project that predicts customer churn for a bank using various classification algorithms, clustering techniques, and advanced hyperparameter optimization methods.

## 📊 Dataset Overview

The project uses the "Churn Modeling" dataset containing **10,000 customer records** with **14 features**:

### Features Description
- **RowNumber**: Row index (removed during preprocessing)
- **CustomerId**: Unique customer identifier (removed during preprocessing)
- **Surname**: Customer surname (removed during preprocessing)
- **CreditScore**: Customer's credit score (350-850)
- **Geography**: Customer's country (France, Spain, Germany) - Label encoded
- **Gender**: Customer's gender (Male, Female) - Label encoded
- **Age**: Customer's age (18-92 years)
- **Tenure**: Number of years with the bank (0-10 years)
- **Balance**: Account balance ($0 - $250,898)
- **NumOfProducts**: Number of products owned (1-4)
- **HasCrCard**: Has credit card (0/1)
- **IsActiveMember**: Active membership status (0/1)
- **EstimatedSalary**: Estimated salary ($11.58 - $199,992)
- **Exited**: Churn status (1=exited, 0=retained) - **Target Variable**

### Class Distribution
- **Non-churned (0)**: 7,963 customers (79.63%)
- **Churned (1)**: 2,037 customers (20.37%)
- **Imbalance Ratio**: ~4:1 (moderate imbalance)

## 🛠️ Methodologies and Algorithms Used

### 1. Data Preprocessing
- **Label Encoding**: Converted categorical variables (Geography, Gender) to numerical format
- **Feature Selection**: Removed irrelevant columns (RowNumber, CustomerId, Surname)
- **Train-Test Split**: 80% training (8,000 samples), 20% testing (2,000 samples)

### 2. Exploratory Data Analysis
- **Statistical Analysis**: Descriptive statistics, data type analysis, missing value detection
- **Data Visualization**: 15+ bar plots and pair plots showing relationships between features
- **Distribution Analysis**: Histograms for all numerical features to check skewness

### 3. Association Rule Mining (Apriori Algorithm)
- **Purpose**: Discover interesting relationships between customer attributes
- **Implementation**: Used mlxtend library with TransactionEncoder
- **Parameters**: min_support=0.05, min_confidence=0.6
- **Output**: 166 association rules with support, confidence, and lift metrics

### 4. Customer Segmentation (K-Means Clustering)
- **Features Used**: CreditScore, Age, Balance
- **Clusters**: 3 customer segments
- **Purpose**: Identify natural customer groupings for targeted marketing

### 5. Classification Algorithms

Seven models learn from 8,000 customers and are tested on 2,000 they have never seen:

- **Logistic Regression**, **K-Nearest Neighbors** and **Support Vector Machine** (linear), each on scaled features
- **Naive Bayes** (GaussianNB)
- **Decision Tree**
- **Random Forest**
- **XGBoost**

The results are in [Performance Comparison](#-performance-comparison).

### 6. Hyperparameter Optimization

#### RandomizedSearchCV
- **Algorithm**: Random Forest Classifier
- **Iterations**: 100
- **Cross-validation**: 5-fold
- **Best Parameters**:
  - criterion: 'entropy'
  - max_depth: 894
  - max_features: 'sqrt'
  - min_samples_leaf: 1
  - min_samples_split: 14
  - n_estimators: 1556
- **Test Accuracy**: 87.85%
- **Wrong Predictions**: 243/2000

#### GridSearchCV
- **Algorithm**: Random Forest Classifier
- **Cross-validation**: 10-fold
- **Parameters**: Fine-tuned around RandomizedSearchCV results
- **Best Parameters**:
  - criterion: 'entropy'
  - max_depth: 894
  - max_features: 'sqrt'
  - min_samples_split: 14
- **Test Accuracy**: 87.70%
- **Wrong Predictions**: 246/2000

## 📈 Performance Comparison

| Model | Train accuracy | Test accuracy | ROC AUC | Kappa | Churners found |
|---|---|---|---|---|---|
| *Always guess "stays"* | 79.34% | 80.80% | 0.500 | 0.000 | 0% |
| Naive Bayes | 78.19% | 79.15% | 0.750 | 0.063 | 9% |
| Decision Tree | 100% | 79.65% | 0.696 | 0.375 | 53% |
| SVM (linear) | 79.34% | 80.80% | 0.546 | 0.000 | 0% |
| Logistic Regression | 80.59% | 81.95% | 0.768 | 0.219 | 20% |
| KNN | 87.73% | 83.40% | 0.783 | 0.386 | 40% |
| XGBoost | 95.95% | 86.65% | 0.860 | 0.529 | 54% |
| Random Forest | 100% | 87.55% | 0.862 | 0.537 | 50% |
| **Random Forest (tuned)** | 91.71% | **87.85%** | **0.870** | 0.546 | 50% |

Four out of five customers stay, so a model has to beat 80.8% to be worth anything. "Churners found" is the share of leaving customers the model spots.

The tuned row uses the best settings from the randomized search below, trained again with a fixed random seed.

> **Correction:** earlier versions of this page gave the decision tree 100% test accuracy. It had been trained on the test customers too. Trained properly, it gets 79.65%. ROC AUC is now computed from probabilities; it used to be computed from yes/no answers.

## 🔧 Technical Implementation

### Libraries Used
```python
# Data Manipulation
import pandas as pd
import numpy as np

# Visualization
import seaborn as sns
import matplotlib.pyplot as plt

# Machine Learning
from sklearn.preprocessing import LabelEncoder
from sklearn.model_selection import train_test_split, RandomizedSearchCV, GridSearchCV
from sklearn.linear_model import LogisticRegression
from sklearn.naive_bayes import GaussianNB
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier
from sklearn.neighbors import KNeighborsClassifier
from sklearn.svm import SVC
from sklearn.cluster import KMeans
import xgboost as xgb

# Association Rules
from mlxtend.frequent_patterns import apriori, association_rules
from mlxtend.preprocessing import TransactionEncoder

# Metrics
from sklearn.metrics import (accuracy_score, confusion_matrix, roc_auc_score, 
                           roc_curve, recall_score)
from sklearn import metrics
```

### Data Preprocessing Pipeline
1. **Load Data**: Read CSV dataset
2. **Initial Analysis**: Shape, info, missing values, descriptive statistics
3. **Label Encoding**: Convert Geography and Gender to numerical
4. **Feature Selection**: Drop unnecessary columns
5. **Train-Test Split**: 80-20 split with random_state=40

### Model Evaluation Metrics
- **Accuracy Score**: Overall prediction accuracy
- **ROC AUC Score**: Area under ROC curve for binary classification
- **Confusion Matrix**: TP, FP, TN, FN counts
- **Kappa Score**: Inter-rater agreement measure
- **Recall Score**: True positive rate

## 📁 Project Structure

```
Customer-Churning-Prediction/
├── Customer Churning Prediction.ipynb  # Complete analysis notebook
├── Churn Modeling.csv                  # Dataset (10,000 records)
└── README.md                           # This documentation
```

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- Jupyter Notebook
- Required libraries:
  - pandas
  - numpy
  - seaborn
  - matplotlib
  - scikit-learn
  - xgboost
  - mlxtend

### Installation
```bash
pip install pandas numpy seaborn matplotlib scikit-learn xgboost mlxtend jupyter
```

### Running the Analysis
1. Clone or download the repository
2. Navigate to the project directory
3. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open "Customer Churning Prediction.ipynb"
5. Run the cells in order. The two parameter searches near the end can take hours

## 📊 Key Findings and Insights

### Model Performance Insights
- **Random Forest** and **XGBoost** performed best with ~87% test accuracy
- **Decision Tree** learns the training customers by heart (100%) but gets only 79.65% of new ones right, which is overfitting
- **Linear SVM** never predicts that anyone leaves, so it is no better than guessing
- **Logistic Regression** is just above the 80.8% you get by always guessing "stays"
- **Hyperparameter tuning** marginally improved Random Forest performance
- **Scaling the features** lifts KNN from 77.05% to 83.40%
- Even the best model misses about half of the customers who leave

### Business Insights
- **Customer Segmentation**: K-means identified 3 distinct customer groups
- **Association Rules**: Found 166 significant relationships between customer attributes
- **Churn Rate**: 20.37% overall churn rate indicates moderate customer retention issues
- **Feature Importance**: Age, Balance, and CreditScore were key clustering features

## 🎯 Business Applications

This model can help banks:
- **Predictive Analytics**: Flag customers at risk of churning. The best model finds about half of them
- **Customer Segmentation**: Target specific customer segments with personalized offers
- **Resource Optimization**: Focus retention efforts on high-risk customers
- **Cost Reduction**: Reduce customer acquisition costs through improved retention
- **Strategic Planning**: Use association rules for cross-selling and upselling strategies

## 📝 Limitations and Future Improvements

### Current Limitations
- **Class Imbalance**: Moderate imbalance (4:1) not addressed with sampling techniques
- **Missed churners**: The best model still misses about half of the customers who leave
- **Feature Engineering**: Limited feature engineering performed
- **Model Interpretability**: Lack of SHAP values or feature importance analysis

### Future Improvements
- **Imbalanced Data Handling**: Implement SMOTE, ADASYN, or class weighting
- **Advanced Feature Engineering**: Create interaction terms, polynomial features
- **Neural Networks**: Try deep learning approaches
- **Ensemble Methods**: Stacking or blending multiple models
- **Explainability**: Implement SHAP values for model interpretation
- **Cross-validation**: Use stratified k-fold for more robust evaluation
- **Real-time Deployment**: Create API for production use

## 📄 License

This project is open source and available under the MIT License.
