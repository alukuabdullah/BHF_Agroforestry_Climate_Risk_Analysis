# BHF Agroforesty Climate Risk Analysis

### Project Overview
An end-to-end data pipeline and analysis assessing drought and heat 
stress risk at BHF's agroforestry site in Kwali Area Council, Abuja, 
to support planting decisions. Built to answer a practical question: 
which months carry the highest risk for new tree/crop establishment, 
and has that risk changed over the past decade?

### Data Pipeline
- **Source:** Open-Meteo Historical Weather API (free, no API key required)
- **Ingestion:** Manual CSV download via Open-Meteo's website (an 
  earlier attempt used Power Query's direct API call and JSON 
  parsing, which worked but was dropped in favor of the simpler 
  website download once accurate farm coordinates were available)
- **Transformation:** Minimal  -  the downloaded CSV already arrives 
  in a clean daily format; date/month/year derived fields were 
  added afterward in SQL
- **Storage:** SQL Server, `bhfweather` table (via SSMS Import Flat 
  File Wizard)
- **Note:** This pipeline currently uses a manual-trigger refresh 
  (website download → CSV → SSMS import), not a fully automated 
  schedule. A natural next step would be automating this with 
  Python or SSIS  -  either scripting the API call directly, or 
  scheduling the SQL Server import.

### Dataset
- **Coverage:** Daily weather data, BHF farm site, Kwali Area Council, 
  Abuja (lat 8.8230715, long 6.9403335  -  actual farm GPS coordinates, 
  taken on-site)
- **Period:** January 2015 – December 2025 (11 years, 4,015 days)
- **Variables:** Max Temperature (°C), Precipitation Sum (mm), 
  Reference Evapotranspiration (ET0, mm)

### Defined Risk Thresholds
- **Heat-stress day:** Max temperature ≥ 35°C
- **Drought-risk day:** Zero rainfall AND evapotranspiration above 
  the dataset's overall average (a simplified proxy, not a formal 
  drought index)

### A Note on Data Accuracy
An earlier version of this analysis used estimated coordinates 
roughly 10km from the farm's actual location, and covered only 
2015–2024. After getting the farm's precise GPS coordinates on-site 
and extending the dataset through 2025, the corrected numbers told a 
meaningfully different story  -  drought risk came in over three times 
higher than the original estimate suggested. This is a reminder that 
"close enough" location data is fine for a rough sketch, but not for 
numbers meant to inform a real planting decision. All findings below 
reflect the corrected, verified dataset.

### Analysis Questions & Key Findings

**Q1: Year-over-Year Trend (2015–2025)**
No clear uninterrupted trend across the full period, though the two 
most recent years (2024: 34.26°C, 2025: 34.55°C) are both above 34°C 
 -  a level only reached once before, in 2017 (34.32°C). Worth 
monitoring in future years rather than treated as a confirmed trend. 
Rainfall remains volatile with no clean directional pattern, ranging 
from 544mm (2021) to 1,292mm (2016).

**Q2: Drought-Risk Days per Year**
Ranged from 132 (2019) to 194 (2024). The two most recent years 
(2024: 194, 2025: 185) are among the highest in the 11-year span  -  
consistent with the elevated temperatures seen in the same years, 
though still only 2 data points and not a confirmed long-term trend.

**Q3: Heat-Stress Days per Year**
Ranged from 124 (2022) to 203 (2025, the highest in the dataset). 
Same pattern as Q2  -  the two most recent years (2024: 193, 2025: 203) 
are the highest recorded, echoing the same recent-years signal seen 
in both temperature and drought risk.

**Q4: Highest-Risk Months**
November through April show consistently high risk. January is the 
most extreme  -  drought-risk conditions on 96.8% of days, heat stress 
on 86.8% of days, across the 11-year dataset. May and October are 
transition months: not as severe as the Nov–Apr window, but not safe 
either (May: 29.0% drought risk, 40.5% heat stress). June through 
September is the clearly safe window, with drought risk falling as 
low as 0.3% (August) and heat stress as low as 0% (August, September).

**Q5: Early Period (2015–2017) vs. Recent Period (2023–2025)**
- Average max temperature: 33.73°C → 34.17°C
- Drought-risk rate: 43.16% → 49.00%
- Heat-stress rate: 44.43% → 47.99%

Both drought and heat stress risk increased meaningfully between the 
early and recent periods  -  a more significant shift than an earlier, 
location-imprecise version of this analysis had suggested. This is a 
real, measurable change, though still based on only two 3-year 
windows within an 11-year dataset.

### Recommendations

1. **Recommended planting window: June–September.** This four-month 
   stretch has the lowest combined drought and heat risk in the 
   dataset (drought risk under 5.2%, heat stress under 3% in every 
   month of this window).

2. **Avoid new planting from November through April.** This six-month 
   window carries the highest combined risk, with January showing 
   drought-risk conditions on 96.8% of days.

3. **Treat May and October as caution months**, not safe and not as 
   severe as the Nov–Apr window  -  irrigation should be available as 
   a contingency if planting can't be avoided in these months.

4. **Both drought and heat stress risk have increased from the early 
   to the recent period**  -  irrigation infrastructure investment 
   should account for a higher-risk baseline than a decade ago, not 
   the historical average.

5. **Treat trend findings as directional, not conclusive.** With only 
   11 years of data, year-to-year variability is real. A longer time 
   series or formal statistical trend test would strengthen 
   confidence in the increases noted in Q5.

6. **This analysis assesses climate risk only**  -  it does not account 
   for the specific biological establishment period a given crop or 
   tree species needs. Pairing this with agronomic knowledge of the 
   specific species being planted would sharpen the recommendation 
   further.

### Dashboard
Single-page Power BI dashboard covering:
- 3 header cards: Recommended Planting Window (Jun–Sept), Avoid 
  Planting Window (Nov–April), Transition Months (May, Oct)
- Monthly Risk Profile (drought risk rate & heat stress rate by month)
- Early vs Recent Decade Comparison table (temp, drought rate, heat rate)

![BHF Climate Risk Dashboard](kwali-climate-dashboard.png)

### Tools Used
- **Open-Meteo (website CSV export)**  -  data ingestion
- **SQL Server (T-SQL)**  -  ALTER TABLE/UPDATE for derived columns, 
  CTEs, conditional aggregation (CASE WHEN inside SUM/AVG), 
  subqueries, GROUP BY across time periods
- **Power BI**  -  DAX measures (CALCULATE, DIVIDE, SWITCH, 
  SELECTEDVALUE), interactive dashboard
- **Power Query**  -  used in an earlier iteration for direct API 
  ingestion (JSON parsing); not part of the final pipeline, but 
  demonstrates the underlying technique

### SQL Skills Demonstrated
- ALTER TABLE and UPDATE to add and populate derived risk-flag columns
- Conditional aggregation using CASE WHEN inside SUM/AVG for 
  side-by-side period and category comparisons
- CTEs to avoid nested-aggregate restrictions
- CROSS JOIN to broadcast a single calculated value (overall average) 
  across all rows for comparison
- Correct handling of integer vs. decimal division in aggregate 
  calculations
- Threshold-based risk classification from raw continuous data

### Power BI Skills Demonstrated
- CALCULATE and DIVIDE for rate-based measures
- SWITCH and SELECTEDVALUE for period-based comparison tables
- Handling SQL Server BIT (boolean) columns correctly in DAX
- Diagnosing and resolving a data-refresh caching issue by fully 
  reconnecting the data source

### Files
- `kwali_weather_pipeline.pq`  -  Power Query M script (API ingestion + transformation)
- `bhf_climate_analysis.sql`  -  all analysis queries with comments
- `BHF_Climate_Risk_Dashboard.pbix`  -  Power BI dashboard

### Working With AI on This Project
This project was built with AI assistance (Claude) as a learning 
tool. Worth documenting plainly, since I'm not an experienced data 
engineer and think being upfront about this is part of showing real 
capability, not just a finished result.

**How AI was used:** explaining unfamiliar DAX and SQL concepts with 
the reasoning behind them, not just handed-over answers; helping 
debug technical obstacles, including a Power BI engine error with no 
clear public documentation, resolved by moving the calculation to SQL 
instead; reviewing my queries and interpretations for errors before 
they became part of the final analysis.

**What I did myself:** wrote and debugged every SQL query and DAX 
measure independently; made the analytical decisions  -  which risk 
thresholds to use, which time periods to compare, what the findings 
mean for a planting recommendation; caught real mistakes along the 
way (a mismatched filter condition, an approximate location that 
turned out to matter) rather than accepting output without checking it.

---
*Weather data sourced from Open-Meteo (CC BY 4.0). Risk thresholds 
are simplified proxies defined for this analysis, not formal 
meteorological or agronomic drought/heat indices.*
