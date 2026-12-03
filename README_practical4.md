# Practical4: Duplicate Records and Instructor Evaluation Analysis

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gemsinlife30/gemcode-demo/blob/main/practical4.ipynb)

## Objective

Use the TeachingRatings dataset to examine repeated instructor records and compare teaching evaluations.

### Main tasks
- Load the TeachingRatings dataset and inspect its structure.
- Count repeated `prof` identifiers and identify instructors with multiple records.
- Calculate age mean and standard deviation using all observations.
- Remove repeated instructor identifiers by keeping the first record, then recalculate age statistics.
- Compare average evaluations for lower-division and upper-division courses using a bar chart.
- Complete the additional relationship and plotting analyses included in the notebook.

### Dataset
TeachingRatings CSV from the public Rdatasets source.

### Libraries
`pandas`, `numpy`, `matplotlib`

### Expected learning
Practise duplicate detection, `value_counts()`, `duplicated()`, `drop_duplicates()`, summary statistics and grouped visualisation.

## How to run

1. Open the notebook using the **Open in Google Colab** link above, or open it directly in Jupyter Notebook.
2. Run the cells from top to bottom.
3. If prompted, allow the notebook to download the dataset or upload the required local file.
4. Review the printed results, tables and plots.

## Notes

- The README describes the work present in this notebook; run the notebook to obtain the actual output values.
- Internet access is required for datasets downloaded from external URLs.
