# Weather Data ETL Pipeline 🌦️

## Overview

This project implements an **ETL (Extract, Transform, Load) pipeline** using Python to collect, clean, transform, and store weather data. It demonstrates the fundamental concepts of data engineering by integrating multiple data sources and loading processed data into a structured SQLite database.

The pipeline uses the Open-Meteo Weather API to retrieve current weather information and also supports data extraction from local CSV files and Google Drive.

## Features

- **Extract:** Fetch weather data from the Open-Meteo API, local CSV files, and Google Drive.
- **Transform:** Clean the data, remove duplicates, handle missing values, convert timestamps, extract dates, and standardize temperature measurements to Celsius.
- **Load:** Store the transformed data in an SQLite database using Pandas.
- **Data Preview:** Display the processed data and inspect stored records.
- **Reusable ETL Functions:** Organize the workflow into reusable functions for extraction, transformation, and loading.

## Technologies Used

- Python
- Pandas
- NumPy
- Requests
- SQLite
- Jupyter Notebook
- Open-Meteo Weather API

## How It Works

1. **Extract:** Retrieve weather data from the selected source.
2. **Transform:** Validate the required columns, remove duplicate records, process timestamps, and normalize temperature units.
3. **Load:** Save the cleaned data into the `weather` table in the `weather_data.db` SQLite database.
4. **Verify:** Query the database to inspect the stored weather records.

## How to Run

1. Clone this repository.
2. Install the required dependencies:

   ```bash
   pip install pandas numpy requests
   ```

3. Open `weatherdataETL.ipynb` in Jupyter Notebook or Google Colab.
4. Run the notebook cells in order.
5. Execute the ETL pipeline:

   ```python
   etl(source='weather_api')
   ```

   You can also load data from a local CSV file:

   ```python
   etl(source='csv', path_or_id='weather_data.csv')
   ```

   Or from a publicly accessible Google Drive CSV file:

   ```python
   etl(source='drive', path_or_id='YOUR_GOOGLE_DRIVE_FILE_ID')
   ```

6. Inspect the processed records in the generated SQLite database.

## Learning Outcomes

This project helped me gain practical experience with ETL pipeline design, API integration, data cleaning, data transformation, database storage, and Python-based data engineering workflows.

## Future Improvements

- Add automated scheduling for regular weather data collection.
- Improve missing-value handling and data validation.
- Expand the pipeline to collect historical weather data.
- Integrate data visualization tools for weather trend analysis.
- Add logging and error-handling improvements.

## Author

Created as a hands-on data engineering project to practice building an end-to-end ETL pipeline using Python.
