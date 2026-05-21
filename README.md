# SCT_DS_4
# Task 04 — Traffic Accident Data Analysis

An end-to-end exploratory data analysis (EDA) of US traffic accident records, identifying patterns across time, weather, road features, and geography, with both static and interactive visualizations.

---

## Objective

Analyze traffic accident data to uncover patterns related to:
- Road conditions and features
- Weather conditions
- Time of day, day of week, and seasonal trends
- Geographic hotspots across the US

---

## Dataset

**Source:** [US Accidents (March 2023) — Kaggle](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents)

| Property | Details |
|---|---|
| File | `US_Accidents_March23.csv` |
| Rows loaded | 500,000 (configurable via `nrows`) |
| Key columns | `Severity`, `Start_Time`, `Start_Lat/Lng`, `Weather_Condition`, `State`, road feature flags |

> To load the full dataset, remove the `nrows=500000` argument in Step 2.

---

## Project Structure

```
SCT_DS_4.ipynb                  # Main analysis notebook
01_severity_distribution.png    # Bar + pie chart of accident severity levels
02_time_patterns.png            # Hourly and daily accident counts
03_heatmap_hour_day.png         # Heatmap of accidents by hour × day of week
04_weather_analysis.png         # Weather condition breakdown and severity mix
05_time_trends.png              # Monthly and yearly trend charts
06_road_features.png            # Road feature impact on count and severity
07_state_analysis.png           # Top 10 states by count and average severity
accident_hotspot_map.html       # Interactive Folium heatmap (open in browser)
interactive_chart.html          # Interactive Plotly hourly severity breakdown
```

---

## Requirements

Install dependencies with:

```bash
pip install pandas numpy matplotlib seaborn folium plotly
```

Or run Step 1 of the notebook, which installs everything automatically.

| Library | Purpose |
|---|---|
| `pandas` | Data loading and manipulation |
| `numpy` | Numerical operations |
| `matplotlib` / `seaborn` | Static visualizations |
| `folium` | Interactive geographic heatmap |
| `plotly` | Interactive bar chart |

---

## How to Run

1. Download the dataset from Kaggle and note its file path.
2. Update `FILE_PATH` in **Step 2** of the notebook to point to your local CSV.
3. Run all cells top to bottom (`Kernel → Restart & Run All`).
4. Output images and HTML files are saved in the working directory.
5. Open `accident_hotspot_map.html` and `interactive_chart.html` in a browser for interactive views.

---

## Analysis Steps

| Step | Description |
|---|---|
| 1 | Install and import libraries |
| 2 | Load dataset (500k rows) |
| 3 | Explore schema, data types, and missing values |
| 4 | Clean and preprocess — parse timestamps, engineer features, simplify weather categories |
| 5 | Severity distribution — bar chart and pie chart |
| 6 | Time-of-day patterns — hourly line chart and day-of-week bar chart |
| 7 | Heatmap — accidents by hour × day of week |
| 8 | Weather analysis — accident count and severity breakdown by weather category |
| 9 | Monthly and yearly trends |
| 10 | Road feature impact — average severity and count at each road feature |
| 11 | Top 10 states by accident count and average severity |
| 12 | Interactive Folium hotspot map (50k sampled points) |
| 13 | Interactive Plotly chart — hourly accidents broken down by severity |
| 14 | Summary of key findings printed to console |

---

## Key Findings

- **Severity:** The vast majority of accidents are Severity 2 (moderate). Severity 4 (extreme) is rare.
- **Peak hours:** Rush hours — 7–9 AM and 4–7 PM — see the highest accident volumes.
- **Weekly pattern:** Weekdays are more accident-prone than weekends; Friday evenings are especially high-risk.
- **Weather:** Most accidents occur in clear weather (due to higher traffic volume), but Snow/Ice and Foggy conditions correlate with higher severity scores.
- **Seasonality:** Accidents peak in winter months (October–January).
- **Road features:** Traffic signals and junctions are the most common accident locations.
- **Geography:** California leads all states in accident count.

---


## License

This project is for educational and portfolio purposes. The dataset is subject to its own license on Kaggle — please review it before any commercial use.
