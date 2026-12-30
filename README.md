
# 📊 Online Retail Sales Analytics & Data Science

A five-week applied data science project covering data preprocessing, exploratory data analysis, business intelligence, statistical hypothesis testing, and machine learning model evaluation using Python.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)

---

## 🎯 Project Overview

This repository demonstrates practical data science workflows using real-world benchmark datasets, including the Online Retail II, Titanic and Breast Cancer Wisconsin datasets.

The project focuses on transforming raw data into meaningful insights, applying statistical techniques and evaluating predictive machine learning models.

## 📅 Project Roadmap

| Week | Focus Area | Dataset |
|---|---|---|
| 1 | Data Acquisition, Cleaning & EDA | Titanic |
| 2 | Advanced Visualization & Storytelling | Online Retail II |
| 3 | Statistical Analysis & Hypothesis Testing | Online Retail II |
| 4 | Machine Learning Development & Evaluation | Breast Cancer Wisconsin |
| 5 | Final Project Documentation | Project Report |

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Statistical Analysis | SciPy |
| Machine Learning | Scikit-learn |
| Development Environment | Jupyter Notebook |
| Documentation | Microsoft Word, Markdown |
| Version Control | Git, GitHub |

## 🏗️ Data Science Workflow

```mermaid
flowchart TD
    A[Data Acquisition] --> B[Data Cleaning]
    B --> C[Exploratory Data Analysis]
    C --> D[Data Visualization]
    C --> E[Statistical Hypothesis Testing]
    C --> F[Machine Learning]
    D --> G[Business Insights]
    E --> G
    F --> H[Model Evaluation]
    G --> I[Project Documentation]
    H --> I
```

## 📈 Retail Sales Analytics

The Online Retail II dataset contains transactional retail information covering 2009–2011.

### Analysis Areas

- Monthly revenue trends
- Country-wise sales performance
- Top-performing products
- Customer purchasing behaviour
- Transaction revenue distribution
- Cancellation patterns

Transaction revenue is calculated as:

`Revenue = Quantity × Unit Price`

### Key Findings

| Metric | Recorded Result |
|---|---:|
| United Kingdom revenue | £17.87 million |
| Highest monthly revenue — November 2011 | £1.51 million |
| Lowest monthly revenue — February 2011 | £0.52 million |
| Highest revenue product | REGENCY CAKESTAND 3 TIER |
| Top product revenue | £344,563.25 |

Revenue figures represent positive sales transactions within the analyzed dataset, rather than audited net revenue.

## 📐 Statistical Analysis

Three statistical tests were conducted using a significance level of 0.05.

| Statistical Test | Research Objective | Result |
|---|---|---|
| Welch's t-test | Compare UK and non-UK transaction revenue | Significant |
| One-Way ANOVA | Compare revenue across five countries | Significant |
| Chi-Square Test | Examine country and cancellation association | Significant |

Log transformation was applied for the ANOVA analysis to address right-skewed revenue distributions.

Statistical significance does not necessarily establish causation or practical business significance.

## 🤖 Machine Learning Development

Binary classification experiments were performed using the Breast Cancer Wisconsin Diagnostic dataset.

### Dataset Overview

- 569 observations
- 30 numerical features
- Binary classification
- Training and testing evaluation
- Five-fold cross-validation

### Model Performance

| Metric | Logistic Regression | Decision Tree |
|---|---:|---:|
| Test Accuracy | 98.25% | 92.11% |
| F1-Score | 98.61% | 93.62% |
| ROC-AUC | 99.54% | 91.63% |
| Mean Cross-Validation Accuracy | 97.80% | 92.31% |

**Selected model:** Logistic Regression, based on the recorded evaluation results.

Additional evaluation techniques include:

- Confusion matrix
- ROC curve
- Precision and recall
- Overfitting analysis
- Error analysis

These results are recorded benchmark experiments, not evidence of clinical validation. The model is intended for educational purposes only.

## 📂 Repository Structure

```text
Online-Retail-Sales-Analytics/
├── Week_1_Data_Acquisition_Cleaning_EDA_Titanic.docx
├── Week_2_Advanced_Data_Visualization_and_Storytelling.ipynb
├── Week_2_Advanced_Data_Visualization_and_Storytelling_Report.docx
├── Week_3_Statistical_Analysis_and_Hypothesis_Testing.ipynb.ipynb
├── Week_3_Statistical_Analysis_and_Hypothesis_Testing_Humanized_Report_All_Black.docx
├── Week_4_Machine_Learning_Model_Development_and_Evaluation.ipynb
├── Week_4_Machine_Learning_Model_Development_and_Evaluation_Professional_Report.docx
├── Week_5_Final_Data_Science_Project_Report.docx.docx
├── breast_cancer (1).csv
├── .gitignore
└── README.md
```

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/Saiyaswin/Online-Retail-Sales-Analytics.git
cd Online-Retail-Sales-Analytics
```

Install the core dependencies:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn openpyxl jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Download the Online Retail II dataset separately from the UCI Machine Learning Repository and place `online_retail_II.xlsx` in the working directory before executing the retail notebooks.

## 📚 Dataset Sources

- UCI Online Retail II Dataset
- Titanic Dataset
- Breast Cancer Wisconsin Diagnostic Dataset

## ⚠️ Limitations

- Missing customer identifiers may affect customer-level analysis.
- Retail revenue distributions contain extreme values.
- ANOVA requires additional post-hoc tests to identify specific group differences.
- Machine learning results require independent validation.
- The original retail dataset must be obtained separately.

## 🔮 Future Enhancements

- Interactive business intelligence dashboard
- Customer segmentation using RFM analysis
- Sales forecasting
- Market basket analysis
- Additional machine learning models
- Reproducible dependency configuration

## 👨‍💻 Author

**Sai Yashwin**

- [GitHub](https://github.com/Saiyaswin)
- [LinkedIn](https://www.linkedin.com/in/vechhamsaiyaswin/)
