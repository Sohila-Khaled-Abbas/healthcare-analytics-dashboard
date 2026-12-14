<div align="center">

# Healthcare Analytics Dashboard

**A Power BI analysis of inpatient and outpatient waiting-list activity, specialty mix, age profiles, and waiting-time bands across 2018–2021.**

![Power BI](https://img.shields.io/badge/Power%20BI-Report-F2C811?style=for-the-badge&logo=powerbi&logoColor=111111)
![Data](https://img.shields.io/badge/Data-CSV-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Years](https://img.shields.io/badge/Coverage-2018%E2%80%932021-5B6B8C?style=for-the-badge)
![License](https://img.shields.io/github/license/Sohila-Khaled-Abbas/healthcare-analytics-dashboard?style=for-the-badge)

[Open the Power BI file](pbix/Healthcare%20Analytics%20Project.pbix) · [Preview images](visualizations/) · [Repository](https://github.com/Sohila-Khaled-Abbas/healthcare-analytics-dashboard)

</div>

---

## Project overview

This project explores hospital waiting-list records for inpatient and outpatient services. The report brings together four annual data extracts (2018–2021) and a specialty mapping file to make waiting-list activity easier to compare across service types, specialties, age profiles, and waiting-time bands.

The repository contains the Power BI report, the source CSV extracts, and exported report screenshots. The analysis is descriptive: it summarizes the supplied records and does not establish causes of waiting-list changes or evaluate clinical outcomes.

## Analytical scope

| Area | What the data supports |
| --- | --- |
| Service type | Separate inpatient and outpatient views |
| Time coverage | Annual source extracts from 2018 through 2021 |
| Specialty | Specialty-level comparisons and specialty grouping |
| Age profile | Adult/child and age-band breakdowns |
| Waiting time | Distribution across the supplied waiting-time bands |
| Volume | Record totals using the source `Total` field |

## Data model and source files

The source files are organized by service type and year.

```text
healthcare-analytics-dashboard/
├── data/
│   ├── Inpatients/
│   │   ├── 2018.csv
│   │   ├── 2019.csv
│   │   ├── 2020.csv
│   │   └── 2021.csv
│   ├── Outpatients/
│   │   ├── 2018.csv
│   │   ├── 2019.csv
│   │   ├── 2020.csv
│   │   └── 2021.csv
│   └── Mapping_Specialty.csv
├── pbix/
│   └── Healthcare Analytics Project.pbix
├── visualizations/
│   ├── summary-dashboard.png
│   ├── detailed-view.png
│   └── drilldown-tab.png
├── LICENSE
└── README.md
```

### Source fields

The 2018 inpatient extract includes fields such as `Archive_Date`, `Specialty_HIPE`, `Specialty_Name`, `Case_Type`, `Adult_Child`, `Age_Profile`, `Time_Bands`, and `Total`.

The outpatient extract includes `Archive_Date`, `Specialty_HIPE`, `Speciality`, `Adult_Child`, `Age_Profile`, `Time_Bands`, and `Total`. The specialty mapping file maps specialty names to specialty groups.

Field names differ slightly between the inpatient and outpatient extracts (for example, `Specialty_Name` versus `Speciality`). Preserve and account for those differences when reproducing the data preparation.

## Report previews

### Summary dashboard

![Summary dashboard](visualizations/summary-dashboard.png)

### Detailed view

![Detailed view](visualizations/detailed-view.png)

### Drilldown view

![Drilldown view](visualizations/drilldown-tab.png)

## Open the report

1. Clone or download this repository.
2. Open `pbix/Healthcare Analytics Project.pbix` in Power BI Desktop.
3. If Power BI requests a source location, reconnect the data queries to the matching CSV files under `data/`.
4. Refresh the model and inspect the report pages, filters, and drilldown interactions.

## Tools

- **Power BI Desktop** — report authoring, modeling, and interactive visuals.
- **Power Query** — source ingestion and data preparation within the report.
- **DAX** — report calculations and measures.
- **CSV** — annual inpatient/outpatient extracts and specialty mapping.

## Interpretation and data-use notes

- The reporting period represented by the committed files is 2018–2021; this is a historical dataset, not a live hospital feed.
- `Total` is a source field. Interpret it according to the source data and the report's aggregation logic.
- Waiting-time bands describe the categories present in the source extract; they should not be interpreted as individual patient-level elapsed-time measurements.
- The repository does not claim that a real hospital achieved a particular improvement in waiting times, patient satisfaction, or service performance.
- Treat the report as an analytical and visualization case study, not as a clinical decision-support tool.

## License

See [LICENSE](LICENSE) for the terms that apply to this repository.
