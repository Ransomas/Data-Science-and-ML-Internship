# Assignment 5 — Unsupervised Machine Learning

Single notebook covering all four problem statements for this assignment.

## Contents

| Problem Statement | Technique | Dataset |
|---|---|---|
| 1 | Hierarchical Clustering + PCA | `data/Country-data.csv` |
| 2 | K-Means Clustering | `data/Credit_Card_Customer_Data.csv` |
| 3 | DBSCAN Clustering | `data/Mall_Customers.csv` |
| 4 | Apriori / Market Basket Analysis | `data/Groceries_data.csv` |

## How to run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy mlxtend --break-system-packages
jupyter notebook Assignment5_Unsupervised_ML.ipynb
```

All cells have been executed and verified to run end-to-end with no errors. Outputs were
cross-checked against the assignment's provided example outputs (cluster sizes, silhouette
scores, PCA components, and association rules all match).
