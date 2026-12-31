# Task 2: Titanic Data Cleaning and Exploratory Data Analysis

Task 2 of the Data Science Internship at Prodigy InfoTech.

## Task
Perform data cleaning and exploratory data analysis (EDA) on a dataset, explore the relationships between variables and identify patterns and trends.

## Tool
Power BI Desktop

## Dataset
`train.csv` from the [Kaggle Titanic dataset](https://www.kaggle.com/c/titanic) (891 passengers).

## Data cleaning
- Checked data types and removed duplicates on PassengerId
- Filled missing Age values with the median (28)
- Filled missing Embarked values with S (Southampton)
- Removed the Cabin column, which is mostly blank
- Added the columns Survival and Family Size, and the measure Survival Rate

## Visualizations
![Titanic dashboard](dashboard.png)

| # | Graph | Chart type |
|---|---|---|
| 1 | Survived vs died | Donut chart |
| 2 | Survival rate by gender | Clustered column chart |
| 3 | Survival rate by class | Clustered bar chart |
| 4 | Age distribution | Area chart |
| 5 | Survival rate by family size | Line chart |

## Observations
- About 38% of passengers survived.
- Women survived far more often than men (about 74% against 19%).
- First class had the highest survival rate (about 63%), followed by second (47%) and third (24%).
- Most passengers were young adults. Filling missing ages with 28 makes that age group look larger.
- Small families (2 to 4 people) survived more often than people travelling alone or in large families.

## Conclusion
Gender and passenger class were strongly related to survival. Family size also showed a clear pattern.

## Files
| File | Description |
|---|---|
| `train.csv` | Original data |
| `Task2.pbix` | Power BI report with the cleaning steps and charts |
| `dashboard.png` | Screenshot of the charts |
