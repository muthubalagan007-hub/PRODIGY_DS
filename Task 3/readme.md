# Social Media Sentiment Analysis (PRODIGY_DS_04)

Prodigy InfoTech Data Science Internship, Task 4: analyze and visualize sentiment
patterns in social media data to understand public opinion about brands.

## Dataset
`twitter_training.csv`: tweets about 32 brands and games, each labelled Positive,
Negative, Neutral or Irrelevant.

## Tool
Power BI Desktop

## Steps
1. Loaded the CSV and renamed the columns to id, brand, sentiment and text.
2. Trimmed the text and removed empty rows.
3. Removed duplicate IDs to count each post once (12,447 posts).
4. Built a column chart of overall sentiment and a 100% stacked bar chart by brand.

## Key findings
- Negative is the largest group (30.2%), then Positive (27.9%), Neutral (24.5%)
  and Irrelevant (17.4%).
- Assassin's Creed is mostly positive.
- Madden NFL is mostly negative, followed by NBA 2K and FIFA.

## Files
- `sentiment_analysis.pbix`: Power BI report
- `dashboard.png`: screenshot of the report

![Dashboard](dashboard.png)
