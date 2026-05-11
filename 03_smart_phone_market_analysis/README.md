# Smartphone Market Analysis and Selection

## Overview

This project presents a structured exploratory and decision oriented analysis of smartphone market data. The notebook applies data cleaning, missing value treatment, feature standardization, user requirement based filtering, weighted scoring, and comparative analysis to identify smartphones that best satisfy defined performance and budget preferences.

Rather than relying on informal product comparison, the analysis uses a reproducible data driven framework to evaluate smartphones across multiple criteria, including price, battery capacity, processor brand, operating system, and selected hardware specifications. The result is a practical recommendation workflow that demonstrates how structured product data can support consumer decision making and market insight generation.

## Project Objective

The primary objective of this project is to develop an analytical framework for smartphone selection by combining exploratory data analysis with preference based ranking and filtering logic. The project also aims to extract broader market level insights related to processor popularity, operating system distribution, price patterns, and quality related trade offs.

## Why This Project Matters

Smartphone purchasing decisions often involve trade offs among affordability, performance, battery life, software ecosystem, and hardware configuration. In such settings, data analytics can provide a more transparent and reliable basis for comparing alternatives. This project demonstrates how raw product specification data can be transformed into a practical decision support model that improves comparability and strengthens recommendation quality.

The analytical approach used here is relevant not only for product recommendation scenarios, but also for broader applications in consumer analytics, business intelligence, market segmentation, and evidence based decision support.

## Analytical Scope

This project includes the following stages:

1. Dataset loading and initial inspection  
2. Data quality assessment and missing value handling  
3. Column renaming and feature standardization  
4. Boolean conversion and structural cleanup  
5. Dataset indexing and organization  
6. User requirement based filtering by budget range  
7. Preference weighted scoring of shortlisted phones  
8. Processor and operating system analysis  
9. Ranking and shortlisting of top candidate phones  
10. Cheapest option identification among top ranked devices  
11. Comparative assessment of Android and iOS pricing  
12. Threshold based analysis of lower priced, lower battery phones and fault probability  

## Dataset

The dataset used in this project contains smartphone level information across a range of brands and technical specifications. It includes variables related to model name, brand name, price, battery capacity, number of cores, screen size, refresh rate, RAM capacity, operating system, processor brand, and product fault status.

If the dataset is included in the repository, place it in the following location:

`data/smartphones.csv`

If the dataset is not included, the notebook may still be reviewed as a demonstration of methodology and analytical workflow. To execute the notebook fully, add the dataset to the `data/` folder using the filename shown above.

## Methodology

The notebook begins with a review of dataset structure, followed by handling of missing values through mean based imputation for numeric variables and deletion of remaining incomplete records where appropriate. Column names are standardized for clarity, non essential fields are removed, and boolean variables are converted into numeric format to support analysis.

Once the dataset has been cleaned, smartphones are filtered according to a defined price range representing user budget constraints. A weighted scoring model is then applied to rank phones based on selected features and preference values. The shortlisted phones are further analyzed by operating system and processor brand, allowing identification of popular processor categories and narrowing of recommendations to Android devices with the most common processor brand.

The analysis also includes a comparison of top ranked phones, identification of the lowest priced option among the final shortlist, and a threshold based assessment of whether lower priced phones with lower battery capacity may be more likely to exhibit known faults.

## Key Analytical Themes

This project highlights several important analytical themes:

- the role of structured preprocessing in improving data usability  
- the value of multi criteria scoring for product selection  
- the importance of balancing affordability with feature quality  
- the usefulness of grouped summaries for operating system and processor analysis  
- the potential trade off between lower price points and product reliability  

## Skills Demonstrated

This project demonstrates capability in:

- Python based exploratory data analysis  
- data cleaning and preprocessing  
- missing value treatment  
- feature standardization  
- filtering and rule based data selection  
- weighted scoring and ranking  
- grouped aggregation and pivot table analysis  
- visualization for recommendation support  
- interpretation of product level and market level insights  
- Jupyter Notebook based reproducible workflow development  

## Tools and Libraries

- Python  
- Jupyter Notebook  
- pandas  
- NumPy  
- Matplotlib  

## Key Outputs

The project can be structured to save reusable outputs in a professional format, including:

- processed smartphone dataset  
- data quality and missing value summaries  
- processor and operating system summaries  
- ranked shortlist of top phones  
- cheapest shortlisted phone  
- threshold based fault analysis summaries  
- visualizations supporting processor distribution, ranking, and recommendation outputs  

## Repository Structure

```text
03_smartphone_market_analysis/
├── Smartphone_Market_Analysis_and_Selection.ipynb
├── README.md
├── data/
│   └── smartphones.csv
└── outputs/
    ├── data/
    ├── figures/
    └── tables/

How to Run
Clone or download this repository.
Place the dataset in the data/ folder as smartphones.csv.
Open the notebook in Jupyter Notebook, JupyterLab, or VS Code.
Run the cells sequentially to reproduce the analysis and shortlisted results.
Professional Value

This project reflects the ability to transform raw consumer product data into a structured analytical workflow that supports recommendation oriented decision making. It demonstrates not only technical execution in data preprocessing and analysis, but also practical analytical judgment in combining business rules, feature preferences, scoring logic, and comparative interpretation.

Such capabilities are directly relevant to data analytics, business intelligence, decision support, market analysis, and digital product evaluation roles. The project also shows strong potential for extension into dashboard development, recommendation systems, and user preference modeling.

Conclusion

This project demonstrates that smartphone selection can be significantly improved through a structured and evidence based analytical approach. By combining preprocessing, feature based filtering, weighted scoring, processor and operating system analysis, and threshold based quality assessment, the notebook produces practical, interpretable, and recommendation ready outputs. Overall, it reflects strong capability in turning raw specification data into meaningful insights and decision support tools, which is a highly valuable skill in modern analytics driven environments.

Author

Saadia
Senior IT and Data Analytics Professional
Aspiring Data Scientist with interests in Python, SQL, Power BI, machine learning, AI enabled analysis, and evidence based decision support
