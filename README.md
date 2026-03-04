# WEATHER FORECAST CLI APPLICATION

**Project Overview**

A command-line Weather Bot built using Python that fetches real-time weather data and 7-day forecasts using the Open-Meteo Geocoding and Forecast APIs. The application includes retry handling, timeout management, and structured error handling to ensure reliable performance.

## Features

- City name geocoding
- Real-time temperature and weather conditions
- Daily forecast (Max, Min, Rainfall)
- Retry mechanism using urllib3 with exponential backoff
- Timeout and network error handling
- Clean formatted CLI output

### Data Source

Uses open meteo geocoding API

```javascript
url = "https://geocoding-api.open-meteo.com/v1/search"
```

### Tools Used

```javascript
Python, Requests, urllib3, REST API, JSON handling
```

### How to Run

1. Install dependencies:

```javascript
pip install -r requirements.txt
```

2. Run:

```javascript
python src/Python_APIs_Project.ipynb
```

## APIs Used

- Open-Meteo Geocoding API
- Open-Meteo Forecast API

## Technical Highlights

- Built reusable HTTP session using requests.Session()
- Implemented retry strategy using urllib3.Retry
- Handled HTTP status codes (429, 500, 502, 503, 504)
- Managed JSON parsing and response validation
- Applied WMO weather code mapping for user-friendly output

## Project Structure

- Notebook for data collection and analysis
- Saved cleaned dataset for reuse
- Visual outputs for insight presentation

## Conclusion

This project demonstrates practical API integration, structured error handling, and reliable HTTP communication using retry mechanisms. It reflects strong understanding of session management, JSON processing, and building resilient command-line utilities in Python.