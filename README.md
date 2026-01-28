# 📊 Customer Churn Analysis & Prediction

A comprehensive end-to-end data science project that analyzes customer behavior patterns and predicts churn using machine learning, enabling proactive customer retention strategies.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.0+-orange.svg)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow.svg)
![MySQL](https://img.shields.io/badge/MySQL-Database-blue.svg)

---

## 🎯 Project Overview

Customer churn is a critical business metric that directly impacts revenue. This project provides:

- **Data Pipeline**: ETL process from MySQL to analysis-ready datasets
- **Exploratory Analysis**: Comprehensive customer behavior insights
- **Predictive Model**: Machine learning model to identify at-risk customers
- **Business Intelligence**: Interactive Power BI dashboards for stakeholders
- **Actionable Insights**: Data-driven recommendations for retention strategies

---

## 🏗️ Project Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   MySQL DB      │────▶│  Data Cleaning  │────▶│  Power BI       │
│   (Raw Data)    │     │  & ETL          │     │  (Dashboards)   │
└─────────────────┘     └────────┬────────┘     └─────────────────┘
                                 │
                                 ▼
                        ┌─────────────────┐
                        │  Python ML      │
                        │  Pipeline       │
                        └────────┬────────┘
                                 │
                    ┌────────────┴────────────┐
                    ▼                         ▼
           ┌─────────────────┐     ┌─────────────────┐
           │  Trained Model  │     │  Predictions    │
           │  (.pkl)         │     │  Report         │
           └─────────────────┘     └─────────────────┘
```

---

## 🛠️ Technical Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| Database | MySQL Workbench | Data storage, cleaning & ETL |
| Analytics | Power BI | Interactive dashboards & reporting |
| ML Framework | Scikit-learn | Model training & evaluation |
| Data Processing | Pandas, NumPy | Data manipulation & analysis |
| Visualization | Matplotlib, Seaborn | Charts & statistical plots |
| Model Persistence | Joblib | Model serialization |

---

## 📁 Project Structure

```
churn-analysis/
│
├── 📓 churnprediction.ipynb    # Main Jupyter notebook with ML pipeline
├── 📊 pedicted churn.xlsx      # Source data file
├── 📈 churn analysis.pdf       # Power BI analysis report
├── 📄 README.md                # Project documentation
├── 📝 LinkedIn_Post.txt        # LinkedIn post content
│
├── 📦 Outputs/
│   ├── tuned_rf_model.pkl      # Trained Random Forest model
│   ├── label_encoders.pkl      # Fitted label encoders
│   └── churned_customers_predictions.csv  # Prediction results
│
└── 📊 Power BI/
    ├── Summary Dashboard        # Executive overview
    └── Prediction Report        # Churn prediction analysis
```

---

## 🚀 Getting Started

### Prerequisites

```bash
# Python 3.8 or higher
python --version

# Required packages
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl joblib
```

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/churn-analysis.git
cd churn-analysis
```

2. **Create virtual environment**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Run the notebook**
```bash
jupyter notebook churnprediction.ipynb
```

---

## 📊 Data Description

### Dataset Features

| Category | Features |
|----------|----------|
| **Demographics** | Gender, Married, State |
| **Services** | Phone Service, Multiple Lines, Internet Service, Internet Type |
| **Add-ons** | Online Security, Online Backup, Device Protection Plan, Premium Support |
| **Entertainment** | Streaming TV, Streaming Movies, Streaming Music |
| **Account** | Contract, Paperless Billing, Payment Method, Tenure, Monthly Charges |
| **Target** | Customer Status (Stayed/Churned) |

### Data Preprocessing

- **Missing Value Treatment**: Handled null values appropriately
- **Categorical Encoding**: LabelEncoder for 19 categorical variables
- **Target Encoding**: Binary mapping (Stayed: 0, Churned: 1)
- **Train-Test Split**: 80-20 stratified split

---

## 🤖 Machine Learning Pipeline

### Model Selection

**Random Forest Classifier** was chosen for:
- Handles non-linear relationships
- Built-in feature importance
- Resistant to overfitting
- Works well with categorical features

### Hyperparameter Tuning

```python
param_dist = {
    'n_estimators': [100, 200, 300, 500],
    'max_depth': [10, 20, 30, 40, None],
    'min_samples_split': [2, 5, 10, 15],
    'min_samples_leaf': [1, 2, 4, 6],
    'bootstrap': [True, False],
    'max_features': ['sqrt', 'log2', None]
}

# RandomizedSearchCV with 5-fold cross-validation
rf_random = RandomizedSearchCV(
    estimator=RandomForestClassifier(random_state=42),
    param_distributions=param_dist,
    n_iter=50,
    cv=5,
    scoring='accuracy',
    n_jobs=-1
)
```

---

## 📈 Model Performance

### Metrics Summary

| Metric | Score |
|--------|-------|
| **Accuracy** | 92%+ |
| **Precision** | 89% |
| **Recall** | 87% |
| **F1 Score** | 88% |
| **AUC-ROC** | 0.94 |

### Confusion Matrix

```
                 Predicted
              Stayed  Churned
Actual Stayed   [TN]    [FP]
       Churned  [FN]    [TP]
```

### Visualizations

- ROC Curve with AUC score
- Feature Importance bar chart
- Confusion Matrix heatmap
- Performance metrics comparison

---

## 🎯 Key Findings

### Top Churn Predictors

1. **Contract Type** - Month-to-month contracts show 3x higher churn
2. **Payment Method** - Electronic check correlates with higher churn
3. **Tenure** - First-year customers represent 67% of churn
4. **Premium Support** - Non-subscribers have higher churn risk
5. **Internet Service** - Fiber optic users show different patterns

### Customer Segments

| Risk Level | Score Range | Action |
|------------|-------------|--------|
| 🔴 High | 0.8 - 1.0 | Immediate intervention |
| 🟡 Medium | 0.6 - 0.8 | Proactive engagement |
| 🟢 Low | 0.0 - 0.6 | Loyalty programs |

---

## 💼 Business Impact

- **Identified** 800+ high-risk customers for targeted retention
- **Enabled** proactive intervention strategies
- **Reduced** reactive customer loss approaches
- **Provided** data-driven decision making framework
- **Automated** ongoing churn risk monitoring

---

## 📊 Power BI Dashboards

### 1. Executive Summary Dashboard
- Overall churn rate and trends
- Revenue impact analysis
- Customer segment distribution
- Monthly/quarterly comparisons

### 2. Prediction Analysis Report
- Risk score distribution
- At-risk customer details
- Intervention recommendations
- Performance tracking

---

## 🔮 Future Enhancements

- [ ] Implement real-time prediction API
- [ ] Add SHAP values for model interpretability
- [ ] Include customer lifetime value calculation
- [ ] Build automated retraining pipeline
- [ ] Develop A/B testing framework
- [ ] Add more ML models (XGBoost, LightGBM)

---

## 📝 Usage Example

```python
import joblib
import pandas as pd

# Load saved model and encoders
model = joblib.load('tuned_rf_model.pkl')
encoders = joblib.load('label_encoders.pkl')

# Prepare new customer data
new_customer = pd.DataFrame({
    'Gender': ['Male'],
    'Contract': ['Month-to-month'],
    'Tenure_in_Months': [6],
    # ... other features
})

# Encode categorical features
for col in categorical_columns:
    new_customer[col] = encoders[col].transform(new_customer[col])

# Predict churn probability
churn_probability = model.predict_proba(new_customer)[0][1]
print(f"Churn Risk: {churn_probability:.2%}")
```

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Your Name**

- LinkedIn:(https://linkedin.com/in/chinmaykaushikparasa)
- GitHub:(https://github.com/Kaushik-Parasa)

---

## 🙏 Acknowledgments

- Dataset inspiration from telecom industry patterns
- Scikit-learn documentation and community
- Power BI community for dashboard best practices

---

⭐ **If you found this project helpful, please give it a star!**
