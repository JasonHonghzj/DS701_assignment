# DS701 Assignment 5

This notebook focuses on advanced clustering techniques including hierarchical clustering and Gaussian Mixture Models (GMM).

## Topics Covered

- Hierarchical clustering (Ward, single, complete, average linkage)
- Dendrogram visualization
- Silhouette score for cluster evaluation
- Gaussian Mixture Models (GMM)
- Model selection using BIC
- Covariance type comparison in GMM
- GMM vs K-Means comparison
- Clustering on non-spherical data

## Libraries Used

- numpy
- pandas
- matplotlib
- seaborn
- scipy
- scikit-learn
- otter-grader

## How to Run

### 1. Install dependencies:

```bash
pip install -r requirements.txt
```

### 2. Open the notebook:

```bash
jupyter notebook DS701_assignment5.ipynb
```

### 3. Run all cells.

## Notes
- This notebook uses Otter-Grader for automated grading.
- Random seeds are fixed for reproducibility.
- Hierarchical clustering uses scipy linkage methods.
- GMM uses BIC for model selection.