# Cricket Performance Analysis

## Overview

This project presents a structured exploratory analysis of cricket match data with the aim of examining team performance, toss related outcomes, seasonal trends, player impact, and victory margins. The notebook applies data cleaning, season standardization, text correction, grouped comparison, and visual analysis to generate interpretable insights from match level records across multiple teams and seasons.

Rather than relying only on raw win counts, the analysis evaluates performance through multiple perspectives, including total wins, win rates, toss to match win relationships, seasonal comparison between selected teams, player of the match contributions, and margin based indicators of match dominance. This makes the project a strong sports analytics case study and demonstrates how structured historical data can be transformed into evidence based performance insight.

## Project Objective

The primary objective of this project is to analyze cricket performance patterns at both team and player level through a clear, reproducible, and decision oriented exploratory data analysis workflow. The project also aims to distinguish between simple descriptive summaries and more reliable comparative evaluation by incorporating match exposure, win rates, and contextual interpretation.

## Why This Project Matters

Sports data is particularly valuable for analytics because performance outcomes are shaped by multiple interacting factors, including frequency of play, toss outcomes, opposition, player contributions, and match specific conditions. As a result, meaningful evaluation requires more than surface level summaries.

This project demonstrates the ability to move beyond basic counts and produce a more disciplined analytical assessment of performance. The methods used here are relevant not only in sports analytics, but also in broader domains where performance monitoring, comparative analysis, trend evaluation, and evidence based reporting are required. These are highly transferable capabilities for data analytics, research support, monitoring, and decision support roles.

## Analytical Scope

This project includes the following analytical stages:

1. Dataset loading and initial inspection  
2. Data cleaning and missing value handling  
3. Season standardization and column renaming  
4. Text correction in player and team names  
5. Team wise total win analysis  
6. Relationship between toss winning and match winning  
7. Team comparison using win rates  
8. Identification of teams with more than 100 wins  
9. Determination of the most reliable top performing team using match thresholds  
10. Pakistan versus India seasonal performance comparison  
11. Victory margin analysis by runs and wickets  
12. Pakistan player of the match analysis  
13. Recent performance trend analysis  
14. Export of cleaned data, summary tables, and figures for reuse in reporting  

## Dataset

The dataset used in this project contains cricket match level information across multiple teams and seasons. It includes variables related to season, competing teams, toss winner, match winner, player of the match, and victory margins by runs and wickets.

### Expected dataset location

If the dataset is included in the repository, place it in the following location:

`data/cricket_data.csv`

If the dataset is not included, the notebook may still be reviewed as a demonstration of analytical workflow and methodology. To run the notebook fully, add the dataset file to the `data/` folder using the filename shown above.

## Methodology

The notebook begins with an initial inspection of the dataset in order to understand its structure, dimensions, completeness, and variable types. This is followed by cleaning steps such as duplicate removal, missing value treatment, trimming of inconsistent text entries, standardization of the `Season` field, and renaming of columns to improve readability and consistency. The dataset index is then reset and labeled as `Match ID` to provide a structured match level reference.

Once the dataset has been prepared, the analysis examines team performance using both raw win counts and adjusted win rates. This distinction is important because teams may differ substantially in the number of matches they have played. The notebook therefore computes total wins, matches played, and win rate in order to support fairer comparison across teams.

The project also evaluates the relationship between toss outcomes and match results, exploring whether teams that win the toss are more likely to win the match. This is complemented by a filtered comparison of stronger teams, particularly those with substantial win totals, to reduce distortion arising from small sample sizes or uneven match exposure.

Additional sections focus on Pakistan specific performance, including comparison with India across seasons, player of the match trends, and opponent patterns. Finally, the notebook analyzes victory margins by runs and wickets to provide insight into match dominance and recent performance distribution.

## Key Analytical Themes

This project highlights several important analytical themes:

- the limitation of raw win counts as a standalone measure of team quality  
- the value of win rate based comparison for fairer performance evaluation  
- the potential influence of toss outcomes on match results  
- the importance of player level contributions in understanding success  
- the usefulness of seasonal and margin based analysis for identifying broader trends  
- the need to interpret sports data with context rather than relying on a single metric  

## Skills Demonstrated

This project demonstrates capability in:

- Python based exploratory data analysis  
- data cleaning and preprocessing  
- missing value handling  
- season and text standardization  
- grouped aggregation and performance comparison  
- win rate and ratio based evaluation  
- sports analytics interpretation  
- data visualization  
- export of reporting ready outputs  
- Jupyter Notebook based reproducible analytical workflow development  

## Tools and Libraries

- Python  
- Jupyter Notebook  
- pandas  
- NumPy  
- Matplotlib  
- Seaborn  

## Key Outputs

The project is structured to save reusable outputs in an organized format. These may include:

### Data
- cleaned cricket dataset  

### Tables
- team wins summary  
- toss to match win summary  
- team toss to match win rate summary  
- teams with more than 100 wins  
- team summary with matches played, wins, and win rate  
- reliable team summary based on minimum match threshold  
- Pakistan and India seasonal comparison tables  
- player of the match summaries  
- victory margin summaries  

### Figures
- total wins by team  
- toss winner versus match winner  
- team wise toss to match win rate  
- teams with more than 100 wins  
- team win rate  
- reliable team win rate  
- matches played by team  
- wins versus win rate comparison  
- seasonal performance visualizations  
- player impact visualizations  
- victory margin visualizations  

## Repository Structure

```text
04_cricket_performance_analysis/
├── cricket_performance_analysis.ipynb
├── README.md
├── data/
│   └── cricket_data.csv
└── outputs/
    ├── data/
    │   └── cricket_cleaned.csv
    ├── figures/
    └── tables/


How to Run
Clone or download this repository.
Place the dataset in the data/ folder as cricket_data.csv.
Open the notebook in Jupyter Notebook, JupyterLab, or VS Code.
Run the cells sequentially to reproduce the analysis and outputs.
Example Analytical Questions Addressed

This project helps answer questions such as:

Which teams have the highest total number of wins?
Which teams have the strongest win rates after accounting for matches played?
Does winning the toss improve the probability of winning the match?
Which teams remain top performers when only stronger teams are compared?
How has Pakistan performed relative to India across seasons?
Which Pakistan players most frequently received player of the match awards?
Which teams were most frequently defeated by Pakistan?
What do win margins reveal about team dominance and recent trends?
Professional Value

This project reflects the ability to transform raw sports data into a disciplined analytical workflow that combines data preparation, standardization, grouped comparison, visual interpretation, and evidence based reasoning. It demonstrates not only technical execution, but also analytical maturity in questioning simplistic conclusions and applying more reliable performance measures where appropriate.

The workflow and reporting style used in this notebook are directly relevant to data analytics, performance monitoring, research support, sports analytics, and evidence based decision support roles. More broadly, the project illustrates the ability to convert a real world dataset into clear, structured, and reporting ready insight.

Key Learning Value

A particularly important strength of this project is that it separates descriptive counts from more meaningful comparative indicators. For example, the notebook recognizes that a team with the highest total wins is not necessarily the strongest team if it has played substantially more matches than others. Similarly, it treats toss related outcomes as one explanatory factor rather than a complete measure of team quality. This reflects good analytical judgment and strengthens the credibility of the conclusions.

Conclusion

This project demonstrates a structured and analytically sound approach to cricket performance evaluation by moving beyond simple match counts and examining team success through multiple lenses, including total wins, win rates, toss related outcomes, seasonal comparison, player impact, and victory margins. The analysis shows that raw win totals alone are not sufficient to identify the strongest teams, as they may be influenced by differences in match exposure, whereas adjusted win rate based comparisons provide a more reliable indicator of competitive strength. At the same time, toss related analysis suggests that winning the toss may provide a meaningful advantage, but it should not be treated as a complete explanation of team performance.

More importantly, this notebook reflects the ability to transform raw sports data into a disciplined analytical workflow that combines data cleaning, grouped comparison, visualization, and evidence based interpretation. Overall, the project highlights the kind of technical rigor, analytical maturity, and reporting discipline that is highly valuable for data analytics, research support, performance analysis, and decision support roles.

Author

Saadia
Senior IT and Data Analytics Professional
Aspiring Data Scientist with interests in Python, SQL, Power BI, machine learning, sports analytics, AI enabled analysis, and evidence based decision support