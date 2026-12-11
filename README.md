
# 📱 Cellphone Price Prediction using Machine Learning

## 📌 Project Overview

This project focuses on classifying mobile phones into four price categories based on their technical specifications using Machine Learning algorithms.

The project includes data cleaning, exploratory data analysis, preprocessing, model comparison, hyperparameter tuning, model evaluation, and feature importance analysis.

## 🎯 Problem Statement

Predict the mobile phone price category using specifications such as RAM, battery power, screen resolution, internal memory, and other features.

The business objective is to support mobile phone manufacturers and retailers in data-driven product segmentation and preliminary pricing decisions.

| Price Range | Category |
|:---:|---|
| 0 | Low Cost |
| 1 | Medium Cost |
| 2 | High Cost |
| 3 | Very High Cost |

## 📂 Dataset Information

- 📊 Original Records: 2,000
- 🧹 Records After Cleaning: 1,998
- 🔢 Input Features: 20
- 🎯 Target Variable: `price_range`
- 🤖 Problem Type: Multiclass Classification
- ⚖️ Target Distribution: Balanced

## 🛠️ Technologies & Libraries

- 🐍 Python
- 🧮 Pandas
- 🔢 NumPy
- 📊 Matplotlib
- 🎨 Seaborn
- 🤖 Scikit-learn
- 📓 Jupyter Notebook
- 🔗 GitHub

## 🔍 Exploratory Data Analysis

- 📈 Univariate Analysis
- 🔗 Bivariate Analysis
- 📊 Multivariate Analysis
- 📉 Distribution Analysis
- 🔎 Outlier Detection using IQR
- 🔥 Correlation Analysis
- ⚖️ Target Distribution Analysis

### Key EDA Findings

- RAM showed the strongest association with price categories.
- Battery power and pixel dimensions showed important relationships with price categories.
- Connectivity features and several other specifications showed comparatively weaker associations.
- The original dataset contained 500 observations in each price category.

## ⚙️ Data Preprocessing

- ✅ Checked missing values, duplicates, and data types.
- ✅ Identified zero values in selected features.
- ✅ Removed two records with zero `px_height`.
- ✅ Retained potentially meaningful zero values in camera-related features.
- ✅ Retained plausible statistical outliers.
- ✅ Handled zero values in `sc_w` using the training data median.
- ✅ Performed stratified 70:15:15 data splitting.
- ✅ Applied StandardScaler to Logistic Regression, KNN, and SVM.
- ✅ Fitted preprocessing statistics using training data without using validation or testing data.

### Dataset Splitting

| Dataset | Proportion | Records |
|---|---:|---:|
| Training | 70% | 1,398 |
| Validation | 15% | 300 |
| Testing | 15% | 300 |
| **Total** | **100%** | **1,998** |

## 🤖 Machine Learning Models

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Decision Tree
4. Random Forest
5. Support Vector Machine (SVM)
6. Naive Bayes

## 📊 Baseline Model Performance

Models were compared using validation accuracy and weighted F1-score.

| Model | Training Accuracy | Validation Accuracy | Validation F1 |
|---|---:|---:|---:|
| 🥇 Logistic Regression | 97.14% | 97.00% | **97.00%** |
| 🌳 Random Forest | 100.00% | 88.67% | 88.66% |
| ⚡ SVM | 98.14% | 87.00% | 87.08% |
| 📘 Naive Bayes | 81.33% | 83.00% | 83.14% |
| 🌲 Decision Tree | 100.00% | 80.67% | 80.71% |
| 📍 KNN | 69.96% | 48.33% | 47.75% |

Logistic Regression, Random Forest, and SVM were shortlisted for hyperparameter tuning based on their baseline validation performance.

## 🔧 Hyperparameter Tuning

Hyperparameter optimization was performed using:

- GridSearchCV
- Five-fold cross-validation
- Weighted F1-score as the optimization metric

### Tuned Model Performance

| Model | CV F1 | Validation Accuracy | Validation F1 |
|---|---:|---:|---:|
| 🥇 Logistic Regression | 96.20% | 97.67% | **97.66%** |
| ⚡ SVM | 96.20% | 97.00% | 97.00% |
| 🌳 Random Forest | 86.38% | 89.00% | 89.00% |

### Baseline vs Tuned Comparison

| Model | Baseline F1 | Tuned F1 | Improvement |
|---|---:|---:|---:|
| Logistic Regression | 97.00% | 97.66% | +0.66 pp |
| Random Forest | 88.66% | 89.00% | +0.34 pp |
| SVM | 87.08% | 97.00% | +9.92 pp |

Hyperparameter tuning improved the validation F1-score of all three shortlisted models.

SVM achieved the largest improvement, while Logistic Regression achieved the highest overall validation F1-score.

## 🏆 Final Model Selection & Evaluation

**Selected Model:** Tuned Logistic Regression

**Best Hyperparameter:** `C = 100`

The final model was selected based on validation performance rather than testing performance.

### Final Model Performance

| Metric | Training | Validation | Testing |
|---|---:|---:|---:|
| Accuracy | 98.71% | 97.67% | **98.33%** |
| Weighted Precision | 98.71% | 97.67% | **98.33%** |
| Weighted Recall | 98.71% | 97.67% | **98.33%** |
| Weighted F1-score | 98.71% | 97.66% | **98.33%** |

### Confusion Matrix Analysis

| Actual / Predicted | Low | Medium | High | Very High |
|---|---:|---:|---:|---:|
| Low | 74 | 1 | 0 | 0 |
| Medium | 1 | 72 | 2 | 0 |
| High | 0 | 1 | 74 | 0 |
| Very High | 0 | 0 | 0 | 75 |

- Total Test Observations: 300
- Correct Predictions: 295
- Incorrect Predictions: 5
- Testing Accuracy: 98.33%

The Very High Cost category achieved 100% recall. All five misclassifications occurred between neighboring price categories.

### Classification Report

| Price Category | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Low Cost | 98.67% | 98.67% | 98.67% | 75 |
| Medium Cost | 97.30% | 96.00% | 96.64% | 75 |
| High Cost | 97.37% | 98.67% | 98.01% | 75 |
| Very High Cost | 100.00% | 100.00% | 100.00% | 75 |
| Macro Average | 98.33% | 98.33% | 98.33% | 300 |
| Weighted Average | 98.33% | 98.33% | 98.33% | 300 |

## ⭐ Feature Importance

Feature importance was calculated using the mean absolute coefficients of the tuned Logistic Regression model across all four target classes.

| Rank | Feature | Importance Score |
|---:|---|---:|
| 1 | 🥇 RAM | 31.8790 |
| 2 | 🔋 Battery Power | 7.9632 |
| 3 | 🖥️ Pixel Width | 4.7486 |
| 4 | 📱 Pixel Height | 4.7432 |
| 5 | ⚖️ Mobile Weight | 1.2948 |
| 6 | 💾 Internal Memory | 0.6391 |

RAM emerged as the strongest predictive feature, followed by battery power and display resolution.

These importance scores represent mean absolute coefficient magnitudes, not percentages or causal effects.

## 💡 Business Recommendations

- 📱 Consider RAM specifications when designing products for different price segments.
- 🔋 Consider battery capacity for product differentiation.
- 🖥️ Evaluate display resolution when positioning mobile phones.
- 💰 Use the model to support preliminary price-category classification.
- 🔍 Give additional attention to Medium Cost products because this category experienced more classification errors.
- 📈 Combine model predictions with manufacturing costs, customer demand, competitor pricing, and market research.

## 🚧 Challenges Faced

- Identifying and handling invalid zero values.
- Distinguishing plausible outliers from incorrect observations.
- Maintaining balanced class distributions across data splits.
- Applying training-derived imputation and feature scaling.
- Identifying overfitting in classification models.
- Selecting suitable hyperparameters using GridSearchCV.
- Evaluating multiclass classification performance.
- Interpreting Logistic Regression coefficients across four price categories.

## ⚠️ Project Limitations

- The dataset may not represent the entire mobile phone market.
- The model predicts price categories rather than exact monetary prices.
- Brand, manufacturing costs, customer demand, and competitor pricing are unavailable.
- Manual preprocessing before internal cross-validation may introduce preprocessing leakage between CV folds.
- The dataset was previously explored, so the revised test results do not represent independent external validation.
- Feature importance represents predictive association rather than causation.
- Model performance may change with evolving technology and market conditions.

## 🏁 Final Conclusion

Six machine learning classification algorithms were evaluated, and the three best-performing baseline models were shortlisted for hyperparameter tuning.

Tuned Logistic Regression with C = 100 was selected as the final model based on its superior validation performance.

### Final Results

- 🎯 Training Accuracy: **98.71%**
- 🎯 Validation Accuracy: **97.67%**
- 🎯 Testing Accuracy: **98.33%**
- 📊 Testing F1-score: **98.33%**
- ✅ Correct Predictions: **295 out of 300**

RAM, battery power, pixel width, and pixel height were identified as the strongest predictive features.

The model demonstrates strong classification performance and can support preliminary mobile phone price segmentation and data-driven product planning.

## 📁 Project Structure

```text
Cellphone-Price-Prediction/
│
├── PRCP-1009-CellphonePrice/
│   ├── PRCP-1009 Cellphone Price Prediction.ipynb
│   ├── Cellphone_Price_Prediction_Project_Report.docx
│   └── datasets_11167_15520_train.csv
│
└── README.md
```

## 👨‍💻 Author

**Subham Kumar Shaw**

🎓 Data Science | Aspiring Data Analyst / Data Scientist

🔗 GitHub: [SKKUMARSHAW](https://github.com/SKKUMARSHAW)

---

⭐ If you find this project useful, feel free to explore the notebook and share your feedback!
