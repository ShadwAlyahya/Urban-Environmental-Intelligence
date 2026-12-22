# Urban Environmental Intelligence

> **A Multi-Dimensional Analytics Framework for Urban Climate, Environmental Quality, and Vulnerability Assessment**

## Project Overview

**Urban Environmental Intelligence** is a multi-source environmental analytics project designed to explore the relationship between urban conditions, environmental quality, and public health indicators.

The project examines urban environments through four complementary analytical perspectives:

- **Global Environmental Overview:** City-level environmental profiling and urban vulnerability distribution.
- **Urban Heat Island (UHI) Drivers:** Investigation of structural and surface characteristics associated with urban temperature patterns.
- **Air Quality & Health:** Analysis of air pollution indicators, temporal trends, and heat-related health metrics.
- **Action & Vulnerability:** Identification and segmentation of cities according to environmental vulnerability levels to support strategic prioritization.

Using Python for data preparation and exploratory analysis and Power BI for interactive business intelligence, the project transforms multiple environmental datasets into a structured analytical experience.

---

## Dashboard Preview

The Power BI report consists of four interactive analytical pages.

### 1. Global Environmental Overview

Provides a high-level profile of urban environmental conditions across **500 cities**, covering temperature, greenness, population density, air quality, and vulnerability indicators.

![Global Environmental Overview](images/global-overview.png)

**Analytical focus:**
- City-level environmental KPI monitoring.
- Land-cover distribution across analyzed cities.
- Geographic distribution of urban vulnerability.
- Identification of cities with elevated vulnerability scores.
- Exploration of relationships between urban greenness, temperature, population density, and air quality.

### 2. Urban Heat Island (UHI) Drivers

Explores the structural and surface characteristics associated with urban temperature patterns, including building height, surface albedo, and built-up density.

![Urban Heat Island Drivers](images/uhi-drivers.png)

**Analytical focus:**
- Comparison of average air temperature across cities.
- Examination of building height and temperature patterns.
- Exploration of surface albedo and built-up density.
- Assessment of urban structural characteristics and their potential contribution to heat-related conditions.

### 3. Air Quality & Public Health

Examines air pollution indicators and their temporal behavior, alongside selected environmental and health-related metrics.

![Air Quality and Public Health](images/air-quality-health.png)

**Analytical focus:**
- Air Quality Index (AQI) trends over time.
- Comparison of PM10 and NO2 concentration indicators.
- Exploration of AQI and heat-related mortality patterns.
- Examination of relationships between selected pollutant indicators.

### 4. Urban Vulnerability & Strategic Action

Focuses on environmental risk segmentation and comparative vulnerability profiling to help identify cities that may require closer attention.

![Urban Vulnerability and Strategic Action](images/action-vulnerability.png)

**Analytical focus:**
- Distribution of urban vulnerability categories.
- Identification of high-risk and critical-risk city profiles.
- Comparison of heat-related mortality indicators across vulnerability categories.
- Development of a city-level risk matrix to support environmental intervention prioritization.

---

## Datasets & Data Architecture

The project integrates **three independent primary datasets** sourced from Kaggle.

| Dataset | Analytical Scope |
|---|---|
| UHI Monitoring Dataset | City-level temperature, AQI, population density, urban greenness, and heat-related mortality indicators. |
| UHI Cover Dataset | Urban structural characteristics, including building height, surface albedo, land surface temperature, vegetation, and land-cover features. |
| Global Air Quality Dataset | Air pollution indicators, weather conditions, and environmental measurements across cities and countries. |

### Data Architecture & Modeling Decisions

A key architectural decision was to preserve the independence of the three datasets rather than force them into a single relational model.

The sources differ in geographic coverage, city representation, and analytical granularity. Establishing relationships without sufficiently aligned keys or compatible levels of detail could introduce inaccurate aggregations and misleading analytical results.

Therefore, each dataset was prepared and analyzed within its appropriate analytical context, with dedicated dashboard visuals and measures.

This approach prioritizes **data integrity, appropriate aggregation, and analytical consistency**.

---

## Key Analytical Findings

The analysis produced several notable observations across the datasets:

| Analytical Area | Observed Results |
|---|---|
| Urban Coverage | 500 cities in the UHI Monitoring dataset. |
| Average Urban Temperature | 22.41 in the Global Environmental Overview. |
| Average Urban Greenness | 34.37. |
| Average Population Density | 5.23K. |
| Average AQI | 117.77 in the UHI Monitoring dataset. |
| UHI Structural Analysis | Average air temperature of 30.18 and average surface albedo of 0.32. |
| Built-up Density | Average value of 0.60 in the UHI structural analysis. |
| Air Quality Analysis | Average PM10 of 104.44 and average NO2 of 52.20. |
| Vulnerability Segmentation | 234 High Risk and 17 Critical Risk city records. |

*Note: Metrics are dataset-specific and should be interpreted within their respective source, geographic coverage, and measurement definitions. Observed associations do not establish causation.*

---

## Methodology & Technical Implementation

### 1. Data Preparation & Exploration
- Loaded and examined multiple environmental datasets using Python.
- Inspected dataset structures, column definitions, and data quality.
- Cleaned and standardized field names and data structures.
- Prepared separate analytical datasets while preserving their original granularity.

### 2. Exploratory Data Analysis (EDA)
- Examined distributions and summary statistics.
- Investigated environmental patterns across cities.
- Explored relationships between urban structural characteristics, temperature, air quality, and vulnerability indicators.
- Identified relevant dimensions and metrics for dashboard development.

### 3. Analytical Modeling
- Maintained separate analytical contexts for datasets with incompatible geographic coverage and granularity.
- Developed calculated measures and KPI logic using DAX.
- Implemented a custom Urban Vulnerability Score to support comparative risk segmentation.
- Applied visual-level filtering and category logic to improve analytical consistency.

### 4. Dashboard Development
- Designed a four-page interactive Power BI report.
- Implemented KPI cards, slicers, maps, trend charts, scatter plots, and risk matrices.
- Developed custom navigation to connect the analytical perspectives.
- Structured each page around a distinct environmental question and analytical objective.

---

## Technical Challenges & Solutions

| Challenge | Approach |
|---|---|
| Different geographic coverage across datasets | Preserved dataset independence instead of creating unsupported relationships. |
| Inconsistent column naming and structures | Standardized fields and prepared analytical datasets using Python. |
| Different levels of analytical granularity | Designed dedicated analytical contexts to avoid misleading cross-source aggregation. |
| KPI and DAX development | Mapped measures to their corresponding source fields and analytical context. |
| Category and Top N filtering | Calibrated visual dimensions and filtering logic to improve the accuracy of displayed results. |

---

## Technology Stack

| Technology | Application |
|---|---|
| Python | Data preparation, cleaning, and exploratory data analysis. |
| Pandas | Data manipulation and transformation. |
| NumPy | Numerical operations and analytical preparation. |
| Power BI | Interactive dashboard development and visualization. |
| DAX | KPI calculations, analytical measures, and vulnerability metrics. |
| Jupyter Notebook | Python analysis and documentation. |

---

## Skills Demonstrated

- Multi-Source Data Analysis
- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Python Data Manipulation
- Data Granularity & Integrity Assessment
- Analytical Data Architecture
- DAX Measure Development
- Power BI Dashboard Development
- Interactive Data Visualization
- Environmental & Urban Analytics
- Risk Segmentation
- KPI Design
- Data Storytelling

---

## Business & Analytical Value

The project demonstrates how environmental datasets can be transformed into structured insights that support:

- Monitoring environmental conditions across urban areas.
- Exploring factors associated with urban heat patterns.
- Understanding air quality indicators and their temporal behavior.
- Identifying cities with elevated environmental vulnerability.
- Supporting evidence-based prioritization of environmental assessment and intervention efforts.

The dashboard is designed as an analytical decision-support tool rather than a predictive or causal model.

---

## Repository Contents

| Deliverable | Description |
|---|---|
| `Urban Environmental Intelligence.pbix` | Complete interactive Power BI dashboard. |
| `Urban Environmental Intelligence.ipynb` | Python data preparation and exploratory analysis. |
| `Urban Environmental Intelligence-video.MP4` | Dashboard walkthrough and project demonstration. |
| `fact_air_quality_clean.csv` | Prepared air quality dataset. |
| `fact_uhi_cover_clean.csv` | Prepared UHI structural dataset. |
| `fact_uhi_monitoring_clean.csv` | Prepared UHI monitoring dataset. |
| `images/` | Dashboard screenshots displayed in this README. |

---

## Data Sources

The project uses three primary datasets obtained from Kaggle:

- UHI Monitoring Dataset
- UHI Cover Dataset
- Global Air Quality Dataset

Dataset source links can be added here to direct readers to the original publications.

---

**Developed as an independent data analytics project exploring the intersection of urban environments, climate indicators, air quality, and public health.**
