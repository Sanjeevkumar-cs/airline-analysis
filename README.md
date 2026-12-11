<div align="center">
  <img src="https://drive.google.com/thumbnail?id=1mbTPMcxlQl_nQ55XlzSl8OEmEIGRyAPy&sz=w2000" width="90%" alt="Airline Delay Analysis Banner">
</div>

<h1 align="center">✈️ Airline Delay Analysis & Operational Business Insights</h1>
<h2 align="center">by Sanjeev Kumar</h2>
<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Matplotlib%20%26%20Seaborn-Visualization-orange" alt="Visualization">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
</p>

## 📌 Project Overview

An end-to-end exploratory data analysis (EDA) and statistical analytics project examining **171,666 monthly aggregated U.S. airline arrival records** spanning **August 2013 to August 2023** across **21 unique airline carriers** and **395 unique airports**.

Flight delays represent one of the most expensive operational challenges in aviation, directly impacting passenger satisfaction, crew scheduling, gate management, and connecting flights. This project transforms raw arrival statistics into actionable business strategy through data quality auditing, volume-weighted benchmarking, multi-year and seasonal trend analysis (including the 2020–2021 COVID-19 disruption), root-cause attribution, and **14 publication-grade visualizations**.

> **Analytical Note:** Because this dataset contains **monthly aggregated statistics** per airline and airport rather than individual flight-level records, all comparative KPIs (`delay_percentage`, `cancellation_percentage`, `diversion_percentage`) are calculated using **volume-weighted aggregations** instead of unweighted row averages.

---

## 📊 Key Findings & Executive Scorecard

### 🏆 Top 3 Best-Performing Airlines *(≥500K Flights, Volume-Weighted)*
1. **Hawaiian Airlines (`HA`)** — `12.35%` delay rate | `0.67%` cancellation rate (`727K` flights)
2. **Delta Air Lines (`DL`)** — `13.84%` delay rate | `0.99%` cancellation rate at mega-carrier scale (`8.66M` flights) and #1 multi-year consistency (`2.62%` std dev)
3. **Endeavor Air (`9E`)** — `13.68%` delay rate (`1.47M` flights), followed closely by **Alaska Airlines (`AS`)** (`15.96%` delay, `1.30%` cancellation)

### ⚠️ Top 3 Mega-Hub Airports Requiring Urgent Improvement *(≥1M Flights)*
1. **Chicago O'Hare (`ORD`)** — #1 in total delay minutes (`40.51M`), #1 in delayed flights (`535.9K`), and #1 in NAS delays (`12.61M` min)
2. **Newark Liberty (`EWR`)** — Highest weighted delay rate among major hubs (`~24.0%`), driven by severe Northeast airspace (NAS) congestion
3. **San Francisco International (`SFO`)** — Second-highest mega-hub delay rate (`23.02%`) and `23.69M` delay minutes due to coastal fog and runway-spacing NAS bottlenecks

### 🔍 Root-Cause Delay Attribution
| Root Cause | Total Delay Minutes | Share of Total Delays |
|---|---|---|
| **Late Aircraft Delay** | `283.14M` | **38.96%** |
| **Carrier Delay** | `246.37M` | **33.90%** |
| **NAS Delay** | `157.82M` | **21.72%** |
| **Weather Delay** | — | **5.25%** |
| **Security Delay** | — | **0.17%** |

### 💡 Core Analytical Insights
- **Airline-Controllable Factors Dominate:** Late Aircraft (`38.96%`) and Carrier issues (`33.90%`) account for **72.9%** of all delay minutes, proving internal execution—not weather—is the primary driver of delays.
- **Post-Pandemic Punctuality Hit a 10-Year Low:** Following an artificial 2020 dip (`9.21%` delay rate, `5.99%` cancellations), weighted delay rates surged to **20.46% in 2022** and **22.52% in 2023**.
- **Volume Does Not Equal Inefficiency:** Airport flight volume has virtually zero correlation with weighted delay rates (`r = +0.04`). Atlanta (`ATL`, `3.56M` flights, `14.29%` delay) proves mega-hubs can operate reliably.
- **Bi-Modal Seasonal Stress:** Peak disruption occurs in **June–August** (`20.0%–22.7%` delay rates, with July hitting `4.82M` weather delay minutes) and **December** (`21.2%`).
- **Cascading Turnaround Risk:** Point-to-point carriers like Southwest Airlines absorb **50.3%** of their delay minutes from Late Aircraft propagation.

---

## 🎯 Strategic Business Recommendations

1. **Insert Turnaround Buffers & Spare Aircraft:** Add 10–15 minute block-time buffers during afternoon/evening banks and position standby aircraft at high-propagation hubs (`ORD`, `DFW`, `DEN`, `MDW`).
2. **Predictive Maintenance & Crew-Reserve Optimization:** Target the `33.90%` Carrier Delay share with IoT sensor-based predictive maintenance and dynamic reserve-crew positioning, especially for ULCCs (`F9`, `G4`, `NK`).
3. **Seasonal Schedule Smoothing:** Trim peak-hour arrival bank density by `5%–8%` during summer thunderstorm afternoons (June–August) and December holiday peaks at weather/NAS-sensitive hubs.
4. **Expand FAA/Airline Collaborative Decision Making (CDM):** Prioritize NextGen trajectory-based operations and slot-timing coordination at `ORD`, `EWR`, `LGA`, and `SFO`.
5. **Volume-Weighted Executive KPIs:** Replace unweighted averages with volume-weighted delay %, cancellation %, and year-over-year consistency scorecards.

---

## 🧹 Data Cleaning & Feature Engineering

- **Raw Dataset:** `171,666` rows × `21` columns (`Airline_Delay_Cause.csv`), `0` exact or logical duplicates.
- **Missing Value Treatment:**
  - Dropped `240` rows (`0.14%`) where `arr_flights` and all operational metrics were `NaN`.
  - Imputed `0` for `203` rows (`0.12%`) where `arr_flights` existed but `arr_del15` was `NaN` (100% of flights were cancelled or diverted).
- **Cleaned Dataset (`df_clean`):** `171,426` rows × `23` columns.
- **Engineered Features:** `date`, `month_name`, `delay_percentage`, `cancellation_percentage`, and `diversion_percentage` (with safe zero-denominator handling).

---

## 📂 Dataset Schema

| Column Group | Description |
|---|---|
| `year`, `month`, `date`, `month_name` | Temporal dimensions for seasonality and multi-year trend analysis |
| `carrier`, `carrier_name` | Airline IATA code and full carrier name (21 unique carriers) |
| `airport`, `airport_name` | Airport IATA code and full airport name (395 unique airports) |
| `arr_flights`, `arr_del15` | Total arriving flights and flights delayed ≥ 15 minutes |
| `arr_cancelled`, `arr_diverted` | Cancelled and diverted arriving flight counts |
| `*_ct` (5 causes) | Delayed flight counts attributed to Carrier, Weather, NAS, Security, and Late Aircraft |
| `arr_delay`, `*_delay` (5 causes) | Total arrival delay minutes and breakdown across the 5 root causes |
| `delay_percentage`, `cancellation_percentage`, `diversion_percentage` | Engineered KPIs normalizing performance across carrier and airport sizes |

---

## 🛠️ Tools & Technologies

- **Language:** Python 3.x
- **Data Manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn (configured with a custom executive aviation color theme)
- **Environment:** Jupyter Notebook

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
