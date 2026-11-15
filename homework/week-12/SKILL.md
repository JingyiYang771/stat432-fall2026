---
name: unsupervised-clustering-report
description: "Explore clustering methods, select one without class-label information, and create a one-page report. Load only when explicitly invoked by name."
---

# Unsupervised clustering report

Use this skill only when explicitly invoked as
`$unsupervised-clustering-report`; do not activate it implicitly.
Obtain the data path, observation unit, fitting variables, identifier,
optional interpretation labels, and output path from the invocation.
Do not hard-code a dataset, variable names, or expected outcome.

## Analysis

1. Validate the observation-by-feature matrix, identifiers, numeric types,
   missingness, constant features, and existing preprocessing. Exclude
   identifiers and interpretation labels from every fitting, tuning,
   feature-selection, and method-selection decision. Do not inspect class
   labels until the final clustering is frozen.
2. Explain transformations, imputation, scaling, distance, and any feature
   filtering. Avoid logging already transformed or negative measurements.
   Standardize numeric variables when equal feature weighting is sensible;
   justify alternatives. If reducing dimensions for fitting, choose the
   retained dimension without labels and disclose the retained variation.
3. Actually fit at least three distinct clustering algorithms: K-means,
   agglomerative hierarchical clustering, and spectral clustering are
   suitable defaults. An embedding alone is not a clustering algorithm.
   Explore a feasible range of cluster counts (for example 2 through 6,
   restricted by sample size), multiple K-means starts, hierarchical
   linkages compatible with the distance, and spectral affinity scales or
   neighborhood sizes. Set and record random seeds and parameter grids.
4. State the comparison rule before evaluating candidates. Compare
   separation using silhouette in a common, justified feature/distance
   space, cluster sizes, and robustness. Quantify stability by repeatedly
   subsampling observations, refitting preprocessing and clustering, and
   comparing with the full-data partition on shared observations using
   adjusted Rand index (ARI). Record replicate count and sampling fraction.
   This is resampling agreement, not predictive accuracy. Flag singleton,
   tiny, disconnected, or unstable solutions. Prefer stable separation and
   fewer clusters when differences are negligible; do not force convincing
   clusters when evidence is weak. Never tune by known class agreement.
5. Freeze one method, its preprocessing, parameters, and cluster count.
   Only then use optional external labels for interpretation. Preserve
   code, software versions, data provenance, candidate diagnostics, and
   selected memberships separately for reproducibility.

## Report and verification

Limit the generated analysis report to **one printed page, including all
text, figures, captions, and tables**. Present clustering results from
**only one selected method**. Briefly name the other algorithms and the
selection criteria, but do not show their assignments, clustering plots,
or result tables. Keep candidate diagnostics outside the report.

State the data dimensions, preprocessing, chosen method and parameters,
selection rationale, and key separation/stability evidence. Show a legible
selected-cluster visual: a labeled dendrogram, a compact heatmap, or a PCA
scatterplot colored by the final partition. For a projection, identify it
as a display and give explained variation; do not imply that two axes
show all fitted information. Summarize group sizes and salient patterns;
if external labels are supplied, describe correspondence and exceptions
without treating clusters as diagnoses or validated biological subtypes.
Discuss weak separation, small samples, preprocessing sensitivity, and
other material limitations supported by the actual analysis.

Render the final PDF or print-preview the self-contained HTML. Verify that
the entire analysis fits on page 1, all values match saved outputs, and
only the selected method's clustering results appear. When a complete
skill appendix is requested, start it after a hard page break; the appendix
is outside the one-page analysis limit.
