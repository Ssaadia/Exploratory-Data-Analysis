# Smoking and Stroke Risk Analysis

## Overview

This project presents a structured exploratory and analytical study of the relationship between smoking status and stroke outcome using patient level health data. The analysis applies data cleaning, feature transformation, exploratory data analysis, grouped comparison, correlation assessment, treatment effect estimation, and statistical testing to examine whether smoking is associated with a higher observed likelihood of stroke.

The notebook is designed as an applied data analytics case study that demonstrates practical capability in preparing real world tabular data, identifying meaningful patterns, interpreting observational results with caution, and communicating findings in a clear and evidence oriented manner.

## Project Objective

The primary objective of this project is to assess the observed association between smoking status and stroke incidence while highlighting the importance of confounding, subgroup differences, and sampling bias in health related observational data.

## Analytical Scope

The project covers the following analytical stages:

1. Data cleaning and preprocessing  
2. Removal of irrelevant variables and incomplete observations  
3. Transformation of categorical variables into numerical form for analysis  
4. Exploratory data analysis across selected patient groups  
5. Correlation analysis of key numeric variables  
6. Estimation of the average treatment effect of smoking  
7. Subgroup level comparison to examine heterogeneity in effects  
8. Discussion of confounding and Simpson’s paradox  
9. Statistical significance testing  
10. Comparison between original and biased samples to illustrate inference risk

## Dataset

The dataset contains patient level demographic, lifestyle, and clinical variables relevant to stroke analysis. These include age, gender, hypertension, heart disease, marital status, work type, residence type, average glucose level, body mass index, smoking status, and stroke outcome.

If the dataset is included in the repository, place it in the following location:

`data/strokes.csv`

If the dataset is not included in the repository, the notebook can still be reviewed as a demonstration of analytical workflow and methodology. To execute the notebook fully, add the dataset to the `data/` folder using the filename shown above.

## Methodology

The notebook follows a structured workflow beginning with data cleaning and preparation. Irrelevant identifiers are removed, rows with unknown smoking status are excluded, selected categorical variables are converted to numerical representation, and missing values are handled to support consistent downstream analysis.

Following preprocessing, the analysis explores differences in stroke outcomes between smokers and non smokers across selected groups. Visual summaries and grouped comparisons are used to identify patterns and possible heterogeneity. Correlation analysis is then applied to examine broader relationships among numeric variables.

The notebook also estimates the average treatment effect of smoking under observational assumptions and compares aggregate and subgroup level patterns. This is complemented by discussion of confounding, Simpson’s paradox, and the effect of biased sampling on interpretation. A statistical test is then used to assess whether observed differences are likely to be meaningful.

## Key Analytical Themes

This project is particularly valuable because it goes beyond simple descriptive analysis and engages with important analytical questions that commonly arise in real world data work. These include:

- the difference between association and causal interpretation  
- the role of confounding in observational datasets  
- the effect of subgroup imbalance on aggregate conclusions  
- the importance of checking whether overall trends remain consistent across groups  
- the need to interpret apparent treatment effects with analytical caution  

## Skills Demonstrated

This project demonstrates capability in:

- Python based data analysis  
- data cleaning and preprocessing  
- handling categorical and missing data  
- exploratory data analysis  
- grouped statistical comparison  
- correlation analysis  
- treatment effect estimation  
- interpretation of observational data  
- statistical reasoning and evidence based reporting  
- Jupyter Notebook based reproducible analytical workflow  

## Tools and Libraries

- Python  
- Jupyter Notebook  
- pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- SciPy  

## Key Outputs

Project outputs may be saved in the following structure:

```text
outputs/
├── data/
├── figures/
└── tables/


How to Run
Clone or download the repository.
Place the dataset in the data/ folder as strokes.csv.
Open the notebook in Jupyter Notebook, JupyterLab, or VS Code.
Run the cells sequentially to reproduce the analysis.
Why This Project Matters

This project reflects practical analytical development in an area that is highly relevant to public health, policy support, monitoring, and evidence based decision making. It demonstrates the ability to work with imperfect real world data, derive interpretable findings, and communicate conclusions responsibly in settings where data quality, bias, and context matter.

Such capabilities are directly relevant to data analytics, research, monitoring and evaluation, digital transformation, and decision support roles across public institutions, development organizations, and international agencies.

Portfolio Note

This notebook forms part of a broader portfolio in exploratory data analysis, machine learning preparation, and applied analytics. It represents not only technical execution, but also the development of disciplined analytical judgment in interpreting non experimental data.

Author

Saadia
Senior IT and Data Analytics Professional
Aspiring Data Scientist with interests in Python, SQL, Power BI, machine learning, AI enabled analysis, and evidence based decision support