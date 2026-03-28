# DS701 Assignments Repository

This repository contains my DS701 homework assignments, covering core topics in data science, machine learning, probability, and clustering.

## Repository Structure

```text
HW/
├── assignment1/
├── assignment2/
├── assignment3/
├── assignment4/
└── assignment5/
```

## Assignment Overview
### Assignment 1 — Introduction to Pandas and Scikit-learn

This assignment focuses on foundational data analysis and machine learning workflows using the Census Income dataset.
Main topics include:
- Data loading and preprocessing with Pandas
- Handling missing values
- Exploratory data analysis (EDA)
- Data visualization with Matplotlib
- Groupby operations and aggregation
- Train/test split
- Feature scaling and one-hot encoding
- Logistic Regression training and evaluation

### Assignment 2 — Probability, Statistics, and Distances

This assignment introduces core probability and statistics concepts through coding exercises.
Main topics include:

- Frequentist vs Bayesian probability
- Conditional probability and Bayes' theorem
- Random variables
- Expectation and variance
- Binomial distribution
- Poisson distribution
- Gaussian distribution

### Assignment 3 — Linear Algebra Refresher and NumPy

This assignment reviews essential linear algebra concepts and their implementation with NumPy.
Main topics include:

- NumPy arrays and shapes
- Random array generation
- Element-wise operations
- Dot product and matrix multiplication
- Broadcasting
- Image manipulation with arrays
- Vector norms
- Eigenvalues and eigenvectors
- Eigendecomposition
- Singular Value Decomposition (SVD)

### Assignment 4 — Clustering in Practice and K-Means

This assignment explores unsupervised learning through K-Means clustering.
Main topics include:

- K-Means clustering
- Cluster centers and label prediction
- Within-Cluster Sum of Squares (WCSS)
- Clustering on isotropic and non-spherical data
- K-Means limitations
- K-Means++ initialization
- Initialization comparison
- Elbow Method for selecting optimal k
- Adjusted Rand Index (ARI)
- Label permutation and mismatch handling

### Assignment 5 — Hierarchical Clustering and Gaussian Mixture Models

This assignment extends clustering methods beyond K-Means.
Main topics include:

- Hierarchical clustering
- Linkage methods: Ward, single, complete, average
- Dendrogram visualization
- Silhouette score for cluster evaluation
- Gaussian Mixture Models (GMM)
- Model selection with BIC
- Covariance type comparison
- GMM vs K-Means on non-spherical data

## Libraries Used Across Assignments

Common libraries used in this repository include:

- numpy
- pandas
- matplotlib
- scipy
- scikit-learn
- seaborn
- otter-grader

## Requirements

Install dependencies with:

```bash
pip install -r requirements.txt
```

## Notes
- All assignments are implemented in Jupyter notebooks.
- Otter-Grader is used for automated grading in multiple assignments.
- Random seeds are fixed in several notebooks for reproducibility.
- These assignments cover both supervised and unsupervised learning foundations, along with supporting mathematical concepts.

## Course Themes Covered

Across these five assignments, the repository demonstrates practice in:

- Data wrangling
- Visualization
- Probability and statistics
- Linear algebra for data science
- Supervised learning basics
- Unsupervised learning and clustering
- Model evaluation and comparison
