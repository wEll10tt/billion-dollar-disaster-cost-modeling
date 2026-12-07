# Data

## Files

| File | Contents |
|---|---|
| `processed/billion_dollar_events_1980_2024.csv` | The modeling dataset: 400 U.S. billion-dollar disasters (1980 through Q3 2024) with the added fields below |
| `raw/nasa_gistemp_monthly.csv` | NASA GISTEMP global surface temperature anomaly by month (°C) |
| `raw/nasa_gistemp_GLB.Ts+dSST.csv` | NASA GISTEMP global land-ocean temperature anomaly table (monthly, annual and seasonal means) |

## Sources

- **NOAA NCEI, U.S. Billion-Dollar Weather and Climate Disasters**, archive accession 0209268 (events file `events-US-1980-2024-Q3.csv`, downloaded January 2025). NOAA stopped updating this product after the 2024 data, so the archive is now frozen.
- **NASA GISS Surface Temperature Analysis**, global land-ocean temperature anomalies.

Both are U.S. government data and are shared here with attribution.

## Processed dataset columns

| Column | Description | Origin |
|---|---|---|
| `ID` | Event identifier (1–400) | Added |
| `Name` | Event name, e.g. "Hurricane Allen (August 1980)" | NOAA |
| `Disaster` | Disaster type (7 categories: Severe Storm, Tropical Cyclone, Flooding, Drought, Winter Storm, Wildfire, Freeze) | NOAA |
| `CPI-Adjusted Cost` | Total damages in millions of dollars, adjusted for inflation | NOAA |
| `Deaths` | Deaths attributed to the event | NOAA |
| `Begin Date Year`, `Begin Date Month` | Split from NOAA's begin date in Excel | Derived |
| `GIS Global Temperature Anomaly` | NASA monthly global anomaly (°C) for the event's begin month | Joined from NASA |
| `Season` | Winter (Dec–Feb), Spring (Mar–May), Summer (Jun–Aug), Fall (Sep–Nov) | Derived |

## Data notes

- **Hurricanes Helene and Milton (rows 399–400).** These occurred shortly before the analysis, and NOAA's dataset listed their costs as "TBD" at download (January 2025). Values were filled in from estimates available at the time. Later official figures are higher (Helene: $78.7B and 250 deaths, NHC Tropical Cyclone Report, April 2025; Milton: $34.3B, NCEI), so these two records likely understate cost.
- **One missing temperature anomaly** value (399 of 400 rows have one).
- NOAA's original file also includes end dates and other fields that were dropped during preparation.
