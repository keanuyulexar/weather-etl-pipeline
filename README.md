# Weather ETL Pipeline

## Project Overview

This project demonstrates a simple ETL (Extract, Transform, Load) pipeline using the OpenWeather API. The pipeline extracts live weather data for selected South African cities, transforms the data into a clean and structured format, and stores it as a CSV file for further analysis.

## Data Source

* OpenWeather API
* https://openweathermap.org/api

## Tools Used

* Python
* Pandas
* Requests
* Jupyter Notebook
* OpenWeather API

## ETL Process

### Extract

* Connected to the OpenWeather API using an API key.
* Retrieved weather data for Johannesburg, Cape Town, and Durban.

### Transform

* Converted the API response into a Pandas DataFrame.
* Renamed columns for readability.
* Verified data types and organized the dataset.

### Load

* Saved the processed data as `processed_weather_data.csv`.

## Key Findings

* Durban recorded the highest temperature.
* Cape Town had the highest humidity.
* All three cities had cloudy weather during data collection.

## Author

Keanu Yule
