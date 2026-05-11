# Adult Income Exploratory Data Analysis

## Overview

This project presents a structured exploratory data analysis of the Adult Income dataset, with the objective of examining how demographic, educational, and socioeconomic characteristics relate to income classification. The analysis applies data cleaning, missing value handling, feature engineering, grouped comparison, correlation analysis, and visualization to identify meaningful patterns within the data.

The notebook is designed as a professional analytics case study that demonstrates practical capability in preparing raw tabular data, conducting evidence based exploratory analysis, and generating interpretable insights that can support reporting, downstream modeling, and data driven decision making.

## Project Objective

The primary objective of this project is to analyze the relationship between adult income classification and selected demographic, educational, occupational, and work related variables through a clear and reproducible exploratory data analysis workflow.

## Why This Project Matters

Understanding the factors associated with income is important for socioeconomic analysis, labor market understanding, workforce planning, and evidence based policy support. This project reflects the ability to convert raw structured data into a disciplined analytical workflow, identify patterns of practical significance, and communicate findings in a clear and professional manner.

Such skills are directly relevant to data analytics, research support, monitoring, reporting, digital transformation, and evidence based decision support roles across public institutions, development organizations, and international agencies.

## Analytical Scope

This project includes the following stages:

1. Dataset loading and inspection  
2. Data type review and conversion  
3. Target variable preparation  
4. Column cleaning and standardization  
5. Missing value analysis and treatment  
6. Group based imputation of incomplete observations  
7. Feature engineering through derived variables  
8. Correlation analysis of numerical features  
9. Numerical feature analysis in relation to income  
10. Categorical feature analysis in relation to income  
11. Export of analytical outputs for reporting and reuse  

## Dataset

This project uses the Adult Income dataset, which contains demographic and socioeconomic variables such as age, education, occupation, marital status, workclass, capital gain, capital loss, hours worked per week, relationship status, gender, and income classification.

If the dataset is included in the repository, place it in the following location:

`data/adults.csv`

If the dataset is not included, the notebook may still be reviewed as a demonstration of methodology and analytical workflow. To run the notebook fully, add the dataset file to the `data/` folder using the filename shown above.

## Methodology

The analysis begins with data inspection, type correction, and target variable preparation to ensure consistency in downstream processing. Column names are standardized, categorical text values are cleaned, and missing values are identified and treated using a structured approach. Where appropriate, imputation is applied using grouped logic to preserve analytical usefulness while minimizing unnecessary data loss.

Following preprocessing, the notebook explores the relationship between income and both numerical and categorical features. Correlation analysis is used to examine numerical associations, while grouped summaries and visualizations are used to compare average income patterns across education, occupation, marital status, workclass, gender, and relationship categories. Key outputs are then saved in a reusable format for reporting and future analysis.

## Key Analytical Themes

This project highlights several important analytical themes:

- the importance of clean and consistent preprocessing before analysis  
- the effect of education and occupation on income outcomes  
- the relevance of work patterns and capital related variables in income differentiation  
- the value of grouped comparison for revealing demographic and socioeconomic patterns  
- the importance of structuring outputs for reproducibility and further reporting  

## Skills Demonstrated

This project demonstrates capability in:

- Python based exploratory data analysis  
- data cleaning and preprocessing  
- handling missing and categorical data  
- feature engineering  
- grouped aggregation and summary analysis  
- correlation analysis  
- data visualization  
- preparation of reporting ready outputs  
- Jupyter Notebook based reproducible workflow development  

## Tools and Libraries

- Python  
- Jupyter Notebook  
- pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- SciPy  

## Key Outputs

The project is designed to save reusable outputs in a structured format, including processed data, summary tables, and visualizations.

### Example outputs
- processed dataset
- missing value summary
- correlation matrix
- average income by education
- average income by workclass
- average income by marital status
- average income by occupation
- average income by gender
- average income by relationship status
- exported figures for reporting and presentation

## Repository Structure

```text
02_adult_income_analysis/
├── adult_income_exploratory_data_analysis.ipynb
├── README.md
├── data/
│   └── adults.csv

└── outputs/
    ├── data/
    ├── figures/
    └── tables/



How to Run
Clone or download this repository.
Place the dataset in the data/ folder as adults.csv.
Open the notebook in Jupyter Notebook, JupyterLab, or VS Code.
Run the cells sequentially to reproduce the analysis and outputs.
Professional Value

This project reflects the ability to move beyond simple descriptive work and build a disciplined analytical workflow that combines data preparation, structured exploration, evidence based interpretation, and reusable outputs. It demonstrates practical readiness for roles that require careful handling of structured datasets, analytical clarity, and professional reporting standards.

The project also illustrates the capacity to transform raw data into actionable insight, which is an essential capability for data analytics, research, monitoring, and decision support functions in both corporate and development oriented environments.

Conclusion

This analysis demonstrates that income distribution is meaningfully associated with educational attainment, occupational profile, marital status, age, working hours, and capital related variables. More importantly, the project reflects strong practical capability in converting raw socioeconomic data into a well structured analytical workflow that produces interpretable, reporting ready results. Overall, it highlights technical discipline, analytical reasoning, and evidence based communication skills that are highly relevant to advanced data analytics, research support, and decision support roles.

Author

Saadia
Senior IT and Data Analytics Professional
Aspiring Data Scientist with interests in Python, SQL, Power BI, machine learning, AI enabled analysis, and evidence based decision support