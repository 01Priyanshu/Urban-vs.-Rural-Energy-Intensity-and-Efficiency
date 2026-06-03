Urban vs. Rural Energy Intensity and Efficiency in Arizona
DSE 501: Statistics for Data Analysts — Group 19 Course Project
Arizona State University
NameASU IDEmailPriyanshu Patra1235521237ppatra1@asu.edu

Overview
This project investigates differences in per-capita energy consumption between urban and rural counties in Arizona using 2016 county-level data. Rural counties are found to exhibit nearly twice the energy intensity of urban counties, driven primarily by transportation fuel use and vehicle miles traveled (VMT).

Repository Structure
├── Urban_vs_Rural_Energy_Intensity_and_Efficiency.ipynb   # Main analysis notebook
├── README.md                                               # This file

Data files required (not included in repo due to size):

2016cityandcountyenergyprofiles.xlsb — NREL City and County Energy Profiles
ruralurbancodes2013.xls — USDA Rural–Urban Continuum Codes 2013



Data Sources
DatasetSourceDescription2016 City and County Energy ProfilesNREL / U.S. DOECounty-level electricity, natural gas, fuel, VMT, GHG, populationRural–Urban Continuum Codes (RUCC) 2013USDA ERSFederal metro/non-metro county classification (codes 1–9)

Methodology
1. Data Cleaning & Feature Engineering

Filtered to Arizona's 15 counties
Converted aggregate consumption variables to per-capita metrics
Constructed a composite Energy Intensity Index:

Energy Intensity = elec_pc + ng_pc + fuel_pc
2. Urban–Rural Classification (RUCC)
Counties were classified using USDA RUCC codes merged via FIPS codes:
CountyRUCCClassificationMaricopa1UrbanPima2UrbanPinal1UrbanRemaining 12 counties≥4Rural
3. Exploratory Data Analysis

Boxplots for electricity, fuel, VMT, GHG, and energy intensity
Choropleth maps of all key variables across Arizona counties

4. Inferential Statistics — Two-Sample t-Tests
Variablep-valueResultElectricity per capita0.439Not significantFuel per capita0.103MarginalVMT per capita0.112MarginalGHG per capita0.067Marginally significant (10%)Energy intensity0.096Marginally significant (10%)
5. Regression Modeling
Model 1 — Energy Intensity ~ Urban Dummy

R² = 0.052 | Urban alone is not a significant predictor

Model 2 — Energy Intensity ~ Urban + VMT + Fuel

R² = 1.000 | Fuel per capita is the dominant driver (p < 0.001)


Key Findings

Rural counties average ~2× the energy intensity of urban counties (1026 vs 524 units per capita)
Rural VMT per capita (~16,800) is nearly double urban VMT (~8,800)
Rural fuel consumption per capita (~979) is nearly double urban (~486)
Transportation behavior, not urban/rural classification alone, explains energy intensity
Electricity consumption differences between urban and rural are not statistically significant


Policy Recommendations

Expand rural EV charging infrastructure to accelerate fuel-efficient vehicle adoption
Invest in rural public transit and ride-sharing to reduce VMT
Promote telecommuting policies to limit long-distance travel in remote counties
Focus emissions reduction programs on rural areas given their outsized per-capita footprint


Requirements
bashpip install pandas numpy matplotlib geopandas statsmodels pyxlsb scipy
The notebook was developed and tested in Google Colab.
🔗 Open in Google Colab

Limitations

Data is from 2016 only — no longitudinal trends
Small sample size (n = 15 counties) limits statistical power
County-level aggregation masks intra-county variation


References

NREL. (2016). City and County Energy Profiles Dataset.
Brown & Logan. (2008). Rural energy use and transportation emissions. Energy Policy.
Ewing & Cervero. (2010). Travel and the built environment. Journal of the American Planning Association.
U.S. EIA. (2020). Residential Energy Consumption Survey (RECS).
U.S. EPA. (2019). Inventory of U.S. Greenhouse Gas Emissions and Sinks.
FHWA. (2018). Highway Statistics Series.
USDA ERS. (2013). Rural–Urban Continuum Codes.
Wooldridge, J.M. (2020). Introductory Econometrics (7th ed.). Cengage.
