# Urban vs. Rural Energy Intensity and Efficiency in Arizona

**DSE 501: Statistics for Data Analysts — Group 19 Course Project**  
Arizona State University

| Name | ASU ID | Email |
|------|--------|-------|
| Priyanshu Patra | 1235521237 | ppatra1@asu.edu |

---

## Overview

This project investigates differences in per-capita energy consumption between urban and rural counties in Arizona using 2016 county-level data. Rural counties are found to exhibit nearly **twice** the energy intensity of urban counties, driven primarily by transportation fuel use and vehicle miles traveled (VMT).

---

## Repository Structure

```
├── Urban_vs_Rural_Energy_Intensity_and_Efficiency.ipynb   # Main analysis notebook
├── README.md                                               # This file
```

> **Data files required** (not included in repo due to size):
> - `2016cityandcountyenergyprofiles.xlsb` — [NREL City and County Energy Profiles](https://www.nrel.gov/buildings/city-county-profiles.html)
> - `ruralurbancodes2013.xls` — [USDA Rural–Urban Continuum Codes 2013](https://www.ers.usda.gov/data-products/rural-urban-continuum-codes/)

---

## Data Sources

| Dataset | Source | Description |
|---------|--------|-------------|
| 2016 City and County Energy Profiles | NREL / U.S. DOE | County-level electricity, natural gas, fuel, VMT, GHG, population |
| Rural–Urban Continuum Codes (RUCC) 2013 | USDA ERS | Federal metro/non-metro county classification (codes 1–9) |

---

## Methodology

### 1. Data Cleaning & Feature Engineering
- Filtered to Arizona's 15 counties
- Converted aggregate consumption variables to **per-capita** metrics
- Constructed a composite **Energy Intensity Index**:

```
Energy Intensity = elec_pc + ng_pc + fuel_pc
```

### 2. Urban–Rural Classification (RUCC)
Counties were classified using USDA RUCC codes merged via FIPS codes:

| County | RUCC | Classification |
|--------|------|----------------|
| Maricopa | 1 | Urban |
| Pima | 2 | Urban |
| Pinal | 1 | Urban |
| Remaining 12 counties | ≥4 | Rural |

### 3. Exploratory Data Analysis
- Boxplots for electricity, fuel, VMT, GHG, and energy intensity
- Choropleth maps of all key variables across Arizona counties

### 4. Inferential Statistics — Two-Sample t-Tests

| Variable | p-value | Result |
|----------|---------|--------|
| Electricity per capita | 0.439 | Not significant |
| Fuel per capita | 0.103 | Marginal |
| VMT per capita | 0.112 | Marginal |
| GHG per capita | 0.067 | Marginally significant (10%) |
| Energy intensity | 0.096 | Marginally significant (10%) |

### 5. Regression Modeling

**Model 1** — Energy Intensity ~ Urban Dummy  
- R² = 0.052 | Urban alone is not a significant predictor

**Model 2** — Energy Intensity ~ Urban + VMT + Fuel  
- R² = 1.000 | Fuel per capita is the dominant driver (p < 0.001)

---

## Key Findings

- Rural counties average **~2× the energy intensity** of urban counties (1026 vs 524 units per capita)
- Rural VMT per capita (~16,800) is nearly double urban VMT (~8,800)
- Rural fuel consumption per capita (~979) is nearly double urban (~486)
- **Transportation behavior**, not urban/rural classification alone, explains energy intensity
- Electricity consumption differences between urban and rural are **not statistically significant**

---

## Policy Recommendations

- Expand **rural EV charging infrastructure** to accelerate fuel-efficient vehicle adoption
- Invest in **rural public transit and ride-sharing** to reduce VMT
- Promote **telecommuting** policies to limit long-distance travel in remote counties
- Focus **emissions reduction programs** on rural areas given their outsized per-capita footprint

---

## Requirements

```bash
pip install pandas numpy matplotlib geopandas statsmodels pyxlsb scipy
```

The notebook was developed and tested in **Google Colab**.

🔗 [Open in Google Colab](https://colab.research.google.com/drive/1TmBxNbwtYn8BBB0CGc_fwYx-E64ULyeK?usp=sharing)

---

## Limitations

- Data is from **2016 only** — no longitudinal trends
- Small sample size (n = 15 counties) limits statistical power
- County-level aggregation masks intra-county variation

---

## References

1. NREL. (2016). City and County Energy Profiles Dataset.
2. Brown & Logan. (2008). Rural energy use and transportation emissions. *Energy Policy.*
3. Ewing & Cervero. (2010). Travel and the built environment. *Journal of the American Planning Association.*
4. U.S. EIA. (2020). Residential Energy Consumption Survey (RECS).
5. U.S. EPA. (2019). Inventory of U.S. Greenhouse Gas Emissions and Sinks.
6. FHWA. (2018). Highway Statistics Series.
7. USDA ERS. (2013). Rural–Urban Continuum Codes.
8. Wooldridge, J.M. (2020). *Introductory Econometrics* (7th ed.). Cengage.
