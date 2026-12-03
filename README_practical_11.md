# Practical 11: Bayesian Modelling of Sunspot Data with PyMC

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gemsinlife30/gemcode-demo/blob/main/practical_11.ipynb)

## Objective

Explore monthly sunspot observations and fit a Bayesian Gamma model using PyMC and MCMC.

### Main tasks
- Download the monthly sunspot CSV file from the SILSO data source.
- Load and prepare the observations from January 1749 through November 2018.
- Plot monthly sunspot numbers over time and overlay 12-year blocks.
- Prepare positive observations for a Gamma distribution and inspect their histogram.
- Define and fit the Bayesian model using the notebook's PyMC workflow.
- Examine sampling output and model diagnostics with ArviZ as shown in the notebook.

### Dataset
Monthly total sunspot number data from SILSO (`SN_m_tot_V2.0.csv`).

### Libraries
`numpy`, `pandas`, `matplotlib`, `pymc`, `arviz`

### Expected learning
Understand time-series exploration, the Gamma distribution, Bayesian modelling, MCMC sampling and posterior diagnostics.

## How to run

1. Open the notebook using the **Open in Google Colab** link above, or open it directly in Jupyter Notebook.
2. Run the cells from top to bottom.
3. If prompted, allow the notebook to download the dataset or upload the required local file.
4. Review the printed results, tables and plots.

## Notes

- The README describes the work present in this notebook; run the notebook to obtain the actual output values.
- Internet access is required for datasets downloaded from external URLs.
