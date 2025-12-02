***

# Welcome to the `saadaal-flood-forecaster` wiki! ⛅ 

***


# System Pipeline Overview


This is a flood forecasting system that ingests weather data, trains ML models, generates predictions, and assesses flood risk for river stations in Somalia and Ethiopia.

## Pipeline Flow
### 1. Data Ingestion (`src/flood_forecaster/data_ingestion/`)
- Fetches weather forecast data from external APIs
- Ingests historical weather and river level data
- Stores data in PostgreSQL database tables:
  - `forecast_weather`: Future weather predictions
  - `historical_weather`: Past weather observations
  - `river_levels`: Historical river measurements

### 2. Data Storage (`sql/`)
- Database schema defined in `database_bootstrap.sql`
- Indexed for performance (`database_indexes.sql`)
- Views for easier querying (`database_views.sql`)
- Static reference data in `data/static/`:
  - `forecast-locations.csv`: Weather stations
  - `river_stations_metadata.csv`: River monitoring points
  - `station-mapping.json`: Links weather to river stations

### 3. Model Training (`src/flood_forecaster/ml_model/`)
- Trains Prophet time-series models for each river station
- Uses historical weather + river level data
- Saved models stored in `models/` directory
- Format: `Preprocessor_*-Prophet_*-{StationName}.json`

### 4. Inference & Prediction (`risk_assessment/`)
- Loads trained models
- Queries forecast weather data from database
- Generates river level predictions for 7+ days ahead
- Outputs predictions to database or files

### 5. Risk Assessment (`src/flood_forecaster/risk_assessment/`)
- Compares predicted river levels to thresholds
- Calculates flood risk levels (`low/medium/high`)
- Generates risk scores per station

### 6. Alerting (`src/flood_forecaster/alert_module/`)
- Sends notifications when risk exceeds thresholds
- Integration with external alerting systems

### 7. Automation (Cron-based)
- Container runs cron (`docker-entrypoint.sh` starts cron daemon)
- Scheduled job (`amadeus_saadaal_flood_forecaster_cron`):
  - Runs `scripts/amadeus_saadaal_flood_forecaster.sh`
  - Executes full pipeline: **ingest → predict → assess → alert**
  - Logs to `logs/logs_amadeus_saadaal_flood_forecaster.log`

### 8. CLI Interface (`src/flood_forecaster_cli/`)
- Manual execution via `flood-forecaster` command
- Commands for ingestion, training, inference, evaluation

## Deployment
- Dockerized: `Dockerfile` builds container with Python 3.12 + uv
- Scheduled execution: Cron runs pipeline periodically
- Database-driven: All data flows through PostgreSQL
- Stateless: Models and configs stored on disk/DB