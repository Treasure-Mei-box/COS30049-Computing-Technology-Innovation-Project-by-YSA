# COS30049 Computing Technology Innovation Project (YSA)

**AirAware: data, analysis, and model notebooks**

This repository is the earlier AirAware project for Team YSA. It covers data collection and cleaning, exploratory analysis, and machine learning notebooks for Malaysia, Singapore, and Thailand from 2014 to 2024.

The web application built from this work is in a separate repository:

**[COS30049 Assignment 3: Full-Stack Web Development for AI Application](https://github.com/sharin-io/COS30049-Assignment3-Full-Stack-Web-Development-for-AI-Application)**

**Live demo:** [https://cos30049-assignment3-full-stack-web-imta.onrender.com](https://cos30049-assignment3-full-stack-web-imta.onrender.com)

## Assignment Information

- **Course**: COS30049 - Computing Technology Innovation Project
- **Project**: AirAware: Air Quality and Health Application
- **Team**: Yadanar Theint, Shin Thant Thi Ri, Aung Si Hein
- **Scope**: Historical AQI and weather data, EDA, and model notebooks

## Project Description

AirAware started here as a data and modelling project. The goal was to collect pollutant and weather records for Malaysia, Singapore, and Thailand, clean them into daily regional series, study AQI patterns, and train models for classification, regression, and clustering.

The combined analysis file is `data/FINAL_ANALYSIS.csv`:
- **61,581** rows
- **3** countries
- **18** regions
- **2014-01-01 to 2024-12-31**
- Fields include AQI, temperature, relative humidity, wind speed, and AQI category

The Assignment 3 web app uses this historical work for maps, charts, and forecasting. This repository does not contain the React frontend or the live Express/FastAPI services.

## What This Repository Contains

- Country data cleaning for Malaysia, Singapore, and Thailand
- Cross-country EDA on the combined dataset
- Classification notebooks for AQI categories
- Regression notebooks for numeric AQI, including Random Forest and XGBoost
- Clustering notebooks using DBSCAN and KMeans
- Saved figures in `visualizations/`
- Analysis notes in `docs/02_explanation_of_data_analysis.md`

## Table of Contents

- [Assignment Information](#assignment-information)
- [Project Description](#project-description)
- [Related Application](#related-application)
- [Repository Structure](#repository-structure)
- [Setup](#setup)
- [Notebooks](#notebooks)
- [Team](#team)
- [Sources](#sources)

## Related Application

To run or view the finished web app, use the Assignment 3 repository:

[https://github.com/sharin-io/COS30049-Assignment3-Full-Stack-Web-Development-for-AI-Application](https://github.com/sharin-io/COS30049-Assignment3-Full-Stack-Web-Development-for-AI-Application)

That project provides:
- Live AQI search from the WAQI API
- Historical maps and charts
- A 180-day forecast page
- Local setup for React, Express, and FastAPI

This repository is the source for the historical dataset and the original model experiments.

## Repository Structure

```
COS30049-Computing-Technology-Innovation-Project-by-YSA/
├── data/
│   ├── FINAL_ANALYSIS.csv
│   ├── malaysia/
│   ├── singapore/
│   └── thailand/
├── notebooks/
│   ├── final_analysis_eda.ipynb
│   ├── Malaysia/
│   ├── Singapore/
│   └── Thailand/
├── models/
│   ├── Classification AQI categories/
│   ├── Regression/
│   └── Clustering/
├── visualizations/
│   └── final_analysis/
├── docs/
│   └── 02_explanation_of_data_analysis.md
├── requirements.txt
└── README.md
```

## Setup

These steps were checked on macOS. Create the environment from the repository root.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows:

```bash
.venv\Scripts\activate
```

Confirm that `data/FINAL_ANALYSIS.csv` is present. If a notebook cannot find the project files, update `PROJECT_ROOT` in the first cell.

## Notebooks

Start JupyterLab from the repository root:

```bash
jupyter lab
```

| Task | Notebook |
| --- | --- |
| Cross-country EDA | `notebooks/final_analysis_eda.ipynb` |
| Singapore cleaning | `notebooks/Singapore/data_cleaning.ipynb` |
| AQI categories | `models/Classification AQI categories/ClassificationModels.ipynb` |
| Random Forest regression | `models/Regression/Random Forest Regression/Random_Forest_Regression.ipynb` |
| XGBoost regression | `models/Regression/XGBRegressor/XGBRegressor.ipynb` |
| Clustering | `models/Clustering/DBSCAN/DBSCAN.ipynb`, `models/Clustering/KMeans/KMeans.ipynb` |

EDA figures are saved in `visualizations/final_analysis/`. The written interpretation is in `docs/02_explanation_of_data_analysis.md`.

Country cleaning notebooks are under `notebooks/Malaysia/`, `notebooks/Singapore/`, and `notebooks/Thailand/`.

## Team

| Name | Student ID |
| --- | --- |
| Yadanar Theint | 104992813 / J22037276 |
| Shin Thant Thi Ri | 104842811 / J22037681 |
| Aung Si Hein | 105229693 / J23039263 |

## Sources

- [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api)
- [WAQI Thailand](https://aqicn.org/map/thailand/)
- [WAQI Malaysia](https://aqicn.org/map/malaysia/)
- [Singapore Government Data Portal](https://data.gov.sg)

## License

This project is for educational purposes (COS30049).
