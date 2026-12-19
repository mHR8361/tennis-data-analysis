# 🎾 Tennis Data Analysis (60-Day Full Dataset)

An exploratory data analysis (EDA) and statistical study of **16,873 professional tennis matches** played over a **60-day period (February – March 2024)** across ATP, WTA, ITF, Challenger, and Davis Cup competitions.

The project consolidates raw match records into **15 relational Parquet tables** (**2,347,881 total rows**), linked via `match_id`, and answers **17 analytical and statistical questions** using Python, Pandas, Matplotlib, and Seaborn.

---

## 📊 Dataset Overview

All 15 tables are stored in `dataset/tables/` in Apache Parquet format for fast loading (~1.5s for the entire dataset) and share `match_id` as the relational key.

| # | Table File | Schema Name | Rows | Columns | Granularity | Description |
| :-: | :--- | :--- | --: | :-: | :---: | :--- |
| 1 | `event.parquet` | `MatchEventInfo` | 16,873 | 10 | 1:1 | Core match info, winner (`winner_code`), seeding, start time |
| 2 | `tournament.parquet` | `MatchTournamentInfo` | 16,873 | 16 | 1:1 | Tournament category (ATP/WTA/ITF/Challenger), surface (`ground_type`), points |
| 3 | `home_team.parquet` | `MatchHomeTeamInfo` | 12,389 | 18 | 1:1 | Player 1 profile (name, country, rank, height, weight, handedness, prize money) |
| 4 | `away_team.parquet` | `MatchAwayTeamInfo` | 11,690 | 18 | 1:1 | Player 2 profile (same schema as `home_team`) |
| 5 | `home_team_score.parquet` | `MatchHomeScoreInfo` | 16,873 | 14 | 1:1 | Player 1 set scores, games per set, and tie-break points |
| 6 | `away_team_score.parquet` | `MatchAwayScoreInfo` | 16,873 | 14 | 1:1 | Player 2 set scores, games per set, and tie-break points |
| 7 | `round.parquet` | `MatchRoundInfo` | 9,243 | 5 | 1:1 | Tournament round (R16, QF, SF, Final, etc.) |
| 8 | `season.parquet` | `MatchSeasonInfo` | 16,873 | 4 | 1:1 | Season and year metadata |
| 9 | `time.parquet` | `MatchTimeInfo` | 16,873 | 7 | 1:1 | Per-set match durations (in seconds) |
| 10 | `venue.parquet` | `MatchVenueInfo` | 16,749 | 5 | 1:1 | Host country, city, and stadium/court name |
| 11 | `votes.parquet` | `MatchVotesInfo` | 16,873 | 3 | 1:1 | Pre-match user prediction votes |
| 12 | `statistics.parquet` | `PeriodInfo` | 665,589 | 13 | 1:N | Match & per-set technical stats (aces, double faults, break points, etc.) |
| 13 | `pbp.parquet` | `GameInfo` | 1,254,739 | 13 | 1:N | Point-by-point match events across games and sets |
| 14 | `power.parquet` | `PowerInfo` | 230,581 | 5 | 1:N | Game-level momentum index and serve breaks (`break_occurred`) |
| 15 | `odds.parquet` | `OddsInfo` | 28,790 | 11 | 1:N | Betting odds and match outcome markets |

> Full Persian data dictionary and column-by-column descriptions are available in [`DATASET_DOCUMENTATION.md`](DATASET_DOCUMENTATION.md).

---

## 🔍 Analytical Questions & Key Findings

The main notebook ([`tennis.ipynb`](tennis.ipynb)) investigates 17 core questions:

1. **Total Tennis Players:** **2,644** unique players across the dataset.
2. **Average Player Height:** **1.82 m** across unique players.
3. **Most Wins:** **Dmitry Popko** (Kazakhstan) led the dataset with **30 wins**.
4. **Longest Match Duration:** Identification and inspection of the longest recorded match durations.
5. **Typical Sets per Match:** Mode of **2 sets** per match (mean **2.28 sets**).
6. **Most Successful Countries:** **France** (1,115 wins across 183 players), followed by **Italy** (1,069 wins) and **USA** (959 wins).
7. **Average Aces per Match:** **5.48 aces** per match.
8. **Double Faults by Gender:** Statistically significant difference between men's and women's matches (independent t-test: $t = 21.60$, $p = 5.18 \times 10^{-102}$).
9. **Most Tournament Wins in a Single Month:** Top monthly performers including **Dmitry Popko** (Feb 2024) and **Malene Helgo** (Mar 2024).
10. **Height vs. Ranking Correlation:** Weak correlation between player height and current ranking (Pearson $r = 0.1036$).
11. **Average Match Duration:** Approximately **4,546 seconds (~75.8 minutes)**.
12. **Games per Set (Men vs. Women):** Comparative distribution of average games played per set by gender.
13. **Left-Handed vs. Right-Handed Players:** **88.39% Right-handed** (1,013) vs. **11.61% Left-handed** (133).
14. **Most Common Tournament Surface:** **Hardcourt outdoor**, followed by **Red clay** and **Hardcourt indoor**.
15. **Distinct Countries Represented:** **108 unique countries** overall (**101** player nationalities and **64** venue host countries).
16. **Highest Win Percentage vs. Top-10 Opponents:** Player-level win-rate analysis against Top-10 ranked opponents.
17. **Average Breaks of Serve per Match:** **6.93 breaks/match** (median **6**) from `power.parquet`, cross-checked at **6.56 breaks/match** (median **6**) from `statistics.parquet`.

---

## 📁 Project Structure

```text
tennis-data-analysis/
├── tennis.ipynb                 # Main Jupyter Notebook with full EDA, statistical tests & charts
├── DATASET_DOCUMENTATION.md     # Detailed data dictionary for all 15 tables (Persian)
├── Tennis Schema.pdf            # Visual relational schema of the dataset
├── dataset/
│   └── tables/                  # 15 cleaned & consolidated Parquet tables (~12 MB total)
│       ├── event.parquet
│       ├── tournament.parquet
│       ├── home_team.parquet
│       ├── away_team.parquet
│       ├── home_team_score.parquet
│       ├── away_team_score.parquet
│       ├── round.parquet
│       ├── season.parquet
│       ├── time.parquet
│       ├── venue.parquet
│       ├── votes.parquet
│       ├── statistics.parquet
│       ├── pbp.parquet
│       ├── power.parquet
│       └── odds.parquet
├── .gitignore
└── README.md
```

---

## 🛠️ Tech Stack

- **Python 3**
- **Pandas** & **NumPy** — Data wrangling, relational joins, and aggregations
- **PyArrow** — Fast Parquet I/O
- **Matplotlib** & **Seaborn** — Data visualization
- **SciPy** — Statistical hypothesis testing
- **Jupyter Notebook** — Interactive analysis

---

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/tennis-data-analysis.git
   cd tennis-data-analysis
   ```

2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy pyarrow jupyter
   ```

3. Launch Jupyter Notebook and open `tennis.ipynb`:
   ```bash
   jupyter notebook tennis.ipynb
   ```
