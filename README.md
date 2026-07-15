# BoostMobility NYC Urban Analytics

Urban mobility analysis and demand prediction web app for New York City data.

BoostMobility combines machine learning models, geospatial visualization, interactive dashboards, and cloud-backed datasets to explore how demand, subway behavior, events, money, and tipping patterns move through the city.

## What It Does

- Predicts mobility demand with pre-trained LightGBM models.
- Explores NYC subway and transport data with interactive maps.
- Analyzes events, economic indicators, and tipping behavior.
- Serves the project through a Flask web application.
- Uses Plotly and Folium for interactive visualizations.
- Supports MinIO-backed datasets for cloud-style data access.
- Ships with a Docker workflow for quick deployment.

## Why It Is Interesting

This project is a practical urban-data system rather than a single notebook. It connects data ingestion, trained models, map generation, backend routes, templates, static assets, and deployment into one usable web product.

The fun part is the mess: transport data, demand signals, events, money, and city behavior all trying to explain each other badly enough that a dashboard becomes necessary.

## Tech Stack

- Python 3.13
- Flask
- LightGBM
- pandas / GeoPandas
- scikit-learn
- Plotly
- Folium
- MinIO
- Docker
- HTML / CSS / JavaScript

## Repository Structure

```text
.
|-- web/                         # Flask web application
|   |-- app.py                   # application entry point
|   |-- routes/                  # demand, subway, events, money, tips routes
|   |-- services/                # prediction and analysis logic
|   |-- templates/               # HTML views
|   `-- static/                  # CSS, JS, images, generated maps
|-- utils/                       # shared utilities
|-- Dockerfile                   # container setup
|-- pyproject.toml               # Python dependencies
|-- uv.lock                      # uv lockfile
`-- README.md
```

## Quick Start

Run with Docker:

```bash
docker run -p 5000:5000 mariogradocker/boostmobility-app:latest
```

Or run locally with uv:

```bash
git clone https://github.com/leverageAlpha/boostmobility-nyc-urban-analytics.git
cd boostmobility-nyc-urban-analytics
pip install uv
uv sync
uv run python -m web.app
```

The app is available at `http://localhost:5000` by default.

## Data Modes

The project supports multiple execution modes:

- Docker for quick demo usage.
- Local development with MinIO-backed data.
- Fully local mode using downloaded datasets and the `local` branch.

For MinIO mode, create a `.env` file with the required credentials:

```env
ACCESS_KEY=your_access_key
SECRET_KEY=your_secret_key
```

The original academic setup may require UCM network access for some data sources.

## Portfolio Note

Collaborative UCM project by Mario Granados Guerrero, Francisco Pastor Ruiz, Carlos Vallejo Ros, and Alvaro Alonso Ortega.

I keep this repo public because it shows the kind of work that sits between data science and software engineering: trained models, city-scale datasets, maps, dashboards, deployment, and enough real-world friction to make the code earn its keep.
