# Task 5: Personal Loan Acceptance Prediction

## Overview
This task focuses on predicting whether a bank customer will accept a personal loan offer based on their demographic, account, and behavioral information. This is a binary classification problem that helps banks identify customers most likely to respond to marketing campaigns.

## Objective
The main objectives of this task are to:
- Load and explore customer banking dataset
- Perform comprehensive exploratory data analysis
- Analyze relationships between customer characteristics and loan acceptance
- Preprocess and prepare data for classification modeling
- Train multiple classification models
- Evaluate model performance
- Identify key factors influencing loan acceptance decisions

## Dataset Description
The bank dataset includes:
- **Customer demographic information**: Age, marital status, education
- **Account information**: Customer tenure, account balance, credit card status
- **Behavioral data**: Job type, previous campaign response
- **Target**: Whether the customer accepted the personal loan offer (binary: yes/no)
- Mix of categorical and continuous features

## Key Libraries Used
- `pandas` - Data manipulation and analysis
- `numpy` - Numerical operations
- `matplotlib` & `seaborn` - Data visualization
- `scikit-learn` - Machine learning algorithms

## Code Structure

### 1. **Data Loading & Exploration**
   - Load the bank dataset
   - Display first few records
   - Examine dataset structure and size
   - Review column names and data types

### 2. **Data Cleaning**
   - Check for missing values
   - Analyze data completeness
   - Identify data quality issues
   - Clean and prepare data for analysis

### 3. **Exploratory Data Analysis (EDA)**
   - **Target Distribution**: Analyze loan acceptance rates
     - Count plot showing yes/no distribution
     - Understand class balance in the dataset
   
   - **Demographic Analysis**:
     - Age distribution (histograms)
     - Marital status vs loan acceptance
     - Job category vs loan acceptance
   
   - **Behavioral Analysis**:
     - How different customer segments respond to offers
     - Identify high-propensity customer groups

### 4. **Feature Analysis**
   - Continuous features: Age, tenure, account balance, salary
   - Categorical features: Job, marital status, education
   - Relationships with target variable

### 5. **Data Preprocessing**
   - Handle categorical variables
   - Normalize/scale numerical features if needed
   - Prepare feature matrix and target vector

### 6. **Model Training**
   - Train Logistic Regression classifier
   - Train Decision Tree classifier
   - Compare model architectures

### 7. **Model Evaluation**
   - Calculate accuracy scores
   - Generate confusion matrices
   - Analyze classification reports
   - Compare model performance

## Key Visualizations
- **Distribution Analysis**: Loan acceptance rates, age distribution
- **Categorical Analysis**: Job types, marital status impact on acceptance
- **Comparative Analysis**: How different customer groups respond to offers

## Insights & Applications
The model helps identify:
- Which customer segments are most likely to accept personal loan offers
- Key demographic and behavioral factors influencing decisions
- Optimal targeting strategies for marketing campaigns
- Expected response rates for loan products

## Files
- `personal_loan_prediction.ipynb` - Main notebook with complete analysis and modeling
- `bank.csv` - Customer banking dataset with loan acceptance information
