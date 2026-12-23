# IPL Analysis 2008-2026

## Project Overview
This project is an interactive **IPL Analysis Dashboard** built in Microsoft Excel covering **19 seasons of the Indian Premier League (2008–2026)**. The dashboard provides actionable insights into team dominance, Orange Cap and Purple Cap leaders, Player of the Match trends, toss impact, and season-by-season performance.

A key highlight of this project is **rule-accurate data cleaning**—ensuring that Super Over match outcomes are counted as team wins in the match results, while Super Over deliveries are excluded from individual player statistics (Orange Cap, Purple Cap, and Top Scores) per official IPL guidelines.

---

## Tools & Features Used
* **Microsoft Excel** (Data Cleaning, Modeling & Visualization)
* **Pivot Tables & Pivot Charts** (Dynamic Aggregations & Top-N Filtering)
* **Interactive Slicers** (Season-wise Filtering from 2008 to 2026)
* **Data Standardization & Rule-Based Cleaning** (Super Over adjustments & naming consistency)
* **KPI Cards & Custom Dashboard Layout**

---

## Project Highlights
* **19 Seasons Covered (2008–2026):** Complete historical analysis across all IPL seasons.
* **Official IPL Rule Compliance:** Cleaned match and ball-by-ball records so Super Over tie-breakers count toward team wins without skewing player batting or bowling records.
* **Interactive Season Slicer:** Dynamically filter all KPIs and charts by any specific year (`2008`–`2026`) or view all-time stats.
* **Top Performers Tracking:** Dedicated visuals for **Orange Cap** (Most Runs), **Purple Cap** (Most Wickets), and **Player of the Match** awards.

---

## Key Insights
* **Team Dominance:** Identifies the most successful franchises based on total match wins (including Super Over victories) and season championships.
* **Batting & Bowling Leaders:** Highlights top run-scorers (**Orange Cap**) and wicket-takers (**Purple Cap**) across individual seasons and overall history.
* **Match Impact Players:** Tracks players with the highest **Player of the Match** awards (filtered cleanly to exclude `"None"` / no-result entries).
* **Toss & Match Trends:** Analyzes how toss decisions (batting vs. bowling first) influence match outcomes across seasons.

---

## Data Cleaning & Transformation
Performed thorough data preparation to ensure 100% accuracy across all Pivot Tables:
* **Super Over Rule Adjustment:**
  * Included Super Over tie-breaker outcomes in overall **Team Wins** and match results.
  * Excluded Super Over balls, runs, and wickets from **Player Statistics** (Orange Cap, Purple Cap, Top Scores) per official IPL rules.
* **Standardized Team & Venue Names:** Unified renamed franchises (e.g., *Delhi Daredevils → Delhi Capitals*, *Kings XI Punjab → Punjab Kings*, *Royal Challengers Bangalore → Royal Challengers Bengaluru*) and duplicate stadium names.
* **Handled Null & Invalid Entries:** Filtered out `"None"` / no-result records from Player of the Match analysis.
* **Formatted Season Years:** Standardized season labels into clean 4-digit years (`2008`–`2026`) for seamless slicer interaction.

---

## Dashboard Preview

### Main IPL Dashboard (2008–2026)
![IPL Dashboard](IPL_Dashboard.png)
---



---
## Files Included
* [`IPL_Analysis_2008_2026.xlsx`](IPL_Analysis_2008_2026.xlsx) – Complete Excel workbook containing cleaned datasets, Pivot Tables, and the interactive dashboard.
* [`IPL_Dashboard.png`](IPL_Dashboard.png) – High-resolution screenshot of the final dashboard.

* ---

## Author
**Amar Gaikwad**  
Data Analyst | Excel • Power BI • SQL  
[LinkedIn Profile](https://linkedin.com)

