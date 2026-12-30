# Does playing at home still matter in football?

## Context and questions

Home advantage is one of the best-known ideas in football. This project measures it on 3,493 matches from two recent seasons (2024-25 and 2025-26) and asks:

1. In which league is home advantage strongest?
2. How often does the team leading at half-time go on to win?

## Key findings

**Yes, playing at home still matters.** Across Europe's top five leagues, home teams won 43.1% of matches and away teams 31.7%: a gap of **11.4 percentage points** (± 2.8).

| League | Home wins | Draws | Away wins | Home advantage (pp) | Margin of error |
|---|---|---|---|---|---|
| La Liga | 46.7% | 25.0% | 28.3% | **18.4** | ± 6.0 |
| Ligue 1 | 46.5% | 22.3% | 31.3% | 15.2 | ± 6.9 |
| Premier League | 41.7% | 25.9% | 32.4% | 9.3 | ± 6.1 |
| Bundesliga | 41.2% | 24.8% | 34.0% | 7.2 | ± 6.8 |
| Serie A | 39.6% | 27.6% | 32.8% | **6.8** | ± 6.1 |

*Home advantage = % of home wins − % of away wins, in percentage points (pp). Margins are at 95% confidence.*

- **Every league shows a home advantage.** La Liga has the largest gap and Serie A the smallest, but the margins overlap, so the exact ranking is uncertain.
- **One season is not enough.** From 2024-25 to 2025-26 the Bundesliga moved from 2.3 to 12.1 points, Serie A from 9.7 to 3.9.
- **A half-time lead becomes a win 73% of the time.** It is safer for the home team (77.2%) than for the away team (67.3%).

![Home advantage by league](images/home_advantage_by_league.png)

![Half-time leads that became wins](images/half_time_leads.png)

## Data

- **Source:** [openfootball/football.json](https://github.com/openfootball/football.json), public domain
- **Version:** commit [`d2e7f3a`](https://github.com/openfootball/football.json/tree/d2e7f3a19cc33c927bc094a6206e6251475cfa20), downloaded on 30 December 2026
- **Coverage:** 5 leagues × 2 seasons = 10 JSON files, 3,504 matches

<details>
<summary>Data dictionary of <code>data/processed/matches.csv</code></summary>

| Column | Description |
|---|---|
| `league`, `season` | League name and season, e.g. `Serie A`, `2025-26` |
| `date` | Match date (YYYY-MM-DD) |
| `home_team`, `away_team` | Team names as written in the source |
| `home_goals`, `away_goals` | Goals at full time |
| `home_goals_ht`, `away_goals_ht` | Goals at half-time |
| `home_win`, `away_win`, `draw` | Result: exactly one is `True` |

</details>

## Data quality and decisions

| Problem found | Matches | Decision | Reason |
|---|---|---|---|
| Score written in a different format | 113 | Read both formats | They hold the same information |
| No final result | 11 | Excluded | The result cannot be guessed |
| 0-0 matches without a half-time score | 214 | Half-time set to 0-0 | Logically certain |
| Other missing half-time scores | 2 | Left out of the half-time analysis only | Cannot be recovered |

**Why it matters:** the missing half-time scores were not random. Dropping those rows would have removed almost only 0-0 draws, raising the share of home wins from 43.1% to 45.9%.

## Method

1. **Load** 10 JSON files into one table
2. **Check** duplicates, missing values and impossible scores
3. **Clean** the data, recording each decision
4. **Analyse** home advantage and half-time leads, with margins of error
5. **Conclude**, stating what the data cannot tell

The full analysis is in [`notebooks/home_advantage_analysis.ipynb`](notebooks/home_advantage_analysis.ipynb).

## Limits

- Two seasons are a snapshot, not a trend.
- The data shows *that* home teams win more, not *why*.
- Teams leading at half-time are often the stronger ones, so the lead alone does not explain the win.
- Ten matches are missing from one Serie A round (matchday 38, 2024-25).

## How to run it

Requires Python 3.11 or later. On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
.\.venv\Scripts\python -m jupyterlab
```

Open the notebook in the `notebooks` folder and choose **Run → Run All Cells**.

## Repository structure

```text
├── data/raw/          original JSON files
├── data/processed/    clean table (matches.csv)
├── images/            charts
├── notebooks/         commented analysis
└── requirements.txt   Python libraries
```

## In breve (italiano)

Analisi di 3.493 partite dei cinque principali campionati europei, stagioni 2024-25 e 2025-26. Giocare in casa conta ancora: le squadre di casa vincono il 43,1% delle partite, quelle in trasferta il 31,7%. Il divario più ampio è nella Liga, il più piccolo in Serie A. Parte centrale del lavoro è il controllo della qualità dei dati: eliminare le righe incomplete avrebbe falsato i risultati.

## Next steps

- Add more seasons to see how home advantage changes over time
- Compare matches with and without spectators (2020-21)
