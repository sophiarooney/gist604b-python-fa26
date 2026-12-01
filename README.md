# Python for GIS

**Student:** Sophia Rooney  

**Course:** GIST 604B – Open Source GIS  

**Module:** Module 3 - Python for GIS  

**University of Arizona**

## Project Description
In this project I used Python and GeoPandas to explore and analyze geospatial data, which I downloaded data from the EPA, Natural Earth, and the National Parks Service. I used Jupyter notebooks to learn how to use Pandas and GeoPandas to create functions that were used to analyze the data. 

## Tools and Technologies
- Jupyter Notebooks
- Pandas
- GeoPandas

## What I Did
- Download data from the EPA, Natural Earth, and the National Parks Service
- Use Jupyter notebooks to understand each Pandas and GeoPandas function
- Implement and test the functions for use in geospatial analysis 

## How to View / Run
Browse the Jupyter notebooks and .py files as well as the downloaded data in this GitHub repository. Create a new codespace to run the notebooks and create the functions that are implemented in this repository. The notebooks are used to explain each piece of code that is then implemented in the functions which can be found in the /src folder. 

## Repository Structure

    .
    ├── README.md
    ├── .devcontainer
    │   ├── devcontainer.json
    │   ├── Dockerfile
    ├── data/
    │   ├── neighborhood_samples.geojson
    │   ├── temperature_readings.csv
    │   └── weather_stations.csv
    ├── notebooks/
    │   ├── pandas/
    │   ├── geopandas/
    │   └── rasterio/
    ├── src/
    │   ├── pandas_basics.py
    │   ├── geopandas_basics.py
    │   └── download_real_data.py
    ├── tests/
    │   ├── test_pandas_basics.py
    │   └── test_geopandas_basics.py
    ├── pyproject.toml
    └── uv.lock
