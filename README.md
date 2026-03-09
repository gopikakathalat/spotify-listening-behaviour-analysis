# 🎧 Spotify Listening Behaviour Analysis

## 📌 Project Overview

This project analyzes personal music streaming history obtained from **Spotify** to understand listening behaviour patterns.
The analysis explores trends such as most played artists, favourite tracks, listening activity by time, and platform usage.

The dataset was processed using SQL and visualized through an interactive dashboard built in **Tableau Public**.

---

## 🎯 Business Task

The objective of this analysis is to explore and understand music listening behaviour using streaming history data.

Key questions addressed in this analysis include:

* Who are the most listened-to artists?
* Which songs are played the most?
* At what time of the day does listening activity peak?
* Which days show the highest listening activity?
* Which platforms are most frequently used for streaming?

---

## 📂 Data Source

The dataset used for this analysis was obtained from the **Spotify account data export** feature.

The dataset contains streaming history from **2022–2026** and includes the following fields:

* Track Name
* Artist Name
* Album Name
* Timestamp (Date & Time of play)
* Platform used for streaming
* Listening duration (milliseconds)
* Reason for start/end of playback

The raw data was downloaded in **CSV format**.

---

## 🧹 Data Cleaning & Preparation

Before analysis, the dataset required cleaning and restructuring.

Steps performed:

* Removed irrelevant columns from the raw dataset
* Standardized column names
* Checked for null values
* Converted timestamps into structured date-time format
* Organized the dataset for SQL analysis

The cleaned dataset was imported into **MySQL** for querying.

---

## 📊 Data Analysis

SQL queries were used to extract meaningful insights from the dataset.

Key analyses performed include:

### Top Artists

Artists were grouped and counted to identify the most frequently streamed artists.

### Top Tracks

Tracks were aggregated to determine the most played songs.

### Listening by Hour

The timestamp column was used to extract the hour of the day to analyze peak listening times.

### Listening by Day

Listening activity was grouped by weekday to observe weekly patterns.

### Platform Usage

The platform field was analyzed to identify which devices are most commonly used for streaming.

The query results were exported as CSV files and organized in **Google Sheets**.

---

## 📈 Data Visualization

The analyzed data was visualized using **Tableau Public** to better understand listening patterns.

The dashboard includes:

* Top Artists by Streams
* Top Songs Played
* Listening Activity by Hour
* Listening Activity by Day
* Platform Usage Distribution

### 🔗 Tableau Dashboard

(https://public.tableau.com/app/profile/gopika.k8173/vizzes)

---

## 🔑 Key Insights

* A small number of artists dominate the listening history, indicating strong listening preferences.
* Certain songs are repeatedly streamed, showing high engagement with favourite tracks.
* Listening activity peaks during specific hours of the day.
* Some days of the week show higher listening activity than others.
* One platform is used significantly more than others for streaming music.

---

## 🧰 Tools Used

* **Spotify** – Data source
* **MySQL** – Data querying and aggregation
* **Google Sheets** – Data organization and preprocessing
* **Tableau Public** – Data visualization
* **GitHub** – Project documentation and version control

---

## 📁 Repository Structure

spotify-listening-behaviour-analysis
│
├── README.md
├── spotify_streaming_history.csv
├── cleaned_spotify_data.xlsx
├── sql_queries.sql
└── tableau_dashboard.png

---

## 🚀 Conclusion

This project demonstrates how personal streaming data can be transformed into meaningful insights using data analytics tools.

By combining SQL for analysis and Tableau for visualization, the project highlights patterns in music listening behaviour and shows how real-world datasets can be explored through data analysis techniques.

---
