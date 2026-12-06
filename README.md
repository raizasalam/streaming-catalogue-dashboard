# Netflix Content Analysis (Python + Interactive Dashboard)

Data Analytics Career Bootcamp - Python & AI Data Analysis Project.

**Live dashboard:** _add your GitHub Pages link here_
**Dataset:** [Netflix Movies and TV Shows (Kaggle)](https://www.kaggle.com/datasets/shivamb/netflix-shows) - every Movie and TV Show listed on Netflix, with type, country, date added, release year, rating, duration and genres.

## Business questions
1. **Content growth:** How has Netflix's catalogue grown over the years, and is the mix shifting between Movies and TV Shows?
2. **Market and audience:** Which countries and genres supply most of the catalogue, and which audience is it built for?

## What is in this repository
| File | What it is |
|---|---|
| `Netflix Content Analysis Project.ipynb` | The Python code (pandas + Plotly): loads and cleans the data, answers both questions, draws 6 charts and builds the dashboard |
| `index.html` | The dashboard web page (KPIs, the 2 answers and 6 charts) |
| `README.md` | This file |

The dataset is not stored here - download `netflix_titles.csv` from the Kaggle link above.

## Charts
1. Titles added per year: Movies vs TV Shows (Q1)
2. TV Show share of new additions by year (Q1)
3. Top 10 countries by number of titles (Q2)
4. Top 10 genres by number of titles (Q2)
5. Target audience by age rating (Q2)
6. Distribution of movie length

## Data cleaning
- Converted `date_added` from text to dates
- Moved movie lengths that were typed into the `rating` column back to `duration`
- Split multi-value columns (`country`, `listed_in`) into one row per country / genre before counting
- Left out the last year from year-by-year charts because the data stops part-way through it

## How to run
1. Open the notebook in Google Colab (File -> Upload notebook).
2. Run the cells top to bottom; upload `netflix_titles.csv` when asked.
3. The last cells create `index.html`, the dashboard.

## Tools
Python, pandas, NumPy, Plotly, Google Colab, GitHub Pages.
