# Does Higher GDP per Capita Correlate with Higher Obesity Prevalence?

<p align="center">
  <strong>A cross-sectional data science analysis of economic development and adult obesity prevalence across 186 countries in 2024</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter Notebook">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/Plotly-Interactive%20Maps-3F4F75?logo=plotly&logoColor=white" alt="Plotly">
  <img src="https://img.shields.io/badge/Status-Completed-2EA44F" alt="Completed">
</p>

<p align="center">
  <strong>
    <a href="./Obesity-vs-GDP%20per%20capita.ipynb">View Analysis Notebook</a>
    ·
    <a href="./filter_2024_clean.ipynb">View Cleaning Notebook</a>
    ·
    <a href="./CISC7204-Assgn02-Pair06-RevisedProjectProposal.pdf">Read Project Proposal</a>
  </strong>
</p>

---

## Project Overview

This project investigates whether countries with higher GDP per capita also tend to have higher adult obesity prevalence. Public country-level data were cleaned and analyzed for 2024, with a focus on the overall relationship, regional variation, geographic patterns, and notable country-level exceptions.

The project demonstrates a complete data science workflow, including raw-data inspection, preprocessing, missing-value handling, country-level validation, exploratory data analysis, statistical interpretation, and visual storytelling with static and interactive visualizations.

> **Project type:** Two-person group assignment for CISC7204 Data Science and Data Visualization

### Research Question

> **Does higher GDP per capita correlate with higher obesity prevalence?**

### Key Findings

- GDP per capita and adult obesity prevalence show a **weak positive association** across 186 countries in 2024.
- The scatter plot reports **Pearson r = 0.381 (p < 0.001)**, indicating a statistically significant but limited relationship.
- Regional patterns differ substantially, so the global trend does not apply equally to every part of the world.
- Oceania records the highest regional mean obesity prevalence, while Europe records the highest regional mean GDP per capita.
- Nauru and Tonga have especially high obesity prevalence despite moderate income levels, while Japan and Singapore have relatively low obesity prevalence despite high GDP per capita.
- National wealth is therefore only one factor associated with obesity prevalence and should not be interpreted as a complete or causal explanation.

---

## Analysis Workflow

```text
Raw dataset
obese vs GDP per capita.csv
            │
            ▼
Filter records to 2024
Remove missing values
Retain valid country-level observations
Validate country codes and regional labels
            │
            ▼
Cleaned dataset
2024_cleaned.csv
186 countries
            │
            ▼
Exploratory and statistical analysis
            │
            ▼
Scatter plot · Regional comparison · Choropleth maps
            │
            ▼
Interpretation of global trends and regional exceptions
```

---

## Visualizations

### Figure 1. GDP per Capita vs. Obesity Prevalence Across 186 Countries

![Scatter plot of GDP per capita and adult obesity prevalence across 186 countries in 2024](./Fig1_scatter.png)

The scatter plot compares GDP per capita with adult obesity prevalence. Countries are color-coded by world region, and GDP per capita is shown on a logarithmic scale to improve readability across a highly skewed income distribution.

**Main insight:** The fitted trend indicates a weak positive relationship, but the wide dispersion and notable outliers show that countries with similar income levels can have very different obesity outcomes.

### Figure 2a. Global Distribution of Adult Obesity Prevalence

![World choropleth map of adult obesity prevalence in 2024](./Fig2a_map_obesity.png)

The choropleth map displays adult obesity prevalence across countries. Higher values appear in several Pacific Island nations, North America, parts of the Middle East, and selected countries in South America, while lower values are more common in parts of Asia and Africa.

**Main insight:** Obesity prevalence has a strong geographic pattern that cannot be explained by GDP per capita alone.

> An interactive Plotly version is included in (https://wongmeikeimiki.github.io/CISC7204-Assignment2-global-obesity-GDP-analysis/Fig2a_map_obesity.html). 

### Figure 2b. Global Distribution of GDP per Capita

![World choropleth map of GDP per capita in 2024](./Fig2b_map_gdp.png)

The choropleth map shows the global distribution of GDP per capita. Higher values are concentrated in North America, Western Europe, Oceania, and selected economies in Asia and the Middle East. Many countries in Africa and South Asia have substantially lower values.

**Main insight:** The geographic distribution of GDP only partially overlaps with the distribution of obesity prevalence, reinforcing the importance of regional and country-specific factors.

> An interactive Plotly version is included in (https://wongmeikeimiki.github.io/CISC7204-Assignment2-global-obesity-GDP-analysis/Fig2b_map_gdp.html). 

### Figure 3. Regional Averages of Obesity Prevalence and GDP per Capita

![Regional averages of obesity prevalence and GDP per capita in 2024](./Fig3_region_summary.png)

This combined bar-and-line chart compares mean obesity prevalence and mean GDP per capita across six world regions.

**Main insight:** Oceania has the highest mean obesity prevalence at **44.5%**, although Europe has the highest mean GDP per capita. Africa has the lowest mean obesity prevalence at **14.8%** and the lowest regional mean GDP per capita. The regional comparison shows that higher income does not consistently correspond to higher obesity prevalence.

---

## Data Preparation and Methodology

The cleaning workflow is documented in [`filter_2024_clean.ipynb`](./filter_2024_clean.ipynb). The analytical and visualization workflow is documented in [`Obesity-vs-GDP per capita.ipynb`](./Obesity-vs-GDP%20per%20capita.ipynb).

The main steps were:

1. Loaded the raw CSV dataset with Pandas.
2. Filtered the dataset to retain records from 2024.
3. Removed observations with missing values in the selected variables.
4. Excluded aggregate or invalid records and retained valid country-level observations.
5. Preserved country names, ISO codes, obesity prevalence, GDP per capita, and world-region classifications.
6. Used a logarithmic GDP axis for the country-level scatter plot.
7. Calculated and interpreted the Pearson correlation.
8. Compared regional mean values.
9. Created static charts with Matplotlib and Seaborn and interactive choropleth maps with Plotly.

### Data Processing Summary

```text
2024 records before missing-value removal: 227
Final analysis-ready observations:          186 countries
```

| File | Role in the workflow |
|---|---|
| `obese vs GDP per capita.csv` | Original combined dataset |
| `filter_2024_clean.ipynb` | Data filtering and cleaning workflow |
| `2024_cleaned.csv` | Analysis-ready country-level dataset for 2024 |
| `Obesity-vs-GDP per capita.ipynb` | EDA, statistical analysis, and visualization workflow |

---

## Conclusion

The analysis suggests that higher GDP per capita is associated with higher adult obesity prevalence at the global level, but the relationship is weak and geographically inconsistent. Regional differences and country-level exceptions show that economic prosperity alone cannot explain national obesity outcomes. Diet, lifestyle, healthcare access, urbanization, culture, and other social determinants may also contribute, but these factors are outside the scope of the present dataset.

Because this is a cross-sectional analysis using country-level averages for one year, the findings describe association rather than causation and do not capture changes over time or differences within countries.

---

## Project Team

This project was completed as a two-person group assignment by:

- Zhu Kerui
- Wong Mei Kei

For the original project plan and collaboration details, refer to the [Revised Project Proposal](./CISC7204-Assgn02-Pair06-RevisedProjectProposal.pdf).

---

## Repository Structure

```text
global-obesity-gdp-analysis/
├── 2024_cleaned.csv
├── obese vs GDP per capita.csv
├── filter_2024_clean.ipynb
├── Obesity-vs-GDP per capita.ipynb
├── Fig1_scatter.png
├── Fig2a_map_obesity.png
├── Fig2a_map_obesity.html
├── Fig2b_map_gdp.png
├── Fig2b_map_gdp.html
├── Fig3_region_summary.png
├── CISC7204-Assgn02-Pair06-RevisedProjectProposal.pdf
├── README.md
└── requirements.txt
```

---

## Project Files

- [Analysis notebook](./Obesity-vs-GDP%20per%20capita.ipynb)
- [Data-cleaning notebook](./filter_2024_clean.ipynb)
- [Cleaned 2024 dataset](./2024_cleaned.csv)
- [Raw dataset](./obese%20vs%20GDP%20per%20capita.csv)
- [Revised project proposal](./CISC7204-Assgn02-Pair06-RevisedProjectProposal.pdf)

---

## Reproducing the Analysis

### Requirements

- Python 3.10 or later
- Jupyter Notebook

Install the required packages:

```bash
pip install -r requirements.txt
```

### Included Data

The raw dataset used in this project is included as:

`obese vs GDP per capita.csv`

The cleaned dataset is included as:

`2024_cleaned.csv`

### Running the Data-Cleaning Workflow

1. Download or clone this repository.
2. Keep the CSV files and notebooks in the repository root directory.
3. Open `filter_2024_clean.ipynb`.
4. Run all cells from top to bottom.
5. Confirm that `2024_cleaned.csv` is generated successfully.

### Running the Analysis

1. Open `Obesity-vs-GDP per capita.ipynb`.
2. Run all cells from top to bottom.
3. Confirm that the scatter plot, regional summary, static maps, and interactive HTML maps are generated.

Expected outputs include:

- `Fig1_scatter.png`
- `Fig2a_map_obesity.png`
- `Fig2a_map_obesity.html`
- `Fig2b_map_gdp.png`
- `Fig2b_map_gdp.html`
- `Fig3_region_summary.png`

The interactive HTML maps can be opened locally in a web browser or through the GitHub Pages links provided in this README.

---


## Data Sources

The project uses public data from Our World in Data:

1. [Share of adults who are obese vs. GDP per capita](https://ourworldindata.org/grapher/obesity-vs-gdp?time=2016..latest)
2. [GDP per capita, World Bank](https://ourworldindata.org/grapher/gdp-per-capita-worldbank)

---

### Data Usage and Permissions

This project uses publicly accessible data published through Our World in Data for educational analysis and visualization.

The original data providers retain ownership of their source data. Users who reuse or redistribute the data should review the attribution, licensing, and reuse conditions stated on the original Our World in Data dataset pages.

This repository includes a processed copy of the data used to reproduce the submitted course analysis. The data are not presented as original work by the project authors.

---

<p align="center">
  CISC7204 Data Science and Data Visualization
</p>
