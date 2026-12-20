---
title: "psmetrics (R package)"
date: 2026-01-12
summary: "Propensity score resemblance metrics for original and synthetic data: computes pMSE, SPECKS and PO50 in one call with `evaluate_synthetic()`. Code for the paper's simulations is archived on Zenodo."
tags: [R package]
links:
  - type: code
    label: GitHub
    url: https://github.com/abhNora/psmetrics
  - type: dataset
    label: Zenodo
    url: https://zenodo.org/records/18223590
---

**psmetrics** is an R package that implements three propensity score-based resemblance metrics for synthetic data: pMSE, SPECKS and PO50. `evaluate_synthetic()` computes all three in a single call.

Install from GitHub:

```r
remotes::install_github("abhNora/psmetrics")
```

The code that reproduces the simulations and case study of the paper *Propensity score resemblance metrics for synthetic tabular data* is archived on [Zenodo](https://zenodo.org/records/18223590) (psr-metrics-validation v1.0.0).
