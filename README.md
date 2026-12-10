# Netflix Exploratory Data Analysis (EDA) 

This notebook contains a comprehensive Exploratory Data Analysis (EDA) of the Netflix Dataset containing movies and TV shows up to 2021.

 # Aim of this EDA
The primary objective of this Exploratory Data Analysis (EDA) is to uncover deep insights into Netflix's content catalog, expansion trajectory, and target audience. Specifically, the analysis aims to:

Analyze Content Evolution: Track how Netflix's library has grown over the years and understand acquisition trends over time.
Examine Content Strategy: Compare the volume and distribution of Movies versus TV Shows to see where Netflix focuses its catalog.
Understand Audience Demographics: Map out the distribution of content ratings to identify which age groups and mature demographics dominate the platform.
Map Genre Dynamics: Explore the catalog by genre to identify both popular evergreen categories and newer, evolving trends.

## About the Dataset
Source: The dataset used is the popular Netflix Movies and TV Shows Dataset from Kaggle (compiled from third-party search tools like Flixable).
Contents: It consists of metadata for all movies and TV shows uploaded to the platform up to mid-2021, including fields such as director, cast, country of origin, duration, and genres.
The dataset used contains details about Netflix's catalog, including:
* **Type**: Movie or TV Show
* **Title**: Name of the content
* **Director/Cast**: Creative team involved
* **Country**: Country of production
* **Release Year / Date Added**: When the content debuted and when Netflix acquired it
* **Rating**: Maturity ratings (e.g., TV-MA, PG-13)
* **Listed In**: Genre classifications

---

## Key Analysis & Visualizations

### 1. Basic Structure & Missing Values
* Evaluates dataset shape, column types, and highlights missing entries (primarily in `director`, `cast`, and `country`) using an intuitive **Missing Value Heatmap**.

### 2. Movies vs. TV Shows Distribution
* A **Pie Chart** highlighting 2the platform's content split (~70% Movies vs ~30% TV Shows).

### 3. Growth of Content Over Time (2008 - Present)
* A dual **Line Plot** mapping the release trends, showcasing Netflix's rapid expansion curve starting around 2015-2016.

### 4. Maturity Ratings Distribution
* A **Horizontal Bar Plot** identifying target demographics, with `TV-MA` and `TV-14` dominating the landscape.

### 5. Top Genres Listed on Netflix
* A breakdown of the most popular catalog categories led by `International Movies`, `Dramas`, and `Comedies`.

### 6. Executive EDA Dashboard
* A cohesive $2 \times 2$ grid layout organizing key insights side-by-side for executive reporting.

### 7. Genre Volume vs. Recency Bubble Chart
* An advanced **Bubble Chart** mapping the top 15 genres by their **Volume** (bubble size & color intensity) and **Recency** (average release year on the x-axis) to capture catalog evolution.

---

## Main Insights
1. **Movie Dominance**: Movies represent the majority of content available on Netflix.
2. **Peak Growth**: Content acquisition and production spiked dramatically between 2017 and 2019.
3. **Adult Audience Focus**: The bulk of content is targeted toward mature audiences (`TV-MA` and `TV-14`).
4. **International Expansion**: `International Movies` and `Dramas` make up the largest share of Netflix's thematic catalog.

---

## Technologies Used
* **Python** (Pandas, NumPy)
* **Data Visualization**: Matplotlib, Seaborn, Plotly
