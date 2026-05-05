# 🏏 IPL Data Analysis Dashboard (Power BI)

## 📊 Project Overview

This project presents an **interactive IPL (Indian Premier League) dashboard** built using **Power BI**.
It provides deep insights into match performance, team statistics, and decision-based analytics such as toss impact and match outcomes.

The dashboard is designed to simulate a **real-world sports analytics system**, similar to platforms like Cricbuzz.

---

## 📊 Dashboard Preview

![Dashboard](Screenshot.png)


## 🚀 Features

### 🔹 Match Summary

* Target score calculation
* Chasing team performance
* Match winner and win margin
* Toss decision and its impact

### 🔹 Team Performance

* Matches Played
* Matches Won / Lost
* Win Percentage
* Points Table

### 🔹 Player Performance

* 🟠 Orange Cap (Top Run Scorer)
* 🟣 Purple Cap (Top Wicket Taker)

### 🔹 Dynamic Filtering

* Season-based filtering
* Match-level dynamic selection
* Automatic fallback to **Final Match** when no match is selected

---

## 🧠 Advanced Logic Implemented

* Dynamic DAX measures for:

  * Target calculation
  * Win margin (Runs/Wickets)
  * Match fallback logic (Final match of season)
* Context-aware calculations using:

  * `SELECTEDVALUE`
  * `CALCULATE`
  * `FILTER`
* Error handling for blank and multi-selection scenarios

---

## 📂 Dataset Used

The dataset includes:

* Match-level data:

  * Teams, season, venue, toss decision, winner
* Ball-by-ball data:

  * Runs, extras, wickets, overs

---

## 📈 Key Insights

* Toss decision impact on match results
* Performance comparison across seasons
* Team consistency and win ratios
* Scoring patterns across matches

---

## 🛠️ Tools & Technologies

* Power BI
* DAX (Data Analysis Expressions)
* Data Modeling & Relationships
* Interactive Visualizations

---

## 🎯 Dashboard Highlights

* Clean and structured UI
* Interactive visuals (cards, tables, slicers)
* Dynamic match selection logic
* Real-time-like scorecard experience

---

## ⚠️ Important Notes

* Dashboard works best with:

  * Proper **match_id filtering**
  * Cleaned dataset (stage, team names)
* Some measures depend on:

  * Single match context
  * Season-based filtering

---

## 💡 Future Improvements

* Add predictive analytics (match outcome prediction)
* Include player-level deep analytics
* Add venue-based performance insights
* Improve UI with custom themes

---

## 👨‍💻 Author

**Sumit Tripathi**
📌 Passionate about Data Analytics & Visualization

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and share your feedback!
