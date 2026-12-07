# Billion-Dollar Weather Disaster Cost Modeling

Predicting the inflation-adjusted cost of U.S. billion-dollar weather and climate disasters (1980–2024) with linear regression and decision tree models in SAS Enterprise Miner, using NOAA disaster records joined to NASA global temperature anomalies.

**Course:** MIS530 Predictive Analytics, Colorado State University Global (February 2025)

![Decision tree, 70/30 partition](images/decision-tree-70-30.png)

---

## Contents

- [Business problem](#business-problem)
- [Hypotheses](#hypotheses)
- [Data](#data)
- [Approach](#approach)
- [Results](#results)
- [Business application](#business-application)
- [Limitations](#limitations)
- [Repository contents](#repository-contents)
- [Course work vs. portfolio additions](#course-work-vs-portfolio-additions)

## Business problem

Which factors drive the cost of major weather disasters? Insurers could use the answer to estimate annual losses and set premiums, and government agencies could use it to allocate disaster-readiness funds. The project identifies the main predictors of CPI-adjusted damages and the disaster types with the highest financial impact.

## Hypotheses

- **H1:** Disaster type, season and global temperature anomaly significantly affect CPI-adjusted damages. *H0: no relationship.*
- **H2:** Higher global temperature anomalies are associated with higher damages. *H0: no significant correlation.*

## Data

400 events from NOAA NCEI's [Billion-Dollar Weather and Climate Disasters](https://www.ncei.noaa.gov/access/billions/) dataset (1980 through Q3 2024), each joined to NASA's global temperature anomaly for the month it began. Details, sources and column definitions are in [`data/README.md`](data/README.md).

| Measure | Value |
|---|---|
| Events | 400 |
| Most common disaster types | Severe Storm 50.75%, Tropical Cyclone 16.5% |
| Most common seasons | Spring 39.0%, Summer 29.5% |
| CPI-adjusted cost | mean $7.0B, median $2.4B, max $200.0B (skewness 6.91) |
| Temperature anomaly | −0.01 °C to 1.48 °C, mean 0.73 °C |

Costs are heavily right-skewed: a few extreme events, mainly major hurricanes, account for a large share of total damages.

## Approach

1. **Prepare the data in Excel.** Split NOAA's begin date into year and month, drop end dates, join the NASA monthly anomaly, and add a **Season** field (Winter Dec–Feb, Spring Mar–May, Summer Jun–Aug, Fall Sep–Nov) to capture seasonal patterns with less noise than individual months.
2. **Assign variable roles in SAS Enterprise Miner.**

   | Role | Variables |
   |---|---|
   | Target | CPI-adjusted cost |
   | Inputs | Disaster type, season, begin year, temperature anomaly |
   | Rejected | Month (covered by season), event name (unique to each event), deaths (an outcome of a disaster, not a predictor of its cost) |

   An early decision tree split on Deaths, which prompted its removal as a predictor.
3. **Build two models:** linear regression as an interpretable baseline, and a decision tree to capture nonlinear effects and handle the categorical inputs. Neural networks were ruled out for this sample size, and random forests for interpretability.
4. **Compare data partitions** (training/validation 60/40, 70/30, 80/20) using RMSE for regression and RASE for the tree, both in $ millions.

## Results

**The decision tree with a 70/30 partition had the lowest validation error of any model.**

| Partition | Regression train RMSE | Regression validation RMSE | Tree train RASE | Tree validation RASE |
|---|---|---|---|---|
| 60/40 | 9,987.54 | 20,247.73 | 15,110.23 | 18,201.94 |
| **70/30** | 13,597.95 | 18,672.10 | 17,430.22 | **12,964.94** |
| 80/20 | 13,112.00 | 20,979.92 | 16,596.28 | 14,825.10 |

The 70/30 split gave the lowest validation error for both models. Regression's large gap between training and validation error suggests the linear model did not generalize well to these skewed, nonlinear data.

![Error by partition ratio](images/partition-comparison.png)

**What drives cost:** every split in the final tree is on **disaster type**; it was the only variable used. Average cost per event in each leaf ($ millions):

| Tree leaf | Avg. cost (train) | Avg. cost (validation) |
|---|---|---|
| Tropical cyclone | 22,485 | 20,214 |
| Drought | 12,014 | 10,925 |
| Flooding, freeze, winter storm and other types (label truncated in SAS) | 5,092 | 4,402 |
| Severe storm | 2,534 | 2,497 |

**Hypotheses:**
- **H1 partly supported.** Disaster type is strongly associated with cost. Season and temperature anomaly did not appear in the tree, so any effect they have may be indirect (through which disasters occur).
- **H2 not established.** The descriptive analysis did not test the correlation between temperature anomaly and damages; the course report notes that further correlation testing would be required.

## Business application

- **Insurers:** set premiums and reserves by exposure to high-cost disaster types (tropical cyclones and droughts).
- **Emergency planners:** prioritize relief funding and preparedness for the disaster types that historically cause the greatest losses.
- **Policymakers:** build these cost differences into long-term mitigation planning.

## Limitations

- **Small, skewed sample.** 400 events with a few extreme outliers (maximum $200B); high maximum absolute errors reflect this.
- **No code.** SAS Enterprise Miner is a visual tool and the project flow was not exported; the processed dataset and reported results are the reproducible record.
- **Two placeholder values.** Helene and Milton (2024) were listed as "TBD" by NOAA when the data was downloaded; estimates available at the time were used, and later official figures are higher (see [`data/README.md`](data/README.md)).
- **Report wording.** The course report describes the temperature anomaly distribution as right-skewed, while its own statistics show skewness of −0.08 (roughly symmetric). It also calls the tree's training and validation errors close; at 17,430 vs. 12,965 they differ more than that suggests. Neither affects the model comparison.
- **One missing temperature anomaly** value in the processed data, although the report states there was no missing data.
- **National level only.** No geographic variables; the report suggests adding regions and testing ensemble models such as random forests.

## Repository contents

| Path | What it is |
|---|---|
| `docs/Predictive_Analytics_Billion_Dollar_Weather_Events.pdf` | Full course report (portfolio copy) |
| `data/processed/billion_dollar_events_1980_2024.csv` | Modeling dataset |
| `data/raw/` | NASA GISTEMP temperature anomaly files |
| `images/` | Final decision tree and partition comparison chart |

## Course work vs. portfolio additions

- **Original course work (January–February 2025):** data preparation, the processed dataset, both models and the partition comparison in SAS Enterprise Miner, the charts, and the report.
- **Added for this portfolio (December 2026):** this README (including the tree-leaf table, read from the SAS output), `data/README.md` with sources and the Helene/Milton note, a PDF copy of the report with instructor and login details removed, a cropped tree screenshot, `.gitignore` and `LICENSE`. The analysis and results are unchanged.

## Author

Whitney Elliott
