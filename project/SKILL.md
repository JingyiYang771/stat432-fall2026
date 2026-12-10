---
name: svm-analysis
description: Prepare data, fit and evaluate support vector machine classifiers, and interpret the results. Use only when explicitly invoked by name.
---

# SVM classification workflow

## Data preparation

- Get the dataset, target, predictors, and any required coding, splits, or error metric
  from the invocation. Check class counts, feature types, missingness, duplicates, and
  potential leakage, linearity. Explain whether the sample size, class balance, and feature
  representation support an SVM analysis.
- Use the supplied splits when available. Otherwise, use seeded stratified splits for
  independent observations, group-aware splits for related observations, or chronological
  splits for time-dependent data. Keep any test set out of preprocessing, tuning, and
  model selection.
- Build a pipeline that imputes missing predictors, encodes categories, and scales
  numeric features as needed. Fit each learned step on the training portion of each fold.

## Fitting and evaluation

- Justify the candidate kernels from the training data. Consider a linear kernel as
  a baseline and an RBF kernel when a nonlinear boundary is plausible. Tune the
  regularization cost (C) for each kernel and the RBF scale (gamma or equivalent).
- Compare candidates on the same cross-validation folds. Use mean misclassification
  rate or mean RMSE. When class imbalance or error costs matter, choose a suitable
  primary metric before tuning and still report the mean misclassification rates.
  Record the folds, seed where applicable, and candidate settings.
- Select the best setting on the primary metric and favor a simpler fit when
  performance is comparable. Refit the full pipeline on all training data and evaluate
  once on the reserved test set when available using RMSE or MAE. Without a test set, use nested
  cross-validation when feasible, repeating the full selection procedure within
  each outer training fold. Otherwise, report the tuning scores as model-selection
  evidence and state the limitation.
- There should be 10 in total models checked in cross-validation.

## Interpretation and file output

- Report the selected kernel and settings, key scores, and why the evidence supports
  the choice. Compare with a simple baseline on the same evaluation split. Interpret
  error patterns using a confusion matrix or per-class metrics where appropriate.
  Discuss variability and limits on generalization. If interpreting features, explain how scaling
  and encoding affect linear weights and describe nonlinear effects with model diagnostics.
- Add the full written analysis and runnable code directly to the file the user selects
  or names. If no destination is clear, ask which file to edit. Use the requested
  insertion point or append a new section while preserving existing content.
- Include all code needed to reproduce the results, from data loading through evaluation,
  and the code that generates the tuning figure and results table. Show candidate settings
  and mean CV misclassification rates or mean CV RMSE results, and label scores by their evaluation split.
- Match the file format. Use executable cells or chunks where supported, code blocks in
  prose documents, or comments for explanations in scripts. Verify that the added code
  runs and the written results match its output.
