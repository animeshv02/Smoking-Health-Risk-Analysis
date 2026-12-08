# Smoking Health Risk Analysis | Power BI

## Project Overview

An interactive Power BI dashboard built on 2,500 healthcare records to explore smoking patterns, patient demographics and selected health indicators. Users can compare results by organ and condition; the report is intended for descriptive analysis, not clinical diagnosis or prediction.

![Smoking Health Risk Analysis dashboard preview — Healthy condition, Heart selected](screenshots/healthy-heart-view.png)

## Project Objectives

- Examine the distribution of smoking status across patients.
- Compare smoking patterns across age groups and genders.
- Explore cholesterol and blood pressure risk across age groups.
- Enable interactive analysis by selected organ and condition.

## Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Microsoft Power BI Desktop | Data modelling, report development and interactive visualisation |
| CSV files | Patient data and supporting lookup tables |
| Image URLs | Organ icons and condition-specific illustrations |

## Dataset Description

The project uses four CSV files. The main dataset contains 2,500 patient records and 13 columns, with a unique patient ID for each record. The supplied file has no missing values or exact duplicate rows.

| File | Rows | Columns | Purpose |
| --- | ---: | ---: | --- |
| [health_dataset.csv](health_dataset.csv) | 2,500 | 13 | Patient demographics, smoking behaviour and health indicators |
| [Organs.csv](Organs.csv) | 5 | 2 | Organ categories and icon URLs |
| [condition.csv](condition.csv) | 2 | 1 | Healthy and Damaged categories |
| [Image Dataset.csv](Image%20Dataset.csv) | 10 | 3 | Image URLs mapped to organ and condition combinations |

The dataset source, collection methodology and clinical definitions were not provided. Results are therefore treated as descriptive findings from the supplied project data, not as estimates for a validated clinical population.

## Data Preparation and Modelling

The main patient table is supported by lookup tables for organ selection, condition selection and image mapping. These supporting tables drive the report's organ and condition filters and display the corresponding illustration. Patient ages are grouped into six bands for demographic comparisons. The source data was checked for missing values, duplicate rows and patient ID uniqueness.

## Dashboard Features

The report contains one interactive page. Selecting an organ (Human Body, Heart, Lungs, Liver or Kidney) and a condition (Healthy or Damaged) updates the patient summary, charts and central illustration.

| Visual | What it shows |
| --- | --- |
| Patient summary | Patient count, average age and average BMI comparisons |
| Smoking status | Distribution of Never, Current and Former smokers |
| Smoking duration and daily intake | Average years of smoking and cigarettes per day by age group |
| Smoking status by gender | Smoking-status distribution across genders |
| Cholesterol and hypertension risk | Average cholesterol by age group and recorded blood pressure risk category |
| Organ and condition selectors | Interactive filters with a matching organ illustration |

## Project Glimpse

The following views demonstrate how the dashboard changes with different selections.

### Damaged condition — Human Body selected

![Dashboard showing the Damaged condition with Human Body selected](screenshots/damaged-human-body-view.png)

### Healthy condition — Kidney selected

![Dashboard showing the Healthy condition with Kidney selected](screenshots/healthy-kidney-view.png)

## Key Findings

**Dataset snapshot**

| Indicator | Full dataset value |
| --- | ---: |
| Patients | 2,500 |
| Average age | 54.03 years |
| Average BMI | 29.62 |
| Average cholesterol | 207.79 |
| Healthy / Damaged condition | 64.12% / 35.88% |

**What the data shows**

- Never smokers form the largest single group (45.44%); current and former smokers together account for 54.56% of records.
- Current smokers have the highest recorded averages for smoking duration (22.24 years) and daily cigarette intake (16.79). The corresponding averages for former smokers are 9.73 years and 7.57 cigarettes per day.
- The recorded damaged-condition share is 34.92% for current smokers, 34.87% for former smokers and 37.06% for never smokers. These descriptive figures do not demonstrate a causal relationship between smoking and organ condition.
- Normal blood pressure risk is the largest recorded category (55.84%), followed by High (25.16%) and Low (19.00%).

## Potential Applications

The dashboard can be used for exploratory comparison of smoking patterns and selected health indicators across patient groups. Findings should be validated before informing clinical or operational decisions.

## Repository Structure

```text
.
├── Healthcare-powerbi.pbix
├── health_dataset.csv
├── Organs.csv
├── condition.csv
├── Image Dataset.csv
├── screenshots/
│   ├── healthy-heart-view.png
│   ├── damaged-human-body-view.png
│   └── healthy-kidney-view.png
└── README.md
```

## Limitations

- The analysis is descriptive; it does not establish causation, predict individual disease risk or provide clinical recommendations.
- Dataset provenance, cholesterol measurement units, and the definitions of organ condition and blood pressure risk are not documented.
- The age-group chart compares groups, not changes over time.
- Dashboard illustrations depend on externally hosted image URLs.

## Conclusion

This project demonstrates how Power BI can be used to explore smoking patterns and selected health indicators through interactive filters and visual comparisons. The findings are descriptive and should not be treated as clinical conclusions.

## Links

- [LinkedIn Project Post](https://www.linkedin.com/feed/update/urn:li:activity:7536053811224870913/)
