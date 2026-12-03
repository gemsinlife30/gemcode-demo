# Practical 9: K-Nearest Neighbours Classification – Iris Dataset

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gemsinlife30/gemcode-demo/blob/main/practical_9.ipynb)

## Objective

Train a K-Nearest Neighbours (KNN) classifier to identify Iris species.

### Main tasks
- Load the built-in Iris dataset and create a DataFrame with the four measurements and species.
- Perform exploratory analysis using `head()`, `describe()`, grouping and missing-value checks.
- Split the data into training and testing sets while preserving class proportions.
- Standardise features using `StandardScaler`, fitting the scaler on training data only.
- Train a KNN model with k=5 and make predictions.
- Evaluate results using a confusion matrix, accuracy and classification report.
- Compare error rates for different values of k and identify a suitable k.
- Visualise the classification results as implemented in the notebook.

### Dataset
The Iris dataset included with scikit-learn.

### Libraries
`numpy`, `pandas`, `matplotlib`, `scikit-learn`

### Expected learning
Understand EDA, feature scaling, distance-based classification, choosing k and evaluating a multiclass classifier.

## How to run

1. Open the notebook using the **Open in Google Colab** link above, or open it directly in Jupyter Notebook.
2. Run the cells from top to bottom.
3. If prompted, allow the notebook to download the dataset or upload the required local file.
4. Review the printed results, tables and plots.

## Notes

- The README describes the work present in this notebook; run the notebook to obtain the actual output values.
- Internet access is required for datasets downloaded from external URLs.
