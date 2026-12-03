# Practical 8: Decision Tree Classification – Pima Indians Diabetes

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gemsinlife30/gemcode-demo/blob/main/practical_8.ipynb)

## Objective

Build and evaluate a decision-tree classifier to predict the diabetes outcome in the Pima Indians Diabetes dataset.

### Main tasks
- Load `diabetes.csv` if it is available; otherwise load the public CSV fallback used in the notebook.
- Separate the eight predictor columns from the `Outcome` target.
- Split the observations into training and testing sets (70% / 30%).
- Train an unpruned entropy-based decision tree and compare training and test accuracy.
- Train a shallower tree with `max_depth=3`.
- Evaluate predictions using accuracy, a confusion matrix and a classification report.
- Visualise the decision tree and confusion matrix.
- Examine entropy, information gain and the Gini index in the root-node discussion.

### Dataset
Pima Indians Diabetes dataset. The notebook uses a local `diabetes.csv` when present, otherwise its public GitHub CSV source.

### Libraries
`pandas`, `numpy`, `matplotlib`, `scikit-learn`

### Expected learning
Understand features and target variables, train/test splitting, decision trees, overfitting, pruning, classification metrics and split criteria.

## How to run

1. Open the notebook using the **Open in Google Colab** link above, or open it directly in Jupyter Notebook.
2. Run the cells from top to bottom.
3. If prompted, allow the notebook to download the dataset or upload the required local file.
4. Review the printed results, tables and plots.

## Notes

- The README describes the work present in this notebook; run the notebook to obtain the actual output values.
- Internet access is required for datasets downloaded from external URLs.
