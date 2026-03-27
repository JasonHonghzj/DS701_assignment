# DS701 Assignment 4

This notebook focuses on clustering techniques, specifically K-Means clustering, and their practical implementation.

## Topics Covered

- K-Means clustering
- Cluster evaluation (WCSS, ARI)
- K-Means limitations
- K-Means++ initialization
- Clustering on different data distributions
- Label permutation and mismatch handling
- Initialization comparison (random vs k-means++)
- Elbow Method for optimal k selection

## Libraries Used

- numpy
- matplotlib
- scikit-learn
- otter-grader

## How to Run

### 1. Install dependencies:

```bash
pip install -r requirements.txt
```

### 2. Open the notebook:

```bash
jupyter notebook DS701_assignment4.ipynb
```

### 3. Run all cells.

## Notes
- This notebook uses Otter-Grader for automated grading.
- Fixed random_state ensures reproducibility.
- KMeans labels may be permuted, so optimal mapping is considered when computing mismatch.