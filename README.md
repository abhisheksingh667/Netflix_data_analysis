# Netflix Data Analysis 📺

## Project Overview

This project focuses on Exploratory Data Analysis (EDA) of the Netflix Movies and TV Shows dataset using Python. The objective is to clean the data, handle missing values, analyze content trends, and uncover meaningful insights through visualizations.

The project demonstrates practical skills in Data Cleaning, Data Analysis, Data Visualization, and Data Storytelling using Pandas, NumPy, Matplotlib, and Seaborn.

---

## Objectives

- Clean and preprocess the Netflix dataset
- Handle missing values and duplicate records
- Analyze Netflix content by country
- Compare Movies vs TV Shows
- Explore content growth trends over time
- Identify top genres and ratings
- Generate insights through visualizations

---

## Dataset

Source: Netflix Movies and TV Shows Dataset (Kaggle)

The dataset contains information about Netflix content, including:

- Show ID
- Type (Movie / TV Show)
- Title
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Genre
- Description

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Workflow

### 1. Data Collection

- Load Netflix dataset using Pandas
- Explore dataset structure and data types

### 2. Data Cleaning

- Handle missing values
- Remove duplicate records
- Convert date columns into datetime format
- Standardize categorical data

### 3. Exploratory Data Analysis

#### Movies vs TV Shows
- Analyze distribution of Movies and TV Shows
- Compare content proportions

#### Country Analysis
- Identify top countries producing Netflix content
- Visualize content distribution by country

#### Trend Analysis
- Analyze content additions over the years
- Identify growth patterns

#### Genre Analysis
- Discover most popular genres
- Analyze genre distribution

#### Rating Analysis
- Examine audience ratings distribution
- Identify dominant content ratings

#### Duration Analysis
- Calculate average movie duration
- Analyze movie length distribution

---

## Key Insights

- Movies represent a larger portion of Netflix's catalog than TV Shows.
- The United States contributes the highest amount of content.
- Netflix experienced significant content growth after 2015.
- TV-MA and TV-14 are among the most common ratings.
- International content has grown rapidly in recent years.

---

## Visualizations Included

- Movies vs TV Shows Count Plot
- Top 10 Countries Bar Chart
- Content Growth Trend Line Chart
- Genre Distribution Chart
- Rating Distribution Chart
- Release Year Histogram
- Top Directors Analysis

---

## Project Structure

Netflix-Data-Analysis/

├── Netflix_EDA.ipynb

├── netflix_titles.csv

├── README.md

├── images/

│   ├── movies_vs_tvshows.png

│   ├── top_countries.png

│   ├── content_trend.png

│   ├── genre_distribution.png

│   ├── ratings_distribution.png

│

└── requirements.txt

---

## Installation

Clone the repository:

git clone https://github.com/yourusername/Netflix-Data-Analysis.git

Navigate to the project directory:

cd Netflix-Data-Analysis

Install dependencies:

pip install -r requirements.txt

---

## Requirements

- pandas
- numpy
- matplotlib
- seaborn
- jupyter

---

## Sample Code

```python
import pandas as pd

df = pd.read_csv("netflix_titles.csv")

print(df.head())
print(df.info())
```

## Future Improvements

- Build an interactive dashboard using Power BI or Tableau
- Perform sentiment analysis on descriptions
- Create a Netflix recommendation system
- Deploy visualizations using Streamlit

---

## Learning Outcomes

Through this project, you will gain hands-on experience in:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Handling Missing Values
- Data Visualization
- Business Insight Generation
- Real-world Dataset Analysis

---

## Author

**Abhishek Singh**

- Data Analyst | Machine Learning Enthusiast
- GitHub: https://github.com/abhisheksingh667
- LinkedIn: https://www.linkedin.com/in/abhishek-decode-0bab1136b

---

⭐ If you found this project useful, consider giving it a star on GitHub.
