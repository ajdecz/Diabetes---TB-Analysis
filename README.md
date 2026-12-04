# Does Diabetes Change the Tuberculosis Blood Signal?

A Bayesian hierarchical analysis of whether diabetes alters whole-blood transcriptional signatures of tuberculosis (TB), across three cohorts from two public RNA-seq studies. This was the final project for STAT 460 (Bayesian Statistics) at Loyola University Chicago, Fall 2026.

**Author:** August Decz

## Summary

Two cohort studies reached different conclusions about whether diabetes weakens the immune signal of TB in the blood. This project pools 742 whole-blood RNA-seq samples from India, Brazil and the TANDEM consortium. It models the TB × diabetes interaction on five published TB signatures and an interferon-α score, using partial pooling across cohorts.

- **Main result.** There is no evidence that diabetes weakens the TB signal. For Sweeney3, the pooled interaction was 0.17 SD (95% HDI −0.46 to 0.80), with P(interaction < 0) = 0.28. All six outcomes gave similar results.
- **Cohort disagreement.** The between-cohort SD is small, and its posterior is driven mostly by the prior. Complete, partial and no pooling predict equally well by PSIS-LOO.
- **Treatment response.** The signature falls about 2 SD over six months of treatment. There is weak evidence of a slower decline with diabetes (P = 0.81).

The full write-up is in `report.pdf`.

## Repository contents

| File | Description |
|---|---|
| `report.ipynb` | All analysis code and the report text. Code is hidden in the PDF. |
| `report.pdf` | The rendered report |
| `environment.yml` | Conda environment used to run the analysis |
| `data/samples.csv` | Sample metadata: group, cohort, site, month, donor, QC flag |
| `data/signature_scores.csv` | Five published TB signature scores per sample |
| `data/counts_*.csv` | Raw gene counts, used to compute the IFN-α score and check BATF2 |
| `data/hallmark_2020.gmt` | MSigDB Hallmark gene sets |

## Methods at a glance

- Each outcome is standardized within cohort against that cohort's baseline healthy controls.
- The likelihood is normal, with cohort-specific intercepts, TB and diabetes effects, and residual SDs.
- The TB × diabetes interaction is modeled three ways: complete, no and partial pooling. The hierarchical version is non-centered.
- Priors are weakly informative, checked with a prior predictive check, plus a sensitivity analysis on the between-cohort SD τ (Half-Normal(0.5), Half-Cauchy(1), Half-Normal(0.15)).
- Treatment response uses a growth model with random intercepts and slopes per patient. False alarms are assessed with a Bayesian logistic model.
- Models are fit with PyMC (NUTS). Checks include R-hat, ESS, divergences, posterior predictive checks and PSIS-LOO.

## Reproducing the analysis

```bash
conda env create -f environment.yml
conda activate bayes-tb
```

Open `report.ipynb` with the `bayes-tb` kernel and run all cells. All MCMC fits together take about 20–30 minutes on a laptop.

To render the PDF, install [Quarto](https://quarto.org) and run:

```bash
quarto install tinytex     # first time only
quarto render report.ipynb --to pdf
```

### Troubleshooting

- **`AttributeError: module 'matplotlib.style' has no attribute 'core'` when importing PyMC.** The optional `arviz-plots` package is incompatible with newer matplotlib. Remove it with `conda remove -n bayes-tb --force arviz-plots`.
- **Kernel crashes on Windows.** The first code cell puts the environment's DLL folder first on `PATH`. If VS Code still crashes, start it from an activated Anaconda Prompt (`conda activate bayes-tb`, then `code .`).

## Data

The data are a harmonized compilation by Z. Javed, *TB-Diabetes Blood RNA-seq: India, Brazil, TANDEM*, Kaggle, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). They are derived from two public NCBI GEO studies:

- **GSE181143 (MSTDI).** Queiroz, Vinhaes et al. (2023), *Scientific Reports* 13:7769.
- **GSE114192 (TANDEM).** Eckold et al. (2021), *Clinical Infectious Diseases* 72(1):69–78.
# Diabetes---TB-Analysis