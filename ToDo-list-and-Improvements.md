# To Do

- [ ] Client module/command-line tool
  - [ ] database management
  - [x] ML pipeline
  - [ ] configure alerting
- [ ] Alerting module
- [ ] Crontab to fetch daily river data and insert to db.
- [ ] Crontab to fetch regularly historical data to retrain the ML model. Decide how regular (configurable with cli?)
- [ ] Crontab to run alerting module (that also fetches forecast data on the fly for inference)
- [ ] Insert CSV data into `postgres.flood_forecaster.historical_river_level` for every station needed
- [ ] Write documentation (wiki and readme)
- [ ] generalize data load (support csv / db)
- [ ] clean imports and use absoluts


# Improvements

- Fetch historical data from Swalim API. Find exact endpoint in: https://snrfa.faoswalim.org/stations/
- Change how to store password: Hash in `config.ini`?
- ConfigParser object is used in ML pipeline, need to use encapsulated getters instead of raw object (refactor needed)
- station metadata to be aligned (raw data)
- logging mechanism with different levels by configuration