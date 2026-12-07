# Seasonal Rainfall Pattern Analysis for 2010: A Data-Driven Approach

An analytics and visualization project that studies **temporal, spatial and seasonal rainfall variation across Telangana in 2010**, using district- and mandal-level data. The analysis combines interactive **Power BI** dashboards with **Python** (pandas, Matplotlib, Seaborn) to turn raw rainfall records into insights for agriculture and water-resource planning.

**Course:** Data Analytics and Visualization (Semester V, B.Tech) · **Instructor:** Dr. Amit Swamy · School of Technology

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboards-F2C811) ![Python](https://img.shields.io/badge/Python-pandas%20%7C%20Matplotlib%20%7C%20Seaborn-blue) ![Excel](https://img.shields.io/badge/Excel-Data%20Cleaning-217346)

---

## Problem

Rainfall drives crop choice, irrigation and reservoir management, but raw daily records are hard to interpret. This project aims to visualize rainfall at multiple levels (district, mandal, month, season) to understand where and when rain falls, and which regions face flood or drought risk.

## Data

2010 rainfall records for Telangana, in two granularities:

| Dataset | Contents | Used for |
|---|---|---|
| Day-wise rainfall | Rainfall (mm) per mandal per day | Granular trends, rolling averages, anomaly detection, classification |
| Month-wise rainfall | Monthly totals and averages per district/mandal | Seasonal comparison and utility analysis |
| Column descriptions | Data dictionary for the fields above | Documentation |

Key fields: district name, mandal name, day/month, rainfall (mm).

> The raw rainfall CSV files are not included in this repository. The processed data is embedded in the Power BI files.

## Approach

The analysis is organised into six topics:

1. **Overview**: state-level rainfall distribution and summary charts.
2. **Granular data**: mandal-level comparison and drill-down.
3. **Temporal precision**: daily and monthly trends with a 7-day moving average and highlighted heavy-rain days.
4. **Seasonal analysis**: monsoon vs non-monsoon rainfall and each monsoon month's contribution.
5. **Rainfall classification**: Low / Medium / High rainfall zones based on total monsoon rainfall.
6. **Utility**: linking rainfall categories to actionable decisions such as crop choice and irrigation priority.

**Tools:** Power BI (dashboards, maps, seasonal analysis), Python with pandas and Matplotlib/Seaborn (rolling averages, anomaly detection, box/violin plots), Excel (cleaning and formatting).

## Key findings

- **Wettest districts:** Jayashankar Bhupalpally and Kumaram Bheem Asifabad recorded the highest average monsoon rainfall, above 1,000 mm. Peddapalle, Bhadradri Kothagudem and Warangal Rural were also consistently high.
- **Peak month:** July contributed the largest share of monsoon rainfall, followed by August and September. June was the lowest of the four monsoon months.
- **Extremes and spread:** Most areas received about 150–300 mm over the monsoon, but several districts saw extreme events above 600 mm, so flood and drought risk can coexist within the same season.
- **Within-district variation:** In Adilabad district, mandals such as Jainad and Utnoor recorded the highest rainfall and Namoor the lowest.
- **Classification:** About **54% of mandals** fell in the low-rainfall category and only about **22%** in the high-rainfall category.

## Recommendations

- Prioritise water-resource planning in districts and mandals with consistently high rainfall to prevent flooding and optimise reservoir levels.
- Apply targeted drought mitigation (rainwater harvesting, micro-irrigation) in low-rainfall mandals.
- Schedule agricultural activities around July and August, the months that contribute most rainfall.

## Repository contents

```
.
├── DAV_CASE_STUDY.pbix          # Main Power BI report
├── DAV_final_project[1].pbix    # Final project Power BI report
├── finalposter[1].pdf           # Project poster (abstract, methodology, results, conclusion)
├── Project_outputs/             # Exported charts: district/mandal comparisons, daily trend,
│                                #   monthly intensity, box & violin plots, rainfall categories
│
├── DAV_Datasets.docx            # Notes explaining the datasets used
├── Syllabus format - DAV.pdf    # Course syllabus
├── DAV Part 1.pdf               # Course lecture slides (data warehousing & mining)
├── DAV_Audio.pdf                # Data warehousing Q&A study notes
├── smoking.csv                  # Separate course exercise: country-level smoking dataset
└── untitled.ows                 # Orange Data Mining workflow for the smoking exercise
```

The last five files are **course material and a separate Orange exercise**; they are not part of the rainfall analysis.

## How to view

- **Dashboards:** open either `.pbix` file in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
- **Poster:** open `finalposter[1].pdf`.
- **Charts:** browse `Project_outputs/` for the exported figures.

## Team

P.N.V.S.S. Sai Aditya · Pothuri Indraneel · Hyndhava Mahesh · Hema · Hashmath Ali

## Acknowledgements

Thanks to Dr. Amit Swamy for guidance and feedback throughout the project, and to the source of the Telangana rainfall data.
