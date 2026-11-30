# Obesity Levels and Lifestyle Analysis

This project explores recorded obesity categories, demographic characteristics and lifestyle habits using Python.

## Objectives

- Inspect the dataset and assess its quality.
- Summarize age, height, weight and gender distributions.
- Compare obesity-category percentages across lifestyle groups.
- Examine how exact duplicate records affect selected findings.

## Dataset

The dataset contains 2,111 records and 17 columns covering physical characteristics, eating habits and lifestyle information.

Approximately 77% of the records were generated synthetically using SMOTE, while 23% were collected through an online platform. The original data collection covered Mexico, Peru and Colombia.

Source: [UCI Machine Learning Repository](https://doi.org/10.24432/C5H31Z)

## Tools

- Python
- pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Analysis

The notebook includes:

- Missing-value and duplicate checks
- Descriptive statistics
- Obesity-category counts and percentages
- Demographic and lifestyle comparisons
- Charts and interpretation
- Duplicate sensitivity analysis

## Selected Findings

- No missing values were detected by pandas.
- The dataset contains 1,068 Male records and 1,043 Female records.
- There are 24 exact duplicate copies beyond their first occurrences.
- The mean recorded age is 24.31 years.
- The median recorded weight is 83 kg.
- Obesity Type I is the most frequent supplied category, with 351 records.

Exact duplicates were retained in the main analysis, with a separate comparison assessing the effect of excluding extra copies.

## How to Run

1. Download the notebook and CSV dataset.
2. Keep the CSV in the same folder as the notebook.
3. Install the required libraries:

   python -m pip install pandas numpy matplotlib notebook

4. Open the notebook in Jupyter.
5. Restart the kernel and run all cells from top to bottom.

Required dataset filename:

`ObesityDataSet_raw_and_data_sinthetic.csv`

## Limitations

Most records are synthetic, and category proportions were altered through class balancing. The results describe this dataset and should not be interpreted as population obesity prevalence.

Lifestyle comparisons show associations, not causes. Some groups are small, and survey-score groupings involve analytical choices. No medical diagnosis or predictive-performance claim is made.

## Dataset Credit

Mendoza Palechor, F., and de la Hoz Manotas, A. (2019).
Dataset for estimation of obesity levels based on eating habits and physical condition in individuals from Colombia, Peru and Mexico.
Data in Brief, 25, 104344.

https://doi.org/10.1016/j.dib.2019.104344

Dataset license: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Project Background

I began this project's initial inspection, expanded analysis, code and explanatory material and used AI assistance to review the code, organise the notebook, and refine the written explanations as part of a beginner Python learning project.
