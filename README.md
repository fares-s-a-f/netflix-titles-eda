# Netflix Titles: Exploratory Data Analysis

An exploratory data analysis of the Netflix Movies and TV Shows dataset (about 8,800 titles), done with Python and pandas as an AI course project.

## Dataset
[Netflix Movies and TV Shows on Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)

## What I did
- Cleaned the data: filled missing director, cast and country values with "Unknown", dropped rows with missing rating, duration or date_added, and converted date_added to a date.
- Explored the data with four charts: movies vs TV shows, titles by year added, top 10 countries, and content ratings.
- Saved the cleaned data as netflix_cleaned.csv.

## Key findings
- Movies make up the larger share of the dataset.
- Titles added per year grew quickly after about 2014 and peaked around 2019.
- The United States is the most represented country, followed by India and the United Kingdom.
- TV-MA and TV-14 are the most common ratings.

These findings describe this dataset only, not Netflix's full catalog.

## Files
- main.ipynb: the analysis notebook
- netflix_cleaned.csv: the cleaned dataset

## Tools
Python, pandas, matplotlib
