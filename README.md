# UCL Match Outcome Predictor

A machine learning model that predicts UEFA Champions League match outcomes (Win / Draw / Lose) and simulates full knockout tournament brackets.

Built for a hackathon using historical football match data.

---

## What it does

- Predicts the result of a UCL match given two teams, a date, and context features
- Simulates the full knockout bracket (QF → SF → Final) for seasons 2017–18 to 2023–24
- Exports predictions to a CSV file

---

## Dataset

`Full_Dataset.csv` — historical football match data including team names, scores, competition, round, date, and location.

Place it at `/content/Full_Dataset.csv` if running on Google Colab.

---

## Features Engineered

| Feature | Description |
|---|---|
| `Round` | Encoded round importance (Final = 100, SF = 95, QF = 90, ...) |
| `Cumulative_Team_Points` | Points accumulated in the league season so far |
| `UCL_PrevSeason_Avg_Goals` | Team's average goals in UCL the previous season |
| `WinRate_Last10` | Win rate over the last 10 matches |
| `Seasonal_Avg_Goals` | Average goals scored per season |
| `Team_Rest_Days` | Days since the team's last match |
| `Home/Away Avg Goals` | Goals split by venue |
| `Hour` | Kick-off hour |

---

## Model

**XGBoost Classifier** with `multi:softprob` objective (3 classes: Win, Draw, Lose)

Trained on data up to the 2016–17 season, then used to predict 2017–18 onwards.

---

## How to Run

1. Open the notebook in Google Colab
2. Upload `Full_Dataset.csv` to `/content/`
3. Run all cells in order
4. The final cell downloads `tournament_predictions_sorted.csv`

---

## Output

A CSV with predicted match outcomes for each round of the UCL knockout stage, per season.

---

## Tech Stack

- Python, Pandas, NumPy
- Scikit-learn (Label Encoding)
- XGBoost
- Google Colab
