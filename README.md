# Urban-Environmental-Intelligence

## Executive Summary

Urban Environmental Intelligence is a multi-scale environmental analytics project that examines urban conditions through four analytical perspectives: **global environmental profiling, Urban Heat Island (UHI) drivers, air quality dynamics, and urban vulnerability assessment**.

By evaluating environmental, structural, and public health indicators across multiple independent data sources, this project translates complex environmental datasets into an interactive, four-page Power BI dashboard designed to support urban planning and environmental decision-making.

---

## Project Overview & Objectives

The objective of this project is to provide a multi-dimensional view of urban environmental challenges while preserving the native granularity of each data source.

- **Multi-Scale Analytical Framework:** Evaluated distinct environmental dimensions across global cities, microclimate structural drivers, air quality trends, and targeted risk segmentation.
- **Preserved Data Granularity:** Maintained dataset independence to respect differences in geographic coverage, structure, and analytical grain rather than forcing artificial relationships.
- **Data-Driven Risk Profiling:** Identified high-risk urban areas to support targeted environmental interventions and public health strategies.

---

## Datasets & Data Architecture

This analysis evaluates three independent primary datasets sourced from Kaggle:

### 1. UHI Monitoring Dataset

Analyzes broader urban environmental indicators, including air temperature, AQI, population density, urban greenness, and heat-related mortality rates across 500 cities.

**Source:** Kaggle – Urban Heat Island Monitoring Dataset

### 2. UHI Cover Dataset

Examines detailed micro-scale urban characteristics, including building height, surface albedo, land surface temperature (LST), built-up density, vegetation coverage, and land-cover features.

**Source:** Kaggle – UHI Cover Dataset

### 3. Global Air Quality Dataset

Tracks ambient air pollutants and weather conditions over time, including PM2.5, PM10, NO2, SO2, CO, O3, temperature, humidity, and wind speed across multiple cities and countries.

**Source:** Kaggle – Global Air Quality Dataset

### Data Architecture

The datasets were intentionally maintained as **independent analytical tables** because they differ in geographic coverage, city overlap, and level of detail. Each dataset is analyzed within dedicated Power BI visual contexts to preserve data integrity and prevent misleading cross-table aggregation.

---

## Analytical Key Findings & Metrics

- **Urban Coverage:** Evaluated environmental indicators across **500 cities** in the UHI Monitoring dataset.
- **High-Risk Segmentation:** Identified **251 cities** with elevated vulnerability profiles, including **234 High Risk** cities and **17 Critical Risk** cities.
- **Urban Heat Drivers:** Observed that lower surface albedo values, averaging **0.32**, combined with higher built-up density, averaging **0.60**, were associated with urban air temperatures averaging **30.18°C**.
- **Environmental Conditions:** Recorded an average AQI of **117.77 across the analyzed cities**, while the air-quality dataset showed average PM10 and NO2 concentrations of **104.44** and **52.20**, respectively.
- **Health and Environmental Analysis:** Explored relationships between air-quality indicators, urban environmental conditions, and heat-related health risk measures.

---

## Methodological Approach & Technical Solutions

| Challenge Identified | Analytical Strategy Implemented |
|---|---|
| **Inconsistent Granularity Across Sources** | Maintained dataset independence rather than forcing a consolidated relational model, allowing each source to be analyzed at its appropriate level of detail. |
| **Non-Standardized Columns** | Cleaned and standardized field names and data structures in Python to ensure consistency within each analytical data stream. |
| **Multi-Source Visualization** | Built dedicated dashboard pages tailored to each dataset and used explicit DAX measures to support accurate KPI calculations and visual aggregation. |

---

## Technical Challenges & Resolutions

- **Data Granularity Decisions:** Identified early in the pipeline that city identifiers and geographic coverage differed across datasets. Rather than creating unsupported relationships, the analytical model was structured around independent datasets and dedicated visual contexts.

- **DAX Measure Adjustments:** Corrected field-reference mismatches during DAX development by explicitly mapping variables such as `urban_greenness_pct` and `population_density_per_km2` within `fact_uhi_monitoring_clean`.

- **Visual Filtering Calibration:** Resolved category aggregation issues in Top N charts by aligning visual dimensions with single-source fact fields and applying explicit filter logic.

---

## Skills & Key Takeaways

- **Data Architecture & Granularity Management:** Evaluated multi-source data structures and selected appropriate analytical approaches based on data alignment, coverage, and integrity.
- **Data Cleaning & Preprocessing:** Developed Python data-processing workflows using `pandas` and `numpy` to generate structured analytical datasets.
- **Multi-Table Power BI Architecture:** Designed a cohesive four-page interactive dashboard using custom navigation, slicers, KPI cards, and structured report layouts.
- **DAX Formulation:** Developed custom DAX measures using functions such as `AVERAGE`, `DISTINCTCOUNT`, and dynamic filter logic for KPI and risk analysis.
- **Environmental Risk Analytics:** Created a custom Urban Vulnerability Score to support comparative risk segmentation across cities.

---

## Repository Deliverables

| Deliverable | File |
|---|---|
| Dashboard Visual Summary | `Urban Environmental Intelligence-image.pdf` |
| Power BI Master File | `Urban Environmental Intelligence.pbix` |
| Dashboard Walkthrough Video | `Urban Environmental Intelligence-video.MP4` |
| Python Data Cleaning Script | `Urban Environmental Intelligence.ipynb` |
| Cleaned Air Quality Dataset | `fact_air_quality_clean.csv` |
| Cleaned UHI Cover Dataset | `fact_uhi_cover_clean.csv` |
| Cleaned UHI Monitoring Dataset | `fact_uhi_monitoring_clean.csv` |
