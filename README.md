# Healthcare Access in Kenya 🇰🇪

## Project Overview

Healthcare is an essential service, but the availability of healthcare facilities may differ considerably across geographical regions.

This project investigates the distribution of operational healthcare facilities across Kenya's 47 counties. It examines facility availability relative to population, facility ownership, facility types and geographical differences.

The project uses Python for data cleaning, statistical analysis and visualization.

## Problem Statement

Unequal distribution of healthcare facilities may create disparities in the availability of healthcare services across counties.

This project explores whether healthcare facilities are distributed in proportion to county population sizes and identifies counties with relatively low facility availability.

## Project Objectives

- Examine the distribution of operational healthcare facilities across the 47 counties.
- Identify counties with the highest and lowest facility counts.
- Calculate operational healthcare facilities per 100,000 people.
- Examine healthcare facility ownership and types.
- Investigate the relationship between population and facility availability.
- Identify geographical disparities and propose evidence-based recommendations.

## Tools and Technologies

- Python 3.15.3
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- GeoPandas
- VS Code

## Datasets

The project uses three main data sources:

1. **County Population Data:** Kenya's 2019 Population and Housing Census.
2. **Healthcare Facilities Data:** Registered healthcare facilities in Kenya, including ownership, facility type, county and operational status.
3. **County Boundary Data:** GeoJSON geographical boundaries for Kenya's 47 counties.

The original datasets are stored in the `data/` directory.

**Healthcare Facilities Dataset**
- **Dataset:** Health Facilities in Kenya
- **Publisher:** Code for Africa
- **Platform:** openAFRICA
- **Original source:** Kenya eHealth Facility Registry
- **Created:** 21 October 2015
- **Platform last updated:** 30 November 2023
- **License:** Creative Commons Attribution
- **Download format used:** Excel (.xls)

Source: https://open.africa/en/dataset/health-facilities-in-kenya

*Note: The platform's last-updated date does not establish the exact reference date of the downloaded spreadsheet. The analysis therefore treats the facility data's precise reference date as unconfirmed.*

## Methodology

The analysis followed these stages:

1. Data loading and inspection.
2. Data cleaning and standardization.
3. Selection of operational healthcare facilities.
4. County-level facility aggregation.
5. Integration of facility counts with population data.
6. Calculation of facilities per 100,000 people.
7. Exploratory data analysis.
8. Statistical analysis and correlation.
9. Geographical visualization.
10. Interpretation of findings and recommendations.

### Key Indicator

Healthcare facility availability was calculated using:

**Facilities per 100,000 people = (Operational facilities / Total county population) × 100,000**

## Key Findings

- A total of **9,551 operational healthcare facilities** were identified.
- Nairobi recorded the highest number of operational facilities, with **917**.
- Lamu recorded the lowest number, with **44**.
- Nyeri recorded the highest facility availability rate at **55.59 per 100,000 people**.
- Mandera recorded the lowest rate at **8.76 per 100,000 people**.
- The Ministry of Health accounted for **43.33%** of operational facilities.
- Dispensaries accounted for **43.55%**, while medical clinics accounted for **32.83%**.
- County population and operational facility counts had a strong positive correlation of **0.88**.
- The average availability rate among the 10 highest-ranking counties was **2.53 times** that of the 10 lowest-ranking counties.

## Visualizations

The project includes:

1. Operational healthcare facilities by county.
2. Facilities per 100,000 people by county.
3. Healthcare facility ownership distribution.
4. Healthcare facility types.
5. Facility types across the top 10 counties.
6. County population versus operational facilities.
7. Population and facility correlation heatmap.
8. Geographical map of healthcare facility availability across Kenya.

All visualizations are available in the `visualizations/` directory.

## Recommendations

- Prioritize further investigation and healthcare planning in counties with low facility availability rates.
- Review the geographical distribution of facilities within counties.
- Strengthen public healthcare infrastructure.
- Incorporate population growth into healthcare infrastructure planning.
- Investigate staffing, equipment, capacity and service quality.
- Improve the regular collection and updating of healthcare data.

## Limitations

- Population data comes from the 2019 Kenya Population and Housing Census and may not reflect current population figures.
- The healthcare facility dataset and population dataset may represent different reference periods.
- Facility counts do not measure staffing, capacity or quality of services.
- The analysis does not measure travel distance or actual access to healthcare.
- County-level statistics may hide inequalities within individual counties.

Therefore, facilities per 100,000 people should be interpreted as an indicator of facility availability, not a direct measurement of healthcare access.

## Project Structure

```text
Kenya_Healthcare_Hackathon/
│
├── data/
│   ├── county_population.xlsx
│   ├── health_facilities.xls
│   ├── kenya_counties.geojson
│   └── processed/
│       ├── cleaned_county_population.csv
│       ├── county_healthcare_analysis.csv
│       ├── healthcare_facility_type_summary.csv
│       ├── healthcare_ownership_summary.csv
│       └── operational_healthcare_facilities.csv
│
├── notebooks/
│   └── 01_healthcare_data_exploration.ipynb
│
├── visualizations/
│   ├── facilities_by_county.png
│   ├── facilities_per_100000.png
│   ├── facility_types_top_counties.png
│   ├── healthcare_facility_types.png
│   ├── healthcare_ownership.png
│   ├── kenya_healthcare_availability_map.png
│   ├── population_facility_correlation.png
│   └── population_vs_facilities.png
│
└── README.md
```

## Conclusion

The analysis highlights differences in healthcare facility availability across Kenya's counties.

Although counties with larger populations generally have more operational healthcare facilities, population-adjusted availability varies considerably.

These findings demonstrate the importance of considering population size and geographical distribution when planning healthcare infrastructure.

Further research incorporating facility capacity, staffing, service quality and geographical accessibility would provide a more complete understanding of healthcare access in Kenya.

---

**Project:** Healthcare Access in Kenya  
**Focus:** Data Analysis and Visualization  
**Language:** Python