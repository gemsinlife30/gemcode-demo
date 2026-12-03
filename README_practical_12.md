# Practical 12: Metropolis Algorithm and Bayesian Gamma Model

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gemsinlife30/gemcode-demo/blob/main/practical_12.ipynb)

## Objective

Implement a Metropolis sampler from scratch for the parameters of a Gamma model of monthly sunspot numbers, then compare it with a deterministic PyMC model.

### Main tasks
- Load the same SILSO monthly sunspot dataset used in Practical 11.
- Prepare the sunspot values for a Gamma likelihood and calculate summary quantities.
- Define a log-posterior using the Gamma likelihood and HalfNormal priors.
- Implement the Metropolis algorithm with proposals in log-parameter space.
- Record parameter traces and calculate the acceptance rate.
- Examine trace plots and posterior behaviour.
- Fit the deterministic PyMC version using the mean and standard deviation parameterisation, as included in the notebook.

### Dataset
Monthly total sunspot number data from SILSO (`SN_m_tot_V2.0.csv`).

### Libraries
`numpy`, `pandas`, `matplotlib`, `scipy`, `urllib`

### Expected learning
Understand likelihoods, priors, log-posterior calculations, Metropolis-Hastings sampling, acceptance rates, trace plots and Bayesian parameterisation.

## How to run

1. Open the notebook using the **Open in Google Colab** link above, or open it directly in Jupyter Notebook.
2. Run the cells from top to bottom.
3. If prompted, allow the notebook to download the dataset or upload the required local file.
4. Review the printed results, tables and plots.

## Notes

- The README describes the work present in this notebook; run the notebook to obtain the actual output values.
- Internet access is required for datasets downloaded from external URLs.
