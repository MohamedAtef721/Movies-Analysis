# 🎬 Movie Ratings & Insights Analysis

## 📌 Project Overview
This project analyzes a movie dataset to extract meaningful insights about movie performance, genres, directors, and trends over time.

The analysis includes:
- Data cleaning and preprocessing
- Feature engineering
- Exploratory Data Analysis (EDA)
- Statistical analysis
- Data visualization

This project was developed as part of my journey in the **ITI Data Analysis / Python Track**.

---

## 📂 Dataset Description

The dataset contains the following columns:

| Column | Description |
|--------|------------|
| movie_id | Unique identifier for each movie |
| title | Movie title |
| genre | Movie genre |
| release_year | Year of release |
| release_date | Full release date |
| rating | Movie rating (numeric) |
| duration_minutes | Movie duration in minutes |
| user_review | Generated user review text |
| director | Movie director |
| review_length | Length of review (created feature) |

---

## 🛠️ Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## 🔧 Data Preparation
- Selected and cleaned relevant columns
- Renamed columns for consistency
- Added `movie_id`
- Generated user reviews based on rating
- Created a new feature: `review_length`
- Converted data types where needed

---

## 📊 Analysis Tasks

### Movie Analysis
- Top 10 highest-rated movies
- Movies released before 2000
- Movies with rating above average
- Number of movies released each year

### Genre Analysis
- Number of movies per genre
- Average rating per genre
- Genre with highest average rating
- Average duration per genre

### Director Analysis
- Director with highest average rating
- Top 10 directors by number of movies

### Review Analysis
- Calculate review length
- Count reviews longer than 100 characters

### Duration Analysis
- Compare average rating of long (>120 min) vs short movies
- Percentage of long vs short movies

---

## 📈 Visualizations
The project includes several visualizations:
- Movies count per genre
- Movies released per year
- Average rating per genre
- Top directors by number of movies
- Long vs short movies comparison

---

## 📌 Key Insights
- Some genres dominate the industry in terms of production.
- Long movies tend to receive slightly higher ratings.
- Certain directors consistently produce higher-rated movies.
- Movie production trends change significantly over the years.
- Highly rated movies often have longer positive reviews.

