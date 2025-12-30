# Weather App 🌤️

A simple Python application that displays today's weather information with a beautiful terminal interface.

## Features

- 🌍 Get weather by city name
- 📍 Get weather by coordinates (latitude/longitude)
- 🎨 Beautiful ASCII art display with emojis
- 🔄 Demo mode (works without API key)
- 🌡️ Temperature in Celsius
- 💨 Wind speed and direction
- 💧 Humidity and pressure information
- 👁️ Visibility data

## Installation

1. Make sure you have Python 3.6+ installed
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Demo Mode (No API Key Required)
```bash
python weather_app.py
```

### With Real Weather Data
1. Get a free API key from [OpenWeatherMap](https://openweathermap.org/api)
2. Run the app with your API key:
   ```bash
   python weather_app.py --api-key=YOUR_API_KEY_HERE
   ```

## Example Output

```
┌─────────────────────────────────────────┐
│           🌍 TODAY'S WEATHER            │
├─────────────────────────────────────────┤
│ 📍 Location: New York, US               │
│ 📅 Date: 2025-05-28 14:23               │
├─────────────────────────────────────────┤
│ ☀️ Weather: Clear Sky                   │
│ 🌡️  Temperature: 22.5°C                 │
│ 🤏 Feels like: 24.0°C                   │
│ 💧 Humidity: 65%                        │
│ 📊 Pressure: 1013 hPa                   │
│ 💨 Wind Speed: 3.2 m/s                  │
│ 👁️  Visibility: 10.0 km                  │
└─────────────────────────────────────────┘
```

## Weather Data Source

This app uses the [OpenWeatherMap API](https://openweathermap.org/) for real weather data. In demo mode, it displays sample data for demonstration purposes.

## Requirements

- Python 3.6+
- requests library
- Internet connection (for real weather data)

## License

This project is open source and available under the MIT License.

