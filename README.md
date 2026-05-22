# thiranex_4
# Credit Card Fraud Detection using Machine Learning
## Project Overview
This project focuses on detecting fraudulent credit card transactions using machine learning techniques on a real-world financial dataset. The objective is to identify suspicious transactions accurately and help reduce financial losses caused by fraud.

The dataset is highly imbalanced, making fraud detection a challenging classification problem. This project includes data preprocessing, exploratory data analysis (EDA), model building, and performance evaluation.
## Dataset Information
**Dataset:** Credit Card Fraud Detection Dataset  
**Source:** Kaggle
### Features
- **Time** – Seconds elapsed between transactions
- **V1 to V28** – PCA-transformed confidential features
- **Amount** – Transaction amount
- **Class** –
  - `0` → Non-Fraudulent Transaction
  - `1` → Fraudulent Transaction
## Project Objectives
- Analyze transaction patterns
- Detect fraudulent transactions
- Handle imbalanced data
- Train a classification model
- Evaluate model performance using multiple metrics
## Technologies Used
- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Scikit-learn**
- **Jupyter Notebook / VS Code**
## Project Workflow
### 1. Data Loading
Imported and explored the credit card transaction dataset.
### 2. Data Preprocessing
- Checked for missing values
- Scaled transaction amount using `StandardScaler`
- Removed unnecessary columns (`Time`, original `Amount`)
### 3. Exploratory Data Analysis (EDA)
- Examined class imbalance
- Visualized fraud vs non-fraud transactions
- Studied transaction distribution patterns
### 4. Model Building
Implemented **Logistic Regression** with class balancing to improve fraud detection.
### 5. Model Evaluation
Evaluated model performance using:
- Confusion Matrix
- Precision
- Recall
- F1-Score
- ROC-AUC Score
## Key Insights
- Fraudulent transactions represent a very small percentage of total transactions.
- The dataset is highly imbalanced, requiring special handling.
- Class-balanced machine learning models improve fraud detection accuracy.
- Recall is especially important to minimize missed fraud cases.
## Business Impact
Accurate fraud detection systems can:
- Prevent financial losses
- Improve customer trust
- Enhance banking security
- Reduce manual fraud investigation effort
## Future Improvements
- Implement Random Forest and XGBoost
- Apply SMOTE for imbalance handling
- Build an interactive fraud detection dashboard
- Deploy the model as a web application
