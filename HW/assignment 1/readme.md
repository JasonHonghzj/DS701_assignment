# DS701 Assignment 1

This notebook introduces fundamental data manipulation using Pandas and basic machine learning using Scikit-learn.

## Topics Covered

- Data loading and preprocessing with Pandas
- Handling missing values
- Exploratory Data Analysis (EDA)
- Data visualization using Matplotlib
- Groupby operations and aggregation
- Train-test split
- Data preprocessing (scaling + encoding)
- Logistic Regression model training
- Model evaluation (accuracy)

## Dataset

- Census Income dataset (UCI ML Repository)
- Goal: Predict whether income >50K or <=50K

## Libraries Used

- pandas
- numpy
- matplotlib
- scikit-learn
- jupyter
- otter - grader

## How to Run

### 1. Install dependencies:

```bash
pip install -r requirements.txt
```

### 2. Open the notebook:

```bash
jupyter notebook assignment1.ipynb
```

### 3. Run all cells.

## Notes
- This notebook uses Otter-Grader for grading.
- Data preprocessing includes:
  - Handling missing values ("?")
  - One-hot encoding categorical variables
  - Feature scaling using MinMaxScaler
- Logistic Regression is used for binary classification.