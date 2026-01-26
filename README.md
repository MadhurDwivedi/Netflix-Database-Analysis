# 🎬 NetflixLens – Content Trends Python Analysis
![Background Image](https://github.com/MadhurDwivedi/NetflixLens-Content_Trends_Python_Analysis/blob/main/Background%20Image.jpg)
## 📌 Project Objective
The objective of this project is to analyze Netflix movie content data to identify genre popularity, audience preferences, content trends, and release patterns using Python-based exploratory data analysis.

This project focuses on understanding how genres, popularity, voting behavior, and release years influence content performance on streaming platforms.

---

## 🗂️ Dataset Used
- The project uses a Netflix movie dataset containing metadata related to movies available on the platform.
- Key characteristics of the dataset:
  - Movie titles and genres
  - Popularity and voting metrics
  - Release year information
  - Runtime and content-related attributes
- 🔗 Dataset Link: <a href="https://github.com/MadhurDwivedi/NetflixLens-Content_Trends_Python_Analysis/tree/main/Dataset">Dataset</a>

---

## ❓ Business Problem Statement
- Streaming platforms host thousands of titles, but without data-driven insights, it is difficult to identify audience preferences, trending genres, and content performance drivers.
- This project solves the problem by applying data cleaning, feature engineering, and exploratory analysis to uncover meaningful insights about content popularity and viewer engagement.

---

## 🔍 Data Exploration & Cleaning
- The following preprocessing steps were performed:
  - Dataset inspection using shape, head, tail, and info
  - Validation of missing and duplicate values
  - Conversion of release dates to year format
  - Removal of non-analytical columns (Overview, Language, Poster URL)
  - Categorization of vote averages into popularity bands
  - Handling multi-genre values using split and explode techniques
  - Data type optimization for efficient analysis

---

## 📊 Business Queries & Exploratory Analysis
  ### 1️⃣ Genre Frequency Analysis
    - Identification of most frequent genres
    - Insight: Drama is the most common genre, accounting for more than 14% of total content.
  
  ### 2️⃣ Vote-Based Popularity Analysis
    - Categorization of movies by vote average
    - Insight: Popular and average-rated movies dominate the dataset, with Drama leading in popularity.
  
  ### 3️⃣ Popularity Extremes
    - Most popular movie and its genres
    - Least popular movie and its genres
    - Insight: Blockbuster titles show significantly higher popularity compared to niche content.
  
  ### 4️⃣ Release Year Trend Analysis
    - Distribution of movies by release year
    - Insight: The year 2020 recorded the highest number of movie releases.

---

## ⚙️ Tech Stack
| Component | Technology |
|----------|------------|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Environment | Jupyter Notebook |
| Data Format | CSV |

---

## 🔍 Project Insights
- Drama is the dominant genre across the platform
- Genre diversity influences overall content reach
- Popularity and vote distribution reveal audience preferences
- Recent years show increased content production

---

## ✅ Final Conclusion
This project demonstrates how Python-based exploratory data analysis can uncover content trends and audience behavior in streaming platforms.

By analyzing genres, popularity, and release timelines, the project provides valuable insights for content strategists and data analysts.

