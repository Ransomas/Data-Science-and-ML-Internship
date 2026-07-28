# Assignment 6 — Model Evaluation and Optimization

Single notebook covering all four problem statements for this assignment.

## Contents

| Problem Statement | Focus | Dataset |
|---|---|---|
| 1 | Compare 6 classifiers (LR, NB, CART, K-NN, SVM, RF) + confusion matrix | `data/Breast_Cancer_Dataset.csv` |
| 2 | Extended evaluation: ROC-AUC, ROC curve, F1, classification report | `data/Breast_Cancer_Dataset.csv` |
| 3 | RandomForestClassifier + GridSearchCV hyperparameter tuning | `data/voice.csv` |
| 4 | Decision Tree / GaussianNB + AdaBoost comparison | `data/seeds.csv` |

## How to run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn --break-system-packages
jupyter notebook Assignment6_Model_Evaluation.ipynb
```

All cells have been executed and verified to run end-to-end with no errors.

**Note on reproducibility:** All train/test splits use `random_state=42`. Some individual
numbers (model accuracies, best grid-search parameters) may differ slightly from the course's
example screenshots, since those depend on the exact library version and random seed used when
the examples were generated — this is expected and does not affect the correctness of the
methodology.
