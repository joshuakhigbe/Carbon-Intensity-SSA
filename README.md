# Machine Learning-Based Forecasting of Energy Carbon Intensity in Sub-Saharan Africa

> **The Role of Energy Composition in Decarbonization Trajectories**

---

## Overview

This repository contains the full data pipeline, exploratory analysis, machine learning models, and forecasting code for study examining the drivers of carbon intensity of energy across 46 Sub-Saharan African (SSA) nations from 2000 to 2023, with projections to 2035.

Carbon intensity of energy, measured in grams of CO₂ per kilowatt-hour (gCO₂/kWh) is a critical metric for evaluating clean energy transitions. Unlike total emissions studies, this work places **energy mix composition** at the center of the analysis, offering a mechanistically grounded framework for understanding and forecasting decarbonization trajectories in a region that remains underrepresented in the ML literature.

---

## Key Findings

- **XGBoost outperformed all models** with a test R² of 0.8946 and RMSE of 46.77 gCO₂/kWh
- **Linear Regression failed** (R² = -0.003), confirming that carbon intensity dynamics are non-linear and cannot be captured by linear models
- **Fossil fuel consumption volume, population size, and per capita energy use** are the dominant predictors of carbon intensity 
- **Most SSA countries are projected to see worsening or stagnant carbon intensity by 2035** under current trends, with Djibouti (731 gCO₂/kWh) and Eswatini (572 gCO₂/kWh) projected as the highest-intensity nations
- **Mozambique, Comoros, and DRC** are projected to have the lowest carbon intensity by 2035, driven by hydropower dominance

---

## Repository Structure

```
Carbon Intensity Project/
│
├── Data/
│   ├── co2-per-unit-energy.csv            # Target variable - Our World in Data
│   ├── elec-fossil-nuclear-renewables.csv # Electricity mix - Our World in Data
│   ├── gdp-per-capita-worldbank.csv       # GDP per capita - World Bank via OWID
│   ├── per-capita-energy-use.csv          # Energy consumption - Our World in Data
│   ├── population.csv                     # Population - Our World in Data
│   ├── share-electricity-renewables.csv   # Renewables share - Our World in Data
│   ├── ssa_clean.csv                      # Merged, cleaned SSA dataset
│   ├── ssa_forecast_2035.csv              # Full country-level forecasts 2024-2035
|   ├── ssa_summary_2035.csv               # Country rankings by 2035 predicted intensity
│   └── xgb_tuned_model.joblib             # saved best model 
│
├── 01_explore.ipynb                       # Data loading, cleaning, merging
├── 02_eda.ipynb                           # Exploratory data analysis
├── 03_models.ipynb                        # Model building, evaluation and refinement 
├── 04_forecast.ipynb                      # Forecasting to 2035
└── README.md
```

---

## Datasets

All datasets are sourced from [Our World in Data](https://ourworldindata.org/) and are publicly available for download:

| Dataset | Source | Variable |
|---------|--------|----------|
| CO₂ per unit energy | Our World in Data / Global Carbon Project | Target variable (gCO₂/kWh) |
| Electricity mix | Our World in Data / Ember | Fossil fuels, renewables, nuclear (TWh) |
| GDP per capita | Our World in Data / World Bank | GDP per capita (USD) |
| Population | Our World in Data | Total population |
| Energy per capita | Our World in Data / EIA | Per capita energy consumption (kWh) |
| Renewables share | Our World in Data / Ember | Share of electricity from renewables (%) |

---

## Methodology

### Data Preparation
- Six datasets merged on `Entity` (country) and `Year`
- Filtered to 46 Sub-Saharan African countries (excluding North Africa per UN definition)
- Final dataset: 1,090 observations across 2000–2023

### Features
**Core (energy mix):** fossil_fuels_twh, renewables_twh, nuclear_twh, renewables_share

**Supporting (socioeconomic):** gdp_per_capita, Population, energy_per_capita

**Target:** co2_intensity (gCO₂/kWh)

### Models
| Model | Test R² | RMSE | MAE |
|-------|---------|------|-----|
| Linear Regression (unscaled) | -0.0035 | 144.31 | 78.70 |
| Linear Regression (scaled) | 0.0618 | 139.53 | 77.91 |
| Random Forest (default) | 0.8438 | 56.93 | 27.43 |
| XGBoost (default) | 0.8935 | 47.01 | 25.43 |
| Random Forest (tuned) | 0.8421 | 57.25 | 27.02 |
| **XGBoost (tuned)** | **0.8946** | **46.77** | **27.10** |

### Forecasting
Future feature values projected using average annual growth rates calculated from 2013–2023 trends. XGBoost (tuned) used to predict carbon intensity for each country from 2024–2035.

---

## Requirements

```
pandas
numpy
scikit-learn
xgboost
matplotlib
seaborn
jupyter
```

Install all dependencies:
```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn jupyter
```

---

## How to Run

1. Clone this repository
2. Download the six datasets from Our World in Data (links above) and place in the `Data/` folder
3. Run `01_explore.ipynb` for data preparation 
4. Run `02_eda.ipynb` for exploratory data analysis
5. Run `03_models.ipynb` for model building, evaluation and refinement 
6. Run `04_forecast.ipynb`for forecasting to 2035

---

## Citation

> *This repository accompanies a manuscript currently under review.*

---

## Author

**Joshua Akhigbe**
Microbiologist & Data Science Researcher
Port Harcourt, Nigeria

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](www.linkedin.com/in/joshua-akhigbe-290597355)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black)](https://github.com/)

---

## License

This project is open source and available under the [MIT License](LICENSE).
