# 🎬 Movie Industry Analytics

An end-to-end data analytics project that explores the global film industry — from raw data cleaning in Python to an interactive Power BI dashboard. The project answers real business questions around box office performance, genre ROI, Oscar impact, and multi-decade industry trends.

---

## 📌 Problem Statement

The global film industry generates massive amounts of structured data — budgets, revenues, ratings, genres, Oscar records, directors — yet these signals are rarely connected into a single analytical view. This project solves four key analytical gaps:

| # | Problem | Solved By |
|---|---------|-----------|
| 1 | Which genres deliver the best ROI, not just the highest revenue? | Genre Performance page |
| 2 | Does an Oscar nomination actually lift box office revenue? | Oscar Impact page |
| 3 | How do global film industries (Hollywood, Bollywood, etc.) compare? | Industry Analyst page |
| 4 | What decade-level trends define where cinema is heading? | Trends & Direction page |

---

## 🗂️ Project Structure

```
movie-industry-analytics/
│
├── movie.ipynb                      # Python EDA & data cleaning notebook
├── top_rated_movies_final.xlsx      # Final cleaned dataset (Excel)
├── movie_cleaned-01_data.csv        # Intermediate cleaned CSV export
├── movies_analyst.pbix              # Power BI dashboard (5 pages)
├── requirements.txt                 # Python dependencies
├── .gitignore
└── assets/
    └── dashboard_preview.png        # Power BI dashboard screenshot
```

---

## 🔄 Project Workflow

```
Raw Excel Data (18,520 rows)
        │
        ▼
 Python EDA (movie.ipynb)
  ├── Load & inspect dataset
  ├── Remove duplicate IDs      → 18,520 → 9,959 rows
  ├── Remove duplicate Titles   → 9,959  → 9,591 rows
  ├── Null value checks         → 0 nulls found
  ├── Unknown value detection   → flagged 9,022 unknown directors
  └── Export cleaned CSV
        │
        ▼
 Excel (top_rated_movies_final.xlsx)
  └── Final structured dataset for Power BI
        │
        ▼
 Power BI Dashboard (movies_analyst.pbix)
  └── 5 analytical pages with 18+ DAX measures
```

---

## 📊 Dataset

| Field | Description |
|-------|-------------|
| `ID` | Unique movie identifier |
| `Title` | Movie name |
| `Overview` | Plot summary |
| `Release Date` | Original release date |
| `Popularity` | Popularity score |
| `Vote Average` | Audience rating (0–10) |
| `Vote Count` | Number of votes |
| `Category` | Genre (Drama, Action, Horror, etc.) |
| `Production Budget (USD M)*` | Estimated production budget in USD millions |
| `Box Office Collection (USD M)*` | Box office revenue in USD millions |
| `Oscar Nominated` | Yes / No |
| `Film Industry` | Hollywood, Bollywood, etc. |
| `Director` | Director name |

**Raw rows:** 18,520 &nbsp;|&nbsp; **After cleaning:** 9,591 &nbsp;|&nbsp; **Columns:** 13

---

## 🧹 Data Cleaning Steps (Python EDA)

1. **Loaded** raw Excel dataset using `pandas`
2. **Inspected** column names, data types, and shape
3. **Removed duplicate IDs** — reduced from 18,520 to 9,959 rows
4. **Removed duplicate Titles** — reduced from 9,959 to 9,591 rows
5. **Checked null values** — confirmed 0 nulls across key columns (ID, Title, Director)
6. **Detected unknowns** — found 1 movie titled "Unknown" (kept intentionally), flagged 9,022 unknown directors for future enrichment
7. **Exported** cleaned data to `movie_cleaned-01_data.csv`

---

## 📈 Power BI Dashboard

The dashboard has 5 analytical pages, all connected by a year slicer for interactive filtering.

### Page 1 — Overview
Executive summary: total box office, Oscar film count, average vote, Oscar revenue lift %, and revenue trend over time.

### Page 2 — Industry Analyst
Radar chart benchmarking film industries across ROI multiplier, total revenue, and average audience rating simultaneously.

### Page 3 — Genre Performance
Four ranked bar charts comparing genres by total revenue, average rating, ROI, and output volume — separating high-grossing from high-returning genres.

### Page 4 — Oscar Impact
Quantifies the financial premium of Oscar nominations: revenue, budget, ROI, and rating comparison between nominated and non-nominated films.

### Page 5 — Trends & Direction
Decade-level rating and revenue trends, best release month analysis, and director performance pivot table for forward-looking strategy.

---

## ⚙️ Key DAX Measures

| Measure | Purpose |
|---------|---------|
| `Oscar Revenue Lift %` | Revenue premium of Oscar films vs. overall average |
| `ROI Multiplier` | Box Office ÷ Production Budget |
| `Best ROI Genre` | Top genre ranked by ROI multiplier |
| `Oscar Movie ROI` | Average ROI scoped to Oscar-nominated films only |
| `Revenue Growth %` | Year-over-year revenue delta |
| `Best Rated Decade` | Decade with highest average audience rating |
| `Date Range Label` | Dynamic label for slicer year range |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.14 | Data cleaning & EDA |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Exploratory visualizations |
| Jupyter Notebook | Interactive coding environment |
| Excel (.xlsx) | Final structured data storage |
| Power BI Desktop | Interactive dashboard & DAX measures |

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/movie-industry-analytics.git
cd movie-industry-analytics
```

### 2. Install Python dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the notebook
Open `movie.ipynb` in VS Code or Jupyter and run all cells to reproduce the cleaning pipeline.

### 4. Open the dashboard
Open `movies_analyst.pbix` in Power BI Desktop to explore the interactive dashboard.

---

## 📋 Requirements

```
numpy
pandas
matplotlib
requests
openpyxl
```

---

## 📁 Output Files

| File | Description |
|------|-------------|
| `movie_cleaned-01_data.csv` | Cleaned intermediate dataset |
| `top_rated_movies_final.xlsx` | Final dataset used in Power BI |
| `movies_analyst.pbix` | Complete Power BI dashboard |

---

## 🙋 Author

FATEH MOHAMMED SAYYED
- GitHub: [https://github.com/fatehSayyed]
- LinkedIn: [https://www.linkedin.com/in/fateh-sayyed-258569322]

---


