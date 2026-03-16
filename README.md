# 🎧 Streaming-Era Music Analysis

Exploring how musical characteristics evolved in the streaming era using Spotify audio features.

## Table of Contents
- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Analysis Workflow](#analysis-workflow)
- [Key Findings](#key-findings)
- [Interpretation](#interpretation)
- [Technologies Used](#technologies-used)
- [Conclusion](#conclusion)
- [Future Improvements](#future-improvements)

# Project Overview

This project analyzes how musical characteristics have evolved during the rise of music streaming platforms using Spotify audio feature data. The analysis explores structural and emotional attributes of songs and investigates how these features relate to song popularity.

Using exploratory data analysis (EDA), the project examines patterns in music production and listener engagement across different eras of streaming.

---

## Objectives

The project aims to answer the following questions:
- How has the structure of songs evolved over time?
- How have the emotional and stylistic characteristics of music changed?
- Do audio features influence song popularity in the streaming era?

---

danceability – How suitable a track is for dancing
energy – Intensity and activity level of the song
loudness – Overall loudness of the track (in decibels)
acousticness – Probability that a track is acoustic
instrumentalness – Likelihood that a track contains no vocals
valence – Musical positivity of a track
tempo – Speed of the track in beats per minute
duration – Length of the song
popularity – Popularity score assigned by Spotify
## Dataset

The dataset contains Spotify tracks with audio features extracted from Spotify's audio analysis system.

**Key Features in the Dataset:**

- **danceability** – How suitable a track is for dancing
- **energy** – Intensity and activity level of the song
- **loudness** – Overall loudness of the track (in decibels)
- **acousticness** – Probability that a track is acoustic
- **instrumentalness** – Likelihood that a track contains no vocals
- **valence** – Musical positivity of a track
- **tempo** – Speed of the track in beats per minute
- **duration** – Length of the song
- **popularity** – Popularity score assigned by Spotify

---

data
## Project Structure

```
music-streaming-analysis/
│
├── data/
│   ├── raw/
│   │   └── SpotifyDataset.csv
│   └── processed/
│       └── SpotifyCleanedDataset.csv
│
├── notebooks/
│   ├── 01_Introduction.ipynb
│   ├── 02_data_preparation.ipynb
│   ├── 03_structural_evolution.ipynb
│   ├── 04_emotional_evolution.ipynb
│   └── 05_popularity_sqi_analysis.ipynb
│
├── reports/
│   └── summary.ipynb
│
├── requirement.txt
└── README.md
```

---

## Analysis Workflow

The project follows a structured exploratory analysis pipeline:
1. **Dataset Introduction**
2. **Data Cleaning and Feature Engineering**
3. **Structural Evolution of Music**
4. **Emotional and Stylistic Evolution**
5. **Popularity and Streaming Optimization Analysis**

---

## Key Findings

### Structural Evolution
- Song loudness and energy increased during the early 2000s, reflecting modern music production techniques.
- Song duration shows a slight decline in the streaming era, suggesting a preference for shorter and more concise song structures optimized for streaming consumption.

### Emotional and Stylistic Evolution
- Danceability increased leading up to the streaming era, indicating stronger rhythmic focus in modern music.
- Acousticness declined significantly, suggesting a shift toward digitally produced and electronic music.
- Instrumentalness decreased, indicating that modern streaming music is more vocal-driven.

### Popularity Relationships
- Most audio features show very weak correlations with song popularity.
- Features such as danceability, energy, and loudness show only minor relationships with popularity scores.
- This suggests that musical audio features alone cannot strongly predict song success.

---

## Interpretation

The results suggest that while musical characteristics influence the style and production of songs, popularity in the streaming era is influenced by several external factors such as:

- Artist popularity
- Marketing and promotion
- Playlist placement
- Cultural trends and listener behavior

Audio features describe how songs sound, but they do not fully determine which songs become successful.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Conclusion

This project demonstrates how music production and stylistic trends have evolved alongside the rise of streaming platforms.

While structural and emotional characteristics of songs have changed over time, song popularity cannot be explained solely through audio features.

These findings highlight the complexity of music consumption patterns in the modern streaming ecosystem.

---

## Future Improvements

Possible extensions for this project include:
- Applying machine learning models to predict song popularity
- Incorporating playlist and artist popularity data
- Expanding analysis across multiple streaming platforms

---