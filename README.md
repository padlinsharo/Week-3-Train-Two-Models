# Week 3 – Train Two Models

## Machine Learning Model Training and Comparison Using Scikit-learn

### Project Overview
This project focuses on training and comparing two machine learning classification models using Python and Scikit-learn. The Titanic dataset is used to predict whether passengers survived or not.

### Objectives
- Train two classification models.
- Understand Logistic Regression and Decision Tree algorithms.
- Evaluate model performance using classification metrics.
- Compare both models and identify the better-performing model.

### Dataset Description
The Titanic dataset is used for this project.

**Selected Features:**
- Sex
- Pclass
- Age
- Fare
- SibSp

**Target Variable:** Survived

- 0 – Did not survive
- 1 – Survived

### Data Preprocessing
The following preprocessing techniques were used:
- Handling missing values using imputation.
- Converting categorical values using One-Hot Encoding.
- Scaling numerical features using StandardScaler.
- Splitting the dataset into 80% training data and 20% testing data.

### Models Used
1. **Logistic Regression:** Used to predict passenger survival based on input features.
2. **Decision Tree:** Uses decision-making rules to classify passenger survival.

### Model Performance Comparison

| Model | Accuracy | Precision | Recall |
|---|---:|---:|---:|
| Logistic Regression | 80.45% | 75.66% | 71.01% |
| Decision Tree | 76.54% | 77.55% | 55.07% |

### Result
Logistic Regression achieved higher accuracy and recall than Decision Tree. Therefore, Logistic Regression was selected as the better-performing model for this experiment.

### Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn

### Google Colab Notebook
[Open Google Colab Notebook](https://colab.research.google.com/drive/1CBaT0iS8ly0zVz72lno8K0owOwIndS1e?usp=sharing)

### Conclusion
This project provided practical experience in machine learning model training, data preprocessing, prediction, evaluation, and comparison using Python and Scikit-learn.
