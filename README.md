# Global Country Indicators — Tableau Storytelling & Interactive Analytics

An interactive **Tableau** analytics workbook (`Mazen_Tableau_Mini_Project.twbx`) comprising **9 worksheets**, **4 linked dashboards**, and a **6-point analytical Story** exploring global economic, demographic, and health indicators across the `Country Data Comparison.csv` cross-sectional snapshot.

Developed by **Mazen Barhoma** as **Mini-Project 3** in the **Digital Egypt Pioneers Initiative (DEPI) — Data Analysis Track**.

---

## Dashboard Preview

### 1. Country Indicators Overview
World choropleth map and Top N ranked country bar chart controlled dynamically by `Select Metric`, `Top N`, and `Min GDP` parameters, with cross-highlight from the map to the ranking.

![Country Indicators Overview](screenshots/01_country_indicators_overview.png)

### 2. Relationships & Patterns
GDP per capita vs. life expectancy scatter plot (logarithmic trend line), population treemap colored by income group, `Grouping Income` × `Health Risk Level` heat map, and average life expectancy line chart.

![Relationships & Patterns](screenshots/02_relationships_and_patterns.png)

### 3. Anomalies & Health Insights
Inflation box-and-whisker outlier analysis across income tiers, Top 10 countries by adult HIV prevalence (concentrated in Southern Africa), and Birth Rate vs. Infant Mortality scatter with linear trend line.

![Anomalies & Health Insights](screenshots/03_anomalies.png)

### 4. Conclusion
Executive synthesis highlighting key takeaways on income-health gradients, outlier focus, and dataset limitations.

![Conclusion](screenshots/04_conclusion.png)

---

## Data Preparation

- **Source:** `Country Data Comparison.csv` (45 indicators across 263 countries and territories; single cross-sectional snapshot with no date column).
- **Schema & Name Cleaning:** Removed the datatype-label header row and standardized `Congo Republic of the` → `Republic of the Congo`.
- **Scope Filtering:** Excluded 22 unmappable entries (mostly uninhabited islands/territories) and the `#European Union` aggregate row to prevent double-counting.
- **Missing Values:** Kept missing observations as `Null` / `No Data` (rendered in gray, never imputed as zero).

---

## Parameters & Calculated Fields

### Interactive Parameters (3)
| Parameter | Purpose | Options / Range |
| :--- | :--- | :--- |
| **`Select Metric`** | Dynamically switches the active indicator on Map & Top N | `GDP per Capita`, `Life Expectancy`, `Infant Mortality`, `Inflation`, `Unemployment` |
| **`Top N`** | Controls the number of ranked countries shown | `5` to `30` (default `15`) |
| **`Min GDP`** | Filters countries by minimum GDP per capita threshold | `0` to `60,000` |

### Calculated Fields (7)
- **`Grouping Income`**: Bins `GDP - per capita` into `Lowest` (`< 2,000`), `Lower Middle` (`< 6,000`), `Higher Middle` (`< 16,000`), `Highest` (`>= 16,000`), and `No Data`.
- **`Health Risk Level`**: Classifies `Infant mortality rate(deaths/1000 live births)` into `Low` (`< 10`), `Medium` (`< 40`), `High` (`>= 40`), and `No Data`.
- **`Metric Value`**: `CASE` statement driven by `Select Metric`.
- **`Top N Filter`**: `RANK_UNIQUE(SUM([Metric Value])) <= [Top N]`.
- **`GDP Filter`**: `[GDP - per capita] >= [Min GDP]`.
- **`Trade Balance`**: `[Exports] - [Imports]`.
- **`Internet Spreading %`**: `[Internet users] / [Population]`.

---

## Worksheets Overview (9 Worksheets across 7 Chart Types)

| Worksheet | Chart Type | Analytical Focus |
| :--- | :--- | :--- |
| **`Map`** | Filled Map | World map colored by the selected `Metric Value` |
| **`Top N`** | Bar Chart | Top `N` countries ranked by the selected metric |
| **`Scatter`** | Scatter + Log Trend Line | GDP per capita vs. life expectancy |
| **`Tree Map`** | Treemap | Population by country, colored by income group |
| **`Heat Map`** | Highlight Table | Country counts across `Grouping Income` × `Health Risk Level` |
| **`Line Chart`** | Line Chart | Average life expectancy across income levels |
| **`Box Plot`** | Box-and-Whisker | Inflation outliers across income groups |
| **`Birth vs Infant`** | Scatter + Linear Trend Line | Birth rate vs. infant mortality |
| **`Top 10 HIV`** | Bar Chart | Top 10 countries by adult HIV prevalence |

---

## Dashboards & Interactivity (4 Dashboards)

1. **`Country Indicators Overview`**: Combines `Map` and `Top N` bar chart, controlled dynamically by `Select Metric`, `Top N`, and `Min GDP` parameters with a **Highlight action** from `Map → Top N`.
2. **`Relationships & Patterns`**: Pairs `Scatter`, `Tree Map`, `Heat Map`, and `Line Chart` with an `Income Group` filter and a **Filter action** from `Heat Map → Scatter` and `Tree Map`.
3. **`Anomalies`**: Highlights extreme outliers via the inflation `Box Plot`, `Top 10 HIV` bar chart, and `Birth vs Infant` scatter plot.
4. **`Conclusion`**: Summarizes key takeaways and data notes, connected across all dashboards via navigation buttons.

---

## The 6-Point Story (`Story 1`) & Key Findings

1. **Uneven Wealth Distribution:** Top GDP per capita is concentrated in Western Europe, North America, and small high-GDP territories (e.g., Jersey, British Virgin Islands).
2. **Income & Life Expectancy:** Richer countries live longer with diminishing returns—each doubling of GDP per capita adds roughly **5 years** (`R² = 0.53`, `p < 0.0001`).
3. **Income & Health Risk:** High-income countries fall almost entirely in the **Low** infant-mortality risk tier, whereas the lowest-income countries are predominantly **High** risk.
4. **Birth Rate & Infant Mortality:** Birth rate explains ~**70%** of the variation in infant mortality (`R² = 0.70`, `p < 0.0001`)—noting correlation, not causation.
5. **Extreme Anomalies:** Inflation reached ~`133%` in Zimbabwe, and adult HIV prevalence peaked near `39%` in Swaziland (**9 of the top 10** HIV-prevalence countries are in Southern Africa).
6. **Key Takeaways & Limitations:**
   - Single cross-sectional snapshot with no date dimension (trends are across income tiers, not time).
   - Reference year and currency are undocumented in the source file.
   - Small territories inflate per-capita metrics; several indicators have missing values; all observed relationships represent correlation rather than causation.

---

## Repository Structure

```text
.
├── Mazen_Tableau_Mini_Project.twbx   # Packaged Tableau workbook (includes embedded Hyper extract)
├── Tableau_Mini_Project_Report.pdf   # Full project report (PDF)
├── Mini_Project_3_Report.docx        # Full project report (Word)
├── Country Data Comparison.csv       # Raw dataset
├── screenshots/                      # High-resolution dashboard PNG exports
├── .gitignore
└── README.md
```

### How to Open
1. Clone or download this repository.
2. Open **`Mazen_Tableau_Mini_Project.twbx`** directly in **Tableau Public Desktop** or **Tableau Desktop** (the `.twbx` packages the Hyper data extract inside, so no external path setup is needed).
3. To view the written methodology and findings directly on GitHub without Tableau installed, open **`Tableau_Mini_Project_Report.pdf`**.

---

## Author

**Mazen Barhoma**  
Software Engineering Student & Data Analyst — DEPI Data Analysis Track (Mini-Project 3)
