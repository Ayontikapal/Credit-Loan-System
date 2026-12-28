# Credit Wise – Loan Approval Prediction

A Machine Learning project that predicts whether a loan application will be approved or rejected based on an applicant's financial and credit-related information.

The project explores data preprocessing, feature engineering, classification algorithms, and model evaluation to identify a model that can effectively predict loan approval outcomes.

## 🎯 Project Objective

The primary objective of **Credit Wise** is to build and evaluate machine learning classification models that predict loan approval status.

By analysing applicant-related features, the project aims to identify patterns that influence loan approval decisions and compare different classification algorithms to determine which performs best.

## 📊 Project Workflow

The project follows these steps:

1. **Data Loading:** Importing the dataset and understanding its structure.
2. **Exploratory Data Analysis (EDA):** Analysing feature distributions, relationships, and target variable distribution.
3. **Data Preprocessing:** Preparing the dataset for machine learning.
4. **Feature Engineering:** Creating additional features to improve predictive performance.
5. **Feature Scaling:** Applying StandardScaler where required.
6. **Model Training:** Training multiple classification algorithms.
7. **Model Evaluation:** Comparing models using different evaluation metrics.
8. **Model Selection:** Identifying the best-performing classifier.

## 🛠️ Tech Stack

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualisation:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Environment:** Jupyter Notebook

## ⚙️ Feature Engineering

To explore the impact of non-linear relationships between financial features and loan approval, the following polynomial features were created:

- `DTI_Ratio_sq` = `DTI_Ratio`²
- `Credit_Score_sq` = `Credit_Score`²

The original `Credit_Score` and `DTI_Ratio` features were removed in the experimented feature configuration after creating their squared versions.

An income log transformation (`Applicant_Income_log`) was also considered.

## 🤖 Machine Learning Algorithms

Eight classification algorithms were implemented and evaluated:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Gaussian Naive Bayes
4. Decision Tree Classifier
5. Random Forest Classifier
6. Support Vector Machine (SVM)
7. Gradient Boosting Classifier
8. AdaBoost Classifier

## 📈 Model Performance Comparison

Eight classification algorithms were trained and evaluated using Accuracy, Precision, Recall, and F1-Score.

### Evaluation Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Gradient Boosting | **91.5%** | 83.33% | **90.16%** | **86.61%** |
| Random Forest | 90.5% | **83.87%** | 85.25% | 84.55% |
| AdaBoost | 90.0% | 80.60% | 88.52% | 84.38% |
| Decision Tree | 88.0% | 81.36% | 78.69% | 80.00% |
| SVM | 87.5% | 81.03% | 77.05% | 78.99% |
| Logistic Regression | 87.0% | 77.78% | 80.33% | 79.03% |
| Naive Bayes | 86.5% | 80.36% | 73.77% | 76.92% |
| KNN | 76.5% | 62.96% | 55.74% | 59.13% |

### 🏆 Best Performing Model: Gradient Boosting

Gradient Boosting achieved the best overall performance among the evaluated classification algorithms.

- Accuracy: 91.5%
- Precision: 83.33%
- Recall: 90.16%
- F1-Score: 86.61%

The model achieved the highest accuracy, recall, and F1-score, demonstrating a strong balance between correctly identifying approved applications and maintaining prediction reliability.

Random Forest achieved marginally higher precision (83.87%), while Gradient Boosting performed better in terms of overall classification performance.

Based on these evaluation metrics, Gradient Boosting was selected as the best-performing model.

## 📌 Key Learnings

Through this project, I explored:

- The importance of exploratory data analysis before model training.
- How feature engineering can help capture non-linear relationships.
- The role of feature scaling in machine learning algorithms.
- Differences between linear and ensemble-based classification models.
- Why accuracy alone is not sufficient for evaluating classification problems.
- How precision, recall, and F1-score help provide a more comprehensive understanding of model performance.

## 🚀 Future Improvements

- Perform hyperparameter tuning using GridSearchCV or RandomizedSearchCV.
- Explore additional feature engineering techniques.
- Use cross-validation to assess model generalisation.
- Analyse feature importance and model interpretability.
- Evaluate classification thresholds and class imbalance handling.
- Deploy the best-performing model through a user-friendly web application.

## 💻 Installation and Usage

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Credit-Loan-System
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and run the cells to explore the complete machine learning pipeline.

## 👩‍💻 Author

**Ayontika Pal**

B.Tech – Computer Science and Engineering

- GitHub: [@Ayontikapall](https://github.com/Ayontikapal)
- LinkedIn: [Ayontika Pal](https://www.linkedin.com/in/ayontikapal/)

---

⭐ If you find this project interesting, consider giving the repository a star!
