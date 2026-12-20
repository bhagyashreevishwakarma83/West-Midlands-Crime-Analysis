# West Midlands Crime Analysis – September 2026

## Project Overview

This project looks at police-recorded crime and anti-social behaviour across the West Midlands using the September 2026 street-level crime dataset.

The aim is to explore crime patterns across different boroughs, understand how incidents are distributed across neighbourhoods, and examine how recorded case outcomes vary by crime type.

Python was used throughout the project for data cleaning, exploratory data analysis, statistical analysis and visualisation.

## Research Questions

- Which crime types are recorded most frequently across the West Midlands?
- How does the number of recorded crimes differ across the seven boroughs?
- Are recorded crimes concentrated in particular neighbourhoods?
- How do case outcomes differ across crime types and locations?
- What are the limitations of using data from a single month?

## Dataset

- **Source:** [Police.uk – Street-level crime data](https://data.police.uk/data/)
- **Region:** West Midlands, UK
- **Period:** September 2026
- **Original records:** 27,986
- **Records after cleaning:** 27,825
- **Neighbourhoods analysed:** 1,708
- **Boroughs covered:** Birmingham, Coventry, Dudley, Sandwell, Solihull, Walsall and Wolverhampton.

The dataset is published under the Open Government Licence v3.0.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

## Methodology

The analysis was carried out in the following stages:

1. **Data inspection:** Explored the dataset, checked its structure, and identified missing values and duplicate records.
2. **Data cleaning:** Removed duplicate records, unnecessary columns and records outside the selected boroughs.
3. **Exploratory Data Analysis:** Examined crime types, borough-level patterns and location categories.
4. **Crime concentration analysis:** Applied Lorenz curves, Gini coefficients and Pareto analysis to understand how crime is distributed across neighbourhoods.
5. **Spatial visualisation:** Created hexbin maps to explore the geographical distribution of recorded incidents, taking anonymised coordinates into account.
6. **Outcome analysis:** Compared recorded case outcomes across different crime types and locations.


## Project Visualisations

### 1. Crime Distribution by Offence Type
![Crime Distribution](crime_distribution.png)

### 2. Crime Composition Across Boroughs
![Crime by Borough](crime_by_borough.png)

### 3. Crime Concentration Across Neighbourhoods
![Lorenz Curve](lorenz_curve.png)

### 4. Geographical Distribution of Recorded Incidents
![Hexbin Map](crime_hexbin_map.png)


## Key Findings

- Violence and sexual offences made up approximately 40.9% of the recorded incidents.
- Birmingham represented 44.8% of the records in the cleaned dataset.
- The overall Gini coefficient across neighbourhoods was 0.46.
- The top 10% of neighbourhoods accounted for 35.4% of recorded incidents.
- Shoplifting showed a higher geographical concentration than violence.
- Approximately 46.2% of records were still marked as under investigation.

These results are based on recorded incident counts and should not be interpreted as population-adjusted crime rates.

## Limitations

- The analysis uses data from only one month.
- Crime counts are not adjusted for differences in population between boroughs.
- Police location coordinates are anonymised and do not represent exact incident addresses.
- Case outcomes may change as investigations progress.
- The patterns identified in the analysis do not necessarily explain the causes of crime.

## Repository Structure

```text
West-Midlands-Crime-Analysis/
│
├── West_Midlands_Crime_Analysis.ipynb
├── midland.csv
└── README.md
```

## How to Run the Project

1. Download or clone this repository.
2. Make sure Python and Jupyter Notebook are installed.
3. Install the required Python libraries.
4. Open `West_Midlands_Crime_Analysis.ipynb`.
5. Keep `midland.csv` in the same folder as the notebook.
6. Run the notebook cells in order.

## Data Attribution

The crime dataset was obtained from [Police.uk](https://data.police.uk/data/) and is published under the Open Government Licence v3.0.

This project was completed as part of my Data Science studies. It gave me practical experience in working with real-world data, cleaning datasets, exploring patterns and presenting findings through statistical and geographical visualisations.
