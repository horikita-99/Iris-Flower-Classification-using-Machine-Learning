# 🌸 Iris Flower Classification using Machine Learning
**Project Overview**

This project implements multiple Machine Learning models to classify Iris flowers into three species:

- Setosa

- Versicolor

- Virginica

The classification is performed using the famous Iris dataset from Scikit-learn. The project includes Exploratory Data Analysis (EDA), Data Preprocessing, Model Training, and Performance Evaluation.

**Dataset Information**

- Total Samples: 150

- Features (4):

    - Sepal Length (cm)

    - Sepal Width (cm)

    - Petal Length (cm)

    - Petal Width (cm)

- Classes: 3 (Setosa, Versicolor, Virginica)

- No missing values

**Project Workflow**

1️⃣ Exploratory Data Analysis (EDA)

- Data inspection

- Summary statistics

- Feature distribution visualization

- Correlation analysis

2️⃣ Data Preprocessing

- Feature-target separation

- Train-test split (80% training, 20% testing)

- Feature scaling using StandardScaler

3️⃣ Models Implemented

- Logistic Regression

- Decision Tree Classifier

- Random Forest Classifier

**Model Details**

**Logistic Regression**

- Linear classifier

- max_iter=200

- Achieved ~100% accuracy on test set

**Decision Tree**

- max_depth=3

- Handles non-linear decision boundaries

- Interpretable model structure

**Random Forest**

- n_estimators=100

- Ensemble method (multiple trees)

- Reduced overfitting

- High accuracy and robustness

**Model Evaluation**

Evaluation metrics used:

- Accuracy

- Precision

- Recall

- F1-score

- Confusion Matrix

- Learning Curve

All models achieved near-perfect classification performance on the test set.

**Tech Stack**

- Python

- NumPy

- Pandas

- Matplotlib

- Seaborn

- Scikit-learn

**Objective**

To compare linear and tree-based machine learning algorithms on a multi-class classification problem and analyze their performance.
