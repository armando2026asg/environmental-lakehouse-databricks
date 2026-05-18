# Environmental Lakehouse Databricks Project



End-to-end data engineering project built with Azure Databricks, Unity Catalog, Delta Lake, PySpark, and Open-Meteo APIs.

The project ingests reference city data, weather forecast data, and air quality forecast data, processes them through a Medallion Architecture, and produces a Gold table ready for analytics and dashboarding.

---

## Project Overview

This project simulates a small environmental intelligence lakehouse.

It collects data from:

- A reference `cities.csv` file stored in cloud storage
- Open-Meteo Weather Forecast API
- Open-Meteo Air Quality API

The pipeline transforms the data through:

```text
Landing
→ Bronze
→ Silver
→ Gold
→ Quality Checks
```

The final Gold table provides daily environmental indicators by city, including weather metrics, air quality metrics, and a simple environmental risk score.

---

## Architecture

```text
ADLS Gen2 / Cloud Storage
        ↓
Unity Catalog Volume
        ↓
Databricks Notebooks
        ↓
Bronze Delta Tables
        ↓
Silver Delta Tables
        ↓
Gold Delta Table
        ↓
Quality Checks
        ↓
Dashboard-ready data
```

---

## Technologies Used

- Azure Databricks
- Apache Spark / PySpark
- Delta Lake
- Unity Catalog
- Azure Data Lake Storage Gen2
- Databricks Workflows
- Open-Meteo APIs
- SQL
- Python

---

## Data Sources

### Reference Cities

A small CSV file containing Spanish cities and their geographical coordinates.

Example fields:

```text
city_id
city
region
country
latitude
longitude
population
priority
```

### Weather Forecast API

Source: Open-Meteo Forecast API

Main variables used:

```text
temperature_2m
relative_humidity_2m
precipitation
wind_speed_10m
```

### Air Quality API

Source: Open-Meteo Air Quality API

Main variables used:

```text
pm10
pm2_5
carbon_monoxide
nitrogen_dioxide
ozone
european_aqi
```

---

## Medallion Architecture

### Bronze Layer

Raw ingested data stored as Delta tables.

Tables:

```text
bronze.raw_cities
bronze.raw_weather_forecast
bronze.raw_air_quality
```

Bronze keeps the data close to the source format, with minimal transformation.

---

### Silver Layer

Cleaned and standardized data.

Tables:

```text
silver.clean_cities
silver.clean_weather_forecast
silver.clean_air_quality
```

Silver transformations include:

- Column renaming
- Type casting
- Timestamp and date creation
- Duplicate removal
- Standardized field names
- Processing timestamps

---

### Gold Layer

Business-ready aggregated data.

Table:

```text
gold.daily_environment_summary
```

The Gold table combines weather and air quality data at city/day level.

Example metrics:

```text
avg_temperature_2m
max_temperature_2m
min_temperature_2m
total_precipitation_mm
max_wind_speed_10m
avg_relative_humidity_2m
avg_pm10
avg_pm2_5
avg_european_aqi
max_european_aqi
environmental_risk_score
```

---

## Environmental Risk Score

A simple environmental risk score is calculated using business flags.

Each active condition adds 1 point:

```text
hot day          → +1
rainy day        → +1
windy day        → +1
bad air quality  → +1
```

The score ranges from:

```text
0 = low environmental risk
4 = higher environmental risk
```

This is a simple example metric created for analytical and dashboarding purposes.

---

## Notebook Structure

```text
notebooks/
├── 00_config_and_setup
├── 01_ingest_reference_cities
├── 02_ingest_open_meteo_weather
├── 03_ingest_open_meteo_air_quality
├── 04_silver_to_gold_environmental_summary
└── 05_quality_checks
```

### 00_config_and_setup

Central configuration notebook.

Defines:

- Catalog and schema names
- Table names
- Unity Catalog Volume paths
- API URLs

### 01_ingest_reference_cities

Reads the reference cities CSV file and creates:

```text
bronze.raw_cities
silver.clean_cities
```

### 02_ingest_open_meteo_weather

Reads cities from Silver, calls the Open-Meteo Weather API, and creates:

```text
bronze.raw_weather_forecast
silver.clean_weather_forecast
```

### 03_ingest_open_meteo_air_quality

Reads cities from Silver, calls the Open-Meteo Air Quality API, and creates:

```text
bronze.raw_air_quality
silver.clean_air_quality
```

### 04_silver_to_gold_environmental_summary

Aggregates Silver weather and air quality data into:

```text
gold.daily_environment_summary
```

### 05_quality_checks

Runs data quality checks over Silver and Gold tables.

Checks include:

- Unique city IDs
- No null key fields
- No duplicated city/hour records
- Expected 24 records per city/day
- One Gold row per city/day
- Valid environmental risk score range

The notebook fails if any quality check fails.

---

## Workflow Orchestration

The pipeline is orchestrated using Databricks Workflows.

Execution order:

```text
01_ingest_reference_cities
→ 02_ingest_open_meteo_weather
→ 03_ingest_open_meteo_air_quality
→ 04_silver_to_gold_environmental_summary
→ 05_quality_checks
```

The final quality check task validates the output of the pipeline.

---

## Unity Catalog

This project uses Unity Catalog to organize and govern data assets.

The main catalog contains schemas for each data layer:

```text
landing
bronze
silver
gold
quarantine
```

A Unity Catalog Volume is used to access the landing area where the reference CSV file is stored.

Storage access is handled through Unity Catalog concepts such as storage credentials and external locations.

Detailed Unity Catalog and Azure infrastructure setup notes will be added in a future documentation update.

---

## Setup Files

```text
setup/
├── catalog_setup.sql
└── populate_sample_data_example
```

### catalog_setup.sql

Contains SQL setup statements for creating catalog, schemas, external locations, and volumes.

### populate_sample_data_example

Optional setup notebook showing how to create and upload the sample `cities.csv` file.

This notebook is not part of the production pipeline.

No real secrets, storage keys, or credentials should be committed to this repository.

---

## Repository Structure

```text
environmental-lakehouse-databricks/
├── assets/
├── docs/
├── notebooks/
│   ├── 00_config_and_setup
│   ├── 01_ingest_reference_cities
│   ├── 02_ingest_open_meteo_weather
│   ├── 03_ingest_open_meteo_air_quality
│   ├── 04_silver_to_gold_environmental_summary
│   └── 05_quality_checks
├── setup/
│   ├── catalog_setup.sql
│   └── populate_sample_data_example
└── README.md
```

---

## How to Run

1. Configure the required Azure Databricks workspace and Unity Catalog objects.
2. Upload the sample `cities.csv` file to the configured landing path.
3. Run the notebooks in this order:

```text
00_config_and_setup
01_ingest_reference_cities
02_ingest_open_meteo_weather
03_ingest_open_meteo_air_quality
04_silver_to_gold_environmental_summary
05_quality_checks
```

Alternatively, run the configured Databricks Workflow.

---

## Current Status

Implemented:

- Reference cities ingestion
- Weather API ingestion
- Air quality API ingestion
- Bronze, Silver, and Gold Delta tables
- Gold environmental daily summary
- Data quality checks
- Databricks Workflow orchestration

Planned improvements:

- Dashboard creation
- Architecture diagram
- More detailed Unity Catalog / Azure setup documentation
- Additional data quality checks
- Optional Power BI or Databricks SQL dashboard

---

## Project Purpose

This project was built as a hands-on portfolio project to practice:

- Data ingestion from APIs and files
- Medallion Architecture
- PySpark transformations
- Delta Lake tables
- Unity Catalog organization
- Workflow orchestration
- Data quality validation
- Analytics-ready Gold modeling