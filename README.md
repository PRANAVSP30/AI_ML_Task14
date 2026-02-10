# AI & ML Internship — Task 14
## Model Comparison & Best Model Selection

### Submitted by : Pranav S P

---

##  Overview
This project compares multiple machine learning models using the same dataset,
preprocessing steps, and evaluation metrics to identify the best-performing
model.

---

##  Project Structure

# AI & ML Internship — Task 14
## Model Comparison & Best Model Selection

### Author
Pranav S P

---

##  Overview
This project compares multiple machine learning models using the same dataset,
preprocessing steps, and evaluation metrics to identify the best-performing
model.

---

##  Project Structure

```

AI_ML_Task14/
│
├── notebooks/
│ └── model_comparison.ipynb
│
├── outputs/
│ ├── visualizations/
│ │ └── model_comparison_bar.png
│ │
│ └── artifacts/
│ ├── model_comparison_table.csv
│ ├── train_test_scores.txt
│ └── best_model.pkl
│
├── reports/
│ └── task14_report.md
│
└── README.md

```
---

##  Workflow Summary
1. Dataset loaded and scaled once
2. Same train-test split used for all models
3. Trained Logistic Regression, Decision Tree, Random Forest, and SVM
4. Evaluated using Accuracy, Precision, Recall, and F1-score
5. Compared performance using table and bar chart
6. Selected best model based on F1-score
7. Saved best model for reuse

---

##  Key Learnings
- Comparing multiple models is critical before deployment
- Accuracy alone is not sufficient
- F1-score helps balance false positives and false negatives
- Overfitting can be detected using train vs test scores
- Model selection depends on business requirements

---

##  Tools Used
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook
- Git & GitHub

---

##  Outcome
This task demonstrates an industry-style approach to model evaluation and
selection, preparing the intern for real-world ML workflows.
