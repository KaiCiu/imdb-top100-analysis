# A Statistical and Exploratory Analysis of the Top 100 IMDb Movies

**Drivers of Audience Ratings, Critic Consensus, and Commercial Performance**

- **Course:** Advanced Research Methodologies — Project 1
- **Team:** Group 7 (Junhao Yang, Jaweed Samee Shaik, Qianqian Miao, Raghwendra Kumar Mahato)
- **Program:** MSc Data Science, University of Europe for Applied Sciences
- **Supervisor:** Shan Faiz

## Project Overview

Using the [Kaggle IMDb Dataset of Top 1000 Movies and TV Shows](https://www.kaggle.com/datasets/harshitshankhdhar/imdb-dataset-of-top-1000-movies-and-tv-shows), this project selects the **Top 100** highest-rated films (breaking ties by `No_of_Votes`) to investigate how audience ratings (`IMDB_Rating`), critic scores (`Meta_score`), and box office earnings (`Gross`) align or diverge across genres, certificates, directors, and release decades.

### Research Questions

- **Q1:** What are the main characteristics of the IMDb Top 100 movies in terms of genre, runtime, release year, certificate, and director? *(Completed in Part 1)*
- **Q2:** What relationships exist between IMDb Rating, Metascore, number of votes, and box office gross among the IMDb Top 100 movies? *(Planned — `notebooks/part2_q2_correlation/`)*
- **Q3:** Are there significant differences in audience ratings and box office performance between different genres and release periods? *(Planned — `notebooks/part3_q3_group_tests/`)*

## Repository Structure

```text
imdb-top100-analysis/
├── data/
│   ├── raw/
│   │   └── imdb_top_1000.csv          # Raw Kaggle dataset (read-only, do not edit)
│   └── processed/
│       └── top100_cleaned.csv         # Cleaned Top 100 dataset (shared input for Q2/Q3)
├── notebooks/
│   ├── part1_cleaning_q1_eda/
│   │   └── Part1_Cleaning_and_Q1_EDA.ipynb
│   ├── part2_q2_correlation/          # Put Q2 correlation notebooks here
│   └── part3_q3_group_tests/          # Put Q3 group-comparison notebooks here
├── figures/
│   ├── q1/                            # 300 DPI PNG charts for Q1
│   │   ├── q1_primary_genre_bar.png
│   │   ├── q1_certificate_bar.png
│   │   ├── q1_top_directors_bar.png
│   │   └── q1_decade_bar.png
│   ├── q2/                            # Put Q2 charts here (300 DPI PNG)
│   └── q3/                            # Put Q3 charts here (300 DPI PNG)
├── docs/                              # Proposal PDF, presentation slides, report drafts
├── requirements.txt                   # Python package dependencies
├── .gitignore
└── README.md
```

## Team Contribution Guide

To keep submissions organized and avoid merge conflicts:

- **Datasets:** Never modify `data/raw/imdb_top_1000.csv`. For Q2 and Q3, read from `../../data/processed/top100_cleaned.csv`.
- **Notebooks:** Save your work in the matching folder:
  - Q1 / Cleaning → `notebooks/part1_cleaning_q1_eda/`
  - Q2 (Correlation & `Rating_Gap`) → `notebooks/part2_q2_correlation/`
  - Q3 (Shapiro-Wilk, ANOVA / Kruskal-Wallis) → `notebooks/part3_q3_group_tests/`
- **Figures:** Export 300 DPI PNG charts into `figures/q1/`, `figures/q2/`, or `figures/q3/` with lowercase snake_case filenames (e.g., `q2_correlation_heatmap.png`).
- **Documents:** Place proposals, slides, and report drafts in `docs/`.
- **Language:** Write all code, comments, notebook markdown, chart labels, and commit messages in **English**.
- **Git Workflow:** Pull the latest `main` before starting work, use feature branches (e.g., `feat/q2-correlation`) for major changes, and open a Pull Request to merge into `main`.

## Methodology Summary (Part 1)

1. **Subset Selection:** Sorted all 1,000 rows by `IMDB_Rating` descending and `No_of_Votes` descending to select the Top 100 movies.
2. **Data Cleaning:**
   - Converted `Runtime` (stripped `" min"`) to `int`.
   - Converted `Gross` (removed comma separators) to `float`.
   - Checked `Released_Year` for non-numeric anomalies (1 anomaly in full dataset: `Apollo 13` with `"PG"`; 0 anomalies in Top 100) and converted Top 100 years to `int`.
   - Retained missing values as `NaN` (no imputation) for pairwise deletion in downstream tests: `Meta_score` (11%), `Gross` (11%), `Certificate` (3%).
3. **Feature Engineering:**
   - `Primary_Genre`: First genre extracted from `Genre`.
   - `Decade`: 10-year release interval (e.g., `1990s`, `2000s`).
   - `Rating_Gap`: `(IMDB_Rating * 10) - Meta_score` (aligned to a 100-point scale).
4. **Exploratory Data Analysis (Q1):** Computed summary statistics (mean, median, std, IQR, min, max), frequency distributions, Top 10 actors (`Star1`–`Star4`), and notable outlier films.

## Key Q1 Highlights

- **Primary Genres:** `Drama` (26), `Action` (22), `Crime` (18) lead the Top 100.
- **Peak Decades:** `1990s` (23), `2000s` (21), and `2010s` (17).
- **Top Directors:** Christopher Nolan (6), Stanley Kubrick (5), Quentin Tarantino (4).
- **Top Actors (combined `Star1`–`Star4`):** Robert De Niro (5), Brad Pitt (4), Tom Hanks (4), Harrison Ford (4).
- **Audience–Critic Gap:** Average `Rating_Gap` is **+3.89** (median **+3.00**); largest positive gaps belong to *The Intouchables* (+28.0) and *Snatch* (+28.0).

## Limitations

- **Survivor Bias:** The sample includes only the Top 100 highest-rated films and does not generalize to average releases.
- **Unadjusted Box Office:** `Gross` values are reported in nominal US dollars without inflation adjustment across decades.

## Q1 Visualizations

| Primary Genre | Certificate |
| :---: | :---: |
| ![Primary Genre](figures/q1/q1_primary_genre_bar.png) | ![Certificate](figures/q1/q1_certificate_bar.png) |

| Top 10 Directors | Release Decade |
| :---: | :---: |
| ![Top 10 Directors](figures/q1/q1_top_directors_bar.png) | ![Decade](figures/q1/q1_decade_bar.png) |

## How to Reproduce

```bash
pip install -r requirements.txt
cd notebooks/part1_cleaning_q1_eda
jupyter nbconvert --to notebook --execute --inplace Part1_Cleaning_and_Q1_EDA.ipynb
```
