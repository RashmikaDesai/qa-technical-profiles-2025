# Automation-Related Technical Profiles of QA/Test Respondents

Code and outputs for the Master's thesis *Automation-Related Technical Profiles of QA/Test Respondents: A Secondary Analysis of Public Developer Survey Data and Open-Access Software Testing Literature* (Master of Engineering in Computer Science, Gisma University of Applied Sciences, 2026).

The notebook compares respondents of the 2025 Stack Overflow Developer Survey who selected the role "Developer, QA or test" with all other respondents who reported a role. It looks at reported experience and technology use, and it checks how much an exploratory technical-profile score depends on scoring choices and missing answers.

The survey does not record manual-testing history or test automation performance. The results therefore describe reported technical exposure, not automation skill or readiness.

## Repository contents

```
README.md
requirements.txt
StackOverflow_2025_Technical_Profile.ipynb    full analysis, run from top to bottom
technical_profile_outputs/                    tables (CSV), figures (PNG) and reports created by the notebook
```

## Data

The survey data is not included in this repository. It can be downloaded from the official source:

- Results: https://survey.stackoverflow.co/2025
- Data files: https://github.com/StackExchange/Survey/tree/main/packages/archive/2025

The notebook needs `survey_results_public.csv`. The official ZIP file can also be used directly, and `survey_results_schema.csv` is read if it is available. The SHA-256 checksum of the file used for the thesis is stored in `technical_profile_outputs/dataset_provenance.json`.

The survey data is licensed under the [Open Database License (ODbL 1.0)](https://opendatacommons.org/licenses/odbl/1-0/). The engineered dataset in `technical_profile_outputs/` is derived from it and is shared under the same licence.

## How to run

**Google Colab**

1. Open Colab and upload the notebook (File → Upload notebook).
2. Select Runtime → Run all.
3. Upload the survey ZIP or `survey_results_public.csv` when the first cell asks for it.
4. All results are written to `technical_profile_outputs/` and packed into `stackoverflow_2025_technical_profile_outputs.zip`, which can be downloaded from the Files panel.

**Locally**

```
pip install -r requirements.txt
jupyter notebook StackOverflow_2025_Technical_Profile.ipynb
```

Place the survey CSV or ZIP in the same folder as the notebook before running it.

The analysis was run with Python 3.13, numpy 2.4.6, pandas 2.2.3, scipy 1.16.3, scikit-learn 1.6.1, statsmodels 0.15.0 and matplotlib 3.10.0. Fixed settings: random seed 42, 500 bootstrap resamples, Benjamini–Hochberg FDR at 0.05, and 5-fold stratified cross-validation.

## Analysis steps

| Notebook step | What it does | Thesis section |
|---|---|---|
| 1–2 | Imports, settings, data loading and integrity checks | 4.1 |
| 3 | Exact role filtering: 343 QA/test and 43,337 other respondents | 3.4, 4.2 |
| 4 | Experience variables, technology counts, corrected AI coding, three-state evidence (positive, negative, unknown) | 3.5 |
| 5 | Missing-data profile | 4.4 |
| 6 | Bootstrap confidence intervals for experience | 4.5 |
| 7 | Mann–Whitney U tests, rank-biserial effects, FDR correction | 4.6 |
| 8 | Programming-language shares with Wilson 95% intervals | 4.8 |
| 9 | 60 technology tests (chi-square, odds ratios, Cramér's V) | 4.9–4.12 |
| 10 | Spearman correlations within the QA/test group | 4.13 |
| 11 | AI-use check: current use, explicit non-use, missing | 4.14 |
| 12 | Four alternative score definitions | 4.15 |
| 13–14 | Experience groups (under 10 vs 10+ years) | 4.7 |
| 15 | Agreement between score definitions (Cohen's kappa) | 4.15 |
| 16A–16E | Indicator relevance, overlap, missing-data bounds, complete-case selection, alternative weights and thresholds | 3.5, 4.15 |
| 16–17 | Cross-validated logistic regression and coefficients | 4.16 |
| 18–19 | Saving outputs | – |

## Main results

- 49,191 responses; 43,680 with a valid role; 343 QA/test respondents (0.79%) and 43,337 others.
- 4 of 9 experience and technology-count comparisons were significant after FDR correction. QA/test respondents reported less coding experience (median 10 vs 14 years), less professional experience (8 vs 11 years) and fewer languages (5 vs 6), and their platform counts were distributed differently although the medians were equal. All effects were small (largest |r| = 0.219).
- 8 of 60 technology tests were significant. QA/test respondents had higher odds of reporting PyCharm, Microsoft SQL Server, IntelliJ IDEA, Maven, Notepad++ and Oracle, and lower odds of HTML/CSS and SQL. All had Cramér's V below 0.031.
- None of the 12 experience–technology correlations within the QA/test group remained significant after FDR correction.
- The higher-band share of the exploratory score was 55.39%–66.18% across the four original definitions, and 26.53%–73.47% across alternative weights and thresholds (lower-bound missing-data rule). Under the choice-gate rule, 105 of 343 bands could not be determined.
- The logistic model reached ROC AUC 0.668 (95% CI 0.636–0.695), average precision 0.0165 and balanced accuracy 0.628.

## Outputs and thesis tables/figures

| Thesis | File in `technical_profile_outputs/` |
|---|---|
| Table 2 | `table01_sample_construction.csv` |
| Table 3 | `table02_missing_data_profile.csv` |
| Table 4 | `table03_experience_bootstrap_ci.csv` |
| Table 5 | `table04_group_comparisons_fdr.csv` |
| Table 6 | `table11_experience_group_sample_summary.csv` |
| Table 7 | `table12_experience_group_proxy_comparisons_fdr.csv` (band tests: `table14b_experience_group_readiness_tests_fdr.csv`) |
| Table 8 | `table05_programming_languages_wilson_ci.csv` |
| Table 9 | `table06_significant_technology_differences.csv` (all tests: `all_60_technology_tests.csv`) |
| Table 10 | `table07_spearman_associations_fdr.csv` |
| Table 11 | `table08_proxy_sensitivity.csv` |
| Table 12 | `table09_proxy_agreement.csv` |
| Table 13 | `table10_cross_validated_model_performance.csv` |
| Section 4.15 | `proxy_pairwise_overlap_fdr.csv`, `proxy_weight_threshold_sensitivity.csv`, `proxy_missing_data_sensitivity.csv`, `proxy_complete_case_selection.csv` |
| Figure 1 | `figure01_continuous_effect_sizes.png` |
| Figure 2 | `figure06_experience_group_effect_sizes.png` |
| Figure 3 | `figure02_significant_technology_odds_ratios.png` |
| Figure 4 | `figure03_readiness_sensitivity.png` |
| Figure 5 | `figure04_cross_validated_roc_curve.png` |
| Figure 6 | `figure05_cross_validated_precision_recall_curve.png` |

Notes:

- The figure titles inside the PNG files use the notebook's own numbering. The table above gives the matching thesis figure.
- Some file names contain the word "readiness". This is the name of the original exploratory score bands, kept so the results can be compared with the earlier version. It is not a measure of automation readiness.
- `engineered_valid_role_dataset.csv` is stored compressed (`.csv.gz`) because of GitHub's file size limit. The notebook writes it uncompressed.
- `technical_report.json` summarises the sample, settings and main results in machine-readable form.

## Limitations

The data is self-reported and cross-sectional. One role label covers manual, automation and mixed testers, and the QA/test group is very small compared with the other roles. The exploratory score has no external criterion, so it should not be used to rank or select people.
