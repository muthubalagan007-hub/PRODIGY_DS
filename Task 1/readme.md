# PRODIGY_DS: World Population Distribution

Task 1 of the Data Science Internship at Prodigy InfoTech.

## Task
Create a bar chart or histogram to visualize the distribution of a categorical or continuous variable.

## Tool
Power BI Desktop

## Dataset
World Bank "Population, total" (SP.POP.TOTL), from the [Prodigy InfoTech Task 1 dataset](https://github.com/Prodigy-InfoTech/data-science-datasets/tree/main/Task%201).

## Data preparation
The data was cleaned with Python (pandas) before loading into Power BI:

- Merged the population file with the country metadata on Country Code
- Removed aggregate rows such as "World" and "High income"
- Kept the 2024 population for 217 countries and economies

The result is in `population_2024_clean.csv`.

## Visualization
Bar chart of the number of countries and economies in each region (categorical variable).

![Countries per region](bar_chart.png)

## Observations
- Europe & Central Asia has the most countries and economies (58 of 217).
- Sub-Saharan Africa (48) and Latin America & Caribbean (42) come next.
- South Asia (6) and North America (3) have the fewest.
- Countries are unevenly spread across regions.
- The chart counts countries, not people: South Asia has few countries but a large population.

## Files
| File | Description |
|---|---|
| `population_2024_clean.csv` | Cleaned data |
| `Task1.pbix` | Power BI report |
| `bar_chart.png` | Screenshot of the chart |
