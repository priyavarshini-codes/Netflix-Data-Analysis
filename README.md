# Netflix Data Analysis

## Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the Netflix Movies and TV Shows dataset to understand trends in Netflix content. The analysis identifies patterns in movies vs TV shows, popular genres, top producing countries, and how Netflix content has grown over the years.
The goal of this project is to gain insights into how Netflix content has evolved and what type of content dominates the platform.

## Dataset

The dataset contains information about Netflix titles including:

* Title
* Type (Movie / TV Show)
* Director
* Cast
* Country
* Release Year
* Genre
* Description

Total records: **8807**

## Dataset Source

Kaggle – Netflix Movies and TV Shows Dataset
https://www.kaggle.com/datasets/shivamb/netflix-shows

## Tools and Technologies

The following tools and libraries were used:

* Python
* Pandas
* Matplotlib
* Seaborn
* Google Colab / Jupyter Notebook

## Analysis Performed

The following analysis was conducted:

* Data Cleaning and Handling Missing Values
* Movies vs TV Shows Distribution
* Top Countries Producing Netflix Content
* Most Popular Genres
* Content Release Trends Over the Years

## Key Insights

* Netflix has **more movies than TV shows**.
* The **United States produces the highest number of titles**, followed by India.
* **Drama and International Movies** are among the most common genres.
* Netflix content production increased significantly **after 2015**.

## Visualizations
### Movies vs TV Shows Distribution
![Movies vs TV Shows](images/movies_vs_tvshows.png)

### Content Release Trend
![Release Trend](images/release_trend.png)

### Top Countries Producing Netflix Content
![Top Countries](images/top_countries.png)

### Top Genres on Netflix
![Top Genres](images/top_genres.png)  

## Conclusion

This analysis provides insights into Netflix's content distribution and growth trends. 
The platform focuses heavily on movies, with the United States and India being major contributors. 
The results also show that Netflix significantly increased content production after 2015, reflecting the platform's rapid expansion.

## Project Files

* `netflix_analysis.ipynb` – Notebook containing the analysis and visualizations
* `netflix_titles.csv` – Dataset used for analysis
* images/ – Folder containing generated visualizations
* requirements.txt – Required Python libraries

## How to Run the Project

1. Clone the repository

git clone https://github.com/priyavarshini-codes/Netflix-Data-Analysis.git

2. Install required libraries

pip install pandas matplotlib seaborn

3. Open the notebook in **Google Colab** or **Jupyter Notebook** and run the cells.

## Project Structure

```
Netflix-Data-Analysis
│
├── data
│   └── netflix_titles.csv
│
├── images
│   ├── movies_vs_tvshows.png
│   ├── release_trend.png
│   ├── top_countries.png
│   └── top_genres.png
│
├── netflix_analysis.ipynb
├── README.md
└── requirements.txt
```
