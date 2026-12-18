# QA/Test technical profiles – Stack Overflow Developer Survey 2025

This repository contains the code and results for my Master's thesis "Automation-Related Technical Profiles of QA/Test Respondents" (Master of Engineering in Computer Science, Gisma University of Applied Sciences, 2026).

## What is in here

- `StackOverflow_2025_Technical_Profile.ipynb` – the full analysis notebook
- `technical_profile_outputs/` – the tables (CSV) and figures (PNG) created by the notebook
- `requirements.txt` – the Python packages I used

## Data

The survey data is not included. It can be downloaded from the official Stack Overflow page: https://survey.stackoverflow.co/2025 (data files: https://github.com/StackExchange/Survey/tree/main/packages/archive/2025). The survey data is licensed under ODbL 1.0, and the engineered dataset in the outputs folder is shared under the same licence.

## How to run

I ran the notebook in Google Colab:

1. Upload the notebook to Colab.
2. Click Runtime → Run all.
3. Upload the survey ZIP or `survey_results_public.csv` when the first cell asks for it.

All results are saved in `technical_profile_outputs/`.

To run it locally, install the packages with `pip install -r requirements.txt` and put the survey file in the same folder as the notebook.

## Main steps in the notebook

- filtering the QA/test respondents (343) and the other role-labelled respondents (43,337)
- comparing experience and technology use (Mann–Whitney tests, chi-square tests, FDR correction)
- testing different versions of the technical-profile score and different missing-data rules
- a cross-validated logistic regression model
- the known-groups validation with seven job roles (Section 4.17 of the thesis)

## Notes

- `engineered_valid_role_dataset.csv.gz` is compressed because GitHub does not accept very large files.
- The file and figure numbers come from the notebook and are not the same as the table and figure numbers in the thesis.
- Some file names contain the word "readiness" because they keep the names of the original score bands.
