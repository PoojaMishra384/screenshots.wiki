# Weather Forecast API Documentation
The Weather Forecast API provides real-time weather information for cities worldwide. It's designed for developers who need to integrate weather data into their applications, websites, or services.

🔗 Base URL
https://api.openweathermap.org/data/2.5
________________________________________
🔐 Authentication
This API uses an API Key for authentication. You'll need to include your API key in each request.
*  API Key Parameter: appid
*  How to Obtain: Register for a free account at [OpenWeatherMap](https://home.openweathermap.org/) to get your API key.
________________________________________
📋 Endpoints
1. Get Current Weather Data
*  Endpoint: /weather
*  Method: GET
*  Description: Retrieves current weather data for a specific city.

🔧 Request Parameters
Parameter   |	Type |	Required |	Description|
------------|--------|-----------|-------------------|
q	    |string  |	Yes	 |City name (e.g., London)|
appid       |string  |	Yes	 |Your API key|
units	    |string  | No	 | Units of measurement (metric or imperial)|

📥 Example Request
GET https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_API_KEY&units=metric

Example Response

```
{
    "coord": {
        "lon": -0.1257,
        "lat": 51.5085
    },
    "weather": [
        {
            "id": 802,
            "main": "Clouds",
            "description": "scattered clouds",
            "icon": "03d"
        }
    ],
    "base": "stations",
    "main": {
        "temp": 15.06,
        "feels_like": 14.66,
        "temp_min": 15.06,
        "temp_max": 15.06,
        "pressure": 1012,
        "humidity": 78,
        "sea_level": 1012,
        "grnd_level": 1009
    },
    "visibility": 10000,
    "wind": {
        "speed": 5.43,
        "deg": 263,
        "gust": 10.13
    },
    "clouds": {
        "all": 28
    },
    "dt": 1748415875,
    "sys": {
        "country": "GB",
        "sunrise": 1748404356,
        "sunset": 1748462600
    },
    "timezone": 3600,
    "id": 2643743,
    "name": "London",
    "cod": 200
}
```
2. Get 5-Day Weather Forecast
*  Endpoint: /forecast
*  Method: GET
*  Description: Retrieves 5-day weather forecast data in 3-hour intervals for a specific city.

🔧 Request Parameters

Parameter   |	Type |	Required |	Description|
------------|--------|-----------|-------------------|
q	    |string  |	Yes	 |City name (e.g., London)|
appid       |string  |	Yes	 |Your API key|
units	    |string  | No	 | Units of measurement (metric or imperial)|


📥 Example Request
GET https://api.openweathermap.org/data/2.5/forecast?q=London&appid=YOUR_API_KEY&units=metric

📤 Example Response

```
{
    "cod": "200",
    "message": 0,
    "cnt": 40,
    "list": [
        {
            "dt": 1748422800,
            "main": {
                "temp": 15.34,
                "feels_like": 14.94,
                "temp_min": 15.34,
                "temp_max": 16.44,
                "pressure": 1013,
                "sea_level": 1013,
                "grnd_level": 1011,
                "humidity": 77,
                "temp_kf": -1.1
            },
            "weather": [
                {
                    "id": 500,
                    "main": "Rain",
                    "description": "light rain",
                    "icon": "10d"
                }
            ],
            "clouds": {
                "all": 64
            },
            "wind": {
                "speed": 6.17,
                "deg": 277,
                "gust": 9.3
            },
            "visibility": 10000,
            "pop": 1,
            "rain": {
                "3h": 0.6
            },
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-28 09:00:00"
        },
        {
            "dt": 1748433600,
            "main": {
                "temp": 17.08,
                "feels_like": 16.59,
                "temp_min": 17.08,
                "temp_max": 18.23,
                "pressure": 1015,
                "sea_level": 1015,
                "grnd_level": 1013,
                "humidity": 67,
                "temp_kf": -1.15
            },
            "weather": [
                {
                    "id": 500,
                    "main": "Rain",
                    "description": "light rain",
                    "icon": "10d"
                }
            ],
            "clouds": {
                "all": 65
            },
            "wind": {
                "speed": 5.72,
                "deg": 276,
                "gust": 7.83
            },
            "visibility": 10000,
            "pop": 0.9,
            "rain": {
                "3h": 0.13
            },
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-28 12:00:00"
        },
        {
            "dt": 1748444400,
            "main": {
                "temp": 20.89,
                "feels_like": 20.29,
                "temp_min": 20.89,
                "temp_max": 20.89,
                "pressure": 1018,
                "sea_level": 1018,
                "grnd_level": 1014,
                "humidity": 48,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 803,
                    "main": "Clouds",
                    "description": "broken clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 77
            },
            "wind": {
                "speed": 5.17,
                "deg": 286,
                "gust": 8.21
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-28 15:00:00"
        },
        {
            "dt": 1748455200,
            "main": {
                "temp": 19.74,
                "feels_like": 19.13,
                "temp_min": 19.74,
                "temp_max": 19.74,
                "pressure": 1019,
                "sea_level": 1019,
                "grnd_level": 1015,
                "humidity": 52,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 803,
                    "main": "Clouds",
                    "description": "broken clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 75
            },
            "wind": {
                "speed": 3.62,
                "deg": 296,
                "gust": 6.38
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-28 18:00:00"
        },
        {
            "dt": 1748466000,
            "main": {
                "temp": 15.03,
                "feels_like": 14.49,
                "temp_min": 15.03,
                "temp_max": 15.03,
                "pressure": 1021,
                "sea_level": 1021,
                "grnd_level": 1017,
                "humidity": 73,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04n"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 3.41,
                "deg": 259,
                "gust": 7.77
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "n"
            },
            "dt_txt": "2025-05-28 21:00:00"
        },
        {
            "dt": 1748476800,
            "main": {
                "temp": 13.45,
                "feels_like": 12.84,
                "temp_min": 13.45,
                "temp_max": 13.45,
                "pressure": 1022,
                "sea_level": 1022,
                "grnd_level": 1017,
                "humidity": 76,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04n"
                }
            ],
            "clouds": {
                "all": 99
            },
            "wind": {
                "speed": 2.64,
                "deg": 239,
                "gust": 7.37
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "n"
            },
            "dt_txt": "2025-05-29 00:00:00"
        },
        {
            "dt": 1748487600,
            "main": {
                "temp": 13.41,
                "feels_like": 12.76,
                "temp_min": 13.41,
                "temp_max": 13.41,
                "pressure": 1020,
                "sea_level": 1020,
                "grnd_level": 1016,
                "humidity": 75,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04n"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 2.46,
                "deg": 210,
                "gust": 8.26
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "n"
            },
            "dt_txt": "2025-05-29 03:00:00"
        },
        {
            "dt": 1748498400,
            "main": {
                "temp": 14.65,
                "feels_like": 14.18,
                "temp_min": 14.65,
                "temp_max": 14.65,
                "pressure": 1019,
                "sea_level": 1019,
                "grnd_level": 1015,
                "humidity": 77,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 4.74,
                "deg": 214,
                "gust": 12.7
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-29 06:00:00"
        },
        {
            "dt": 1748509200,
            "main": {
                "temp": 16.73,
                "feels_like": 16.65,
                "temp_min": 16.73,
                "temp_max": 16.73,
                "pressure": 1019,
                "sea_level": 1019,
                "grnd_level": 1015,
                "humidity": 84,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 99
            },
            "wind": {
                "speed": 5.34,
                "deg": 226,
                "gust": 12.03
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-29 09:00:00"
        },
        {
            "dt": 1748520000,
            "main": {
                "temp": 20.18,
                "feels_like": 20.03,
                "temp_min": 20.18,
                "temp_max": 20.18,
                "pressure": 1019,
                "sea_level": 1019,
                "grnd_level": 1015,
                "humidity": 68,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 5.94,
                "deg": 241,
                "gust": 10.66
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-29 12:00:00"
        },
        {
            "dt": 1748530800,
            "main": {
                "temp": 22.76,
                "feels_like": 22.63,
                "temp_min": 22.76,
                "temp_max": 22.76,
                "pressure": 1018,
                "sea_level": 1018,
                "grnd_level": 1014,
                "humidity": 59,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 99
            },
            "wind": {
                "speed": 5.83,
                "deg": 240,
                "gust": 10.38
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-29 15:00:00"
        },
        {
            "dt": 1748541600,
            "main": {
                "temp": 21.41,
                "feels_like": 21.41,
                "temp_min": 21.41,
                "temp_max": 21.41,
                "pressure": 1018,
                "sea_level": 1018,
                "grnd_level": 1014,
                "humidity": 69,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 99
            },
            "wind": {
                "speed": 5.18,
                "deg": 230,
                "gust": 9.12
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-29 18:00:00"
        },
        {
            "dt": 1748552400,
            "main": {
                "temp": 17.43,
                "feels_like": 17.37,
                "temp_min": 17.43,
                "temp_max": 17.43,
                "pressure": 1019,
                "sea_level": 1019,
                "grnd_level": 1015,
                "humidity": 82,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04n"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 4.31,
                "deg": 228,
                "gust": 10.35
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "n"
            },
            "dt_txt": "2025-05-29 21:00:00"
        },
        {
            "dt": 1748563200,
            "main": {
                "temp": 15.4,
                "feels_like": 15.29,
                "temp_min": 15.4,
                "temp_max": 15.4,
                "pressure": 1019,
                "sea_level": 1019,
                "grnd_level": 1015,
                "humidity": 88,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04n"
                }
            ],
            "clouds": {
                "all": 95
            },
            "wind": {
                "speed": 3.78,
                "deg": 229,
                "gust": 11
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "n"
            },
            "dt_txt": "2025-05-30 00:00:00"
        },
        {
            "dt": 1748574000,
            "main": {
                "temp": 14.28,
                "feels_like": 14.04,
                "temp_min": 14.28,
                "temp_max": 14.28,
                "pressure": 1019,
                "sea_level": 1019,
                "grnd_level": 1015,
                "humidity": 87,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 800,
                    "main": "Clear",
                    "description": "clear sky",
                    "icon": "01n"
                }
            ],
            "clouds": {
                "all": 2
            },
            "wind": {
                "speed": 3.9,
                "deg": 233,
                "gust": 11.77
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "n"
            },
            "dt_txt": "2025-05-30 03:00:00"
        },
        {
            "dt": 1748584800,
            "main": {
                "temp": 15.5,
                "feels_like": 15.19,
                "temp_min": 15.5,
                "temp_max": 15.5,
                "pressure": 1020,
                "sea_level": 1020,
                "grnd_level": 1015,
                "humidity": 80,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 800,
                    "main": "Clear",
                    "description": "clear sky",
                    "icon": "01d"
                }
            ],
            "clouds": {
                "all": 1
            },
            "wind": {
                "speed": 4.29,
                "deg": 239,
                "gust": 10.42
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-30 06:00:00"
        },
        {
            "dt": 1748595600,
            "main": {
                "temp": 20.87,
                "feels_like": 20.5,
                "temp_min": 20.87,
                "temp_max": 20.87,
                "pressure": 1019,
                "sea_level": 1019,
                "grnd_level": 1015,
                "humidity": 57,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 800,
                    "main": "Clear",
                    "description": "clear sky",
                    "icon": "01d"
                }
            ],
            "clouds": {
                "all": 0
            },
            "wind": {
                "speed": 4.95,
                "deg": 244,
                "gust": 7.65
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-30 09:00:00"
        },
        {
            "dt": 1748606400,
            "main": {
                "temp": 24.02,
                "feels_like": 23.68,
                "temp_min": 24.02,
                "temp_max": 24.02,
                "pressure": 1019,
                "sea_level": 1019,
                "grnd_level": 1014,
                "humidity": 46,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 802,
                    "main": "Clouds",
                    "description": "scattered clouds",
                    "icon": "03d"
                }
            ],
            "clouds": {
                "all": 32
            },
            "wind": {
                "speed": 5,
                "deg": 260,
                "gust": 7.57
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-30 12:00:00"
        },
        {
            "dt": 1748617200,
            "main": {
                "temp": 23.99,
                "feels_like": 23.67,
                "temp_min": 23.99,
                "temp_max": 23.99,
                "pressure": 1019,
                "sea_level": 1019,
                "grnd_level": 1014,
                "humidity": 47,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 4.75,
                "deg": 262,
                "gust": 6.65
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-30 15:00:00"
        },
        {
            "dt": 1748628000,
            "main": {
                "temp": 22.18,
                "feels_like": 21.97,
                "temp_min": 22.18,
                "temp_max": 22.18,
                "pressure": 1019,
                "sea_level": 1019,
                "grnd_level": 1014,
                "humidity": 58,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 3.53,
                "deg": 249,
                "gust": 4.93
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-30 18:00:00"
        },
        {
            "dt": 1748638800,
            "main": {
                "temp": 18.26,
                "feels_like": 18.28,
                "temp_min": 18.26,
                "temp_max": 18.26,
                "pressure": 1019,
                "sea_level": 1019,
                "grnd_level": 1015,
                "humidity": 82,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 500,
                    "main": "Rain",
                    "description": "light rain",
                    "icon": "10n"
                }
            ],
            "clouds": {
                "all": 84
            },
            "wind": {
                "speed": 2.06,
                "deg": 226,
                "gust": 5.35
            },
            "visibility": 10000,
            "pop": 0.2,
            "rain": {
                "3h": 0.15
            },
            "sys": {
                "pod": "n"
            },
            "dt_txt": "2025-05-30 21:00:00"
        },
        {
            "dt": 1748649600,
            "main": {
                "temp": 16.85,
                "feels_like": 16.89,
                "temp_min": 16.85,
                "temp_max": 16.85,
                "pressure": 1020,
                "sea_level": 1020,
                "grnd_level": 1015,
                "humidity": 88,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04n"
                }
            ],
            "clouds": {
                "all": 92
            },
            "wind": {
                "speed": 1.58,
                "deg": 241,
                "gust": 3.81
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "n"
            },
            "dt_txt": "2025-05-31 00:00:00"
        },
        {
            "dt": 1748660400,
            "main": {
                "temp": 15.56,
                "feels_like": 15.52,
                "temp_min": 15.56,
                "temp_max": 15.56,
                "pressure": 1019,
                "sea_level": 1019,
                "grnd_level": 1015,
                "humidity": 90,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04n"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 1.55,
                "deg": 248,
                "gust": 3.89
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "n"
            },
            "dt_txt": "2025-05-31 03:00:00"
        },
        {
            "dt": 1748671200,
            "main": {
                "temp": 16.08,
                "feels_like": 15.91,
                "temp_min": 16.08,
                "temp_max": 16.08,
                "pressure": 1019,
                "sea_level": 1019,
                "grnd_level": 1015,
                "humidity": 83,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 1.37,
                "deg": 265,
                "gust": 2.14
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-31 06:00:00"
        },
        {
            "dt": 1748682000,
            "main": {
                "temp": 19.18,
                "feels_like": 18.96,
                "temp_min": 19.18,
                "temp_max": 19.18,
                "pressure": 1020,
                "sea_level": 1020,
                "grnd_level": 1015,
                "humidity": 69,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 2.64,
                "deg": 238,
                "gust": 4.06
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-31 09:00:00"
        },
        {
            "dt": 1748692800,
            "main": {
                "temp": 22.33,
                "feels_like": 21.79,
                "temp_min": 22.33,
                "temp_max": 22.33,
                "pressure": 1019,
                "sea_level": 1019,
                "grnd_level": 1014,
                "humidity": 45,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 3.48,
                "deg": 260,
                "gust": 4.92
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-31 12:00:00"
        },
        {
            "dt": 1748703600,
            "main": {
                "temp": 24.53,
                "feels_like": 24.03,
                "temp_min": 24.53,
                "temp_max": 24.53,
                "pressure": 1017,
                "sea_level": 1017,
                "grnd_level": 1013,
                "humidity": 38,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 803,
                    "main": "Clouds",
                    "description": "broken clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 64
            },
            "wind": {
                "speed": 4.22,
                "deg": 253,
                "gust": 5.87
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-31 15:00:00"
        },
        {
            "dt": 1748714400,
            "main": {
                "temp": 22.91,
                "feels_like": 22.43,
                "temp_min": 22.91,
                "temp_max": 22.91,
                "pressure": 1017,
                "sea_level": 1017,
                "grnd_level": 1012,
                "humidity": 45,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 802,
                    "main": "Clouds",
                    "description": "scattered clouds",
                    "icon": "03d"
                }
            ],
            "clouds": {
                "all": 39
            },
            "wind": {
                "speed": 4.17,
                "deg": 255,
                "gust": 5.41
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-05-31 18:00:00"
        },
        {
            "dt": 1748725200,
            "main": {
                "temp": 18.27,
                "feels_like": 17.95,
                "temp_min": 18.27,
                "temp_max": 18.27,
                "pressure": 1018,
                "sea_level": 1018,
                "grnd_level": 1013,
                "humidity": 69,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 800,
                    "main": "Clear",
                    "description": "clear sky",
                    "icon": "01n"
                }
            ],
            "clouds": {
                "all": 9
            },
            "wind": {
                "speed": 2.9,
                "deg": 261,
                "gust": 6.51
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "n"
            },
            "dt_txt": "2025-05-31 21:00:00"
        },
        {
            "dt": 1748736000,
            "main": {
                "temp": 15.44,
                "feels_like": 15.05,
                "temp_min": 15.44,
                "temp_max": 15.44,
                "pressure": 1017,
                "sea_level": 1017,
                "grnd_level": 1013,
                "humidity": 77,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 800,
                    "main": "Clear",
                    "description": "clear sky",
                    "icon": "01n"
                }
            ],
            "clouds": {
                "all": 5
            },
            "wind": {
                "speed": 2.61,
                "deg": 259,
                "gust": 7.46
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "n"
            },
            "dt_txt": "2025-06-01 00:00:00"
        },
        {
            "dt": 1748746800,
            "main": {
                "temp": 13.69,
                "feels_like": 13.18,
                "temp_min": 13.69,
                "temp_max": 13.69,
                "pressure": 1017,
                "sea_level": 1017,
                "grnd_level": 1013,
                "humidity": 79,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 803,
                    "main": "Clouds",
                    "description": "broken clouds",
                    "icon": "04n"
                }
            ],
            "clouds": {
                "all": 70
            },
            "wind": {
                "speed": 2.75,
                "deg": 248,
                "gust": 8.5
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "n"
            },
            "dt_txt": "2025-06-01 03:00:00"
        },
        {
            "dt": 1748757600,
            "main": {
                "temp": 14.07,
                "feels_like": 13.54,
                "temp_min": 14.07,
                "temp_max": 14.07,
                "pressure": 1017,
                "sea_level": 1017,
                "grnd_level": 1013,
                "humidity": 77,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 85
            },
            "wind": {
                "speed": 3.53,
                "deg": 256,
                "gust": 7.48
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-06-01 06:00:00"
        },
        {
            "dt": 1748768400,
            "main": {
                "temp": 17.28,
                "feels_like": 16.53,
                "temp_min": 17.28,
                "temp_max": 17.28,
                "pressure": 1017,
                "sea_level": 1017,
                "grnd_level": 1012,
                "humidity": 56,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 4.68,
                "deg": 263,
                "gust": 7.21
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-06-01 09:00:00"
        },
        {
            "dt": 1748779200,
            "main": {
                "temp": 20.29,
                "feels_like": 19.39,
                "temp_min": 20.29,
                "temp_max": 20.29,
                "pressure": 1016,
                "sea_level": 1016,
                "grnd_level": 1012,
                "humidity": 39,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 4.85,
                "deg": 257,
                "gust": 6.95
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-06-01 12:00:00"
        },
        {
            "dt": 1748790000,
            "main": {
                "temp": 20.9,
                "feels_like": 20.04,
                "temp_min": 20.9,
                "temp_max": 20.9,
                "pressure": 1016,
                "sea_level": 1016,
                "grnd_level": 1012,
                "humidity": 38,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 5.35,
                "deg": 271,
                "gust": 7.2
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-06-01 15:00:00"
        },
        {
            "dt": 1748800800,
            "main": {
                "temp": 18.81,
                "feels_like": 17.92,
                "temp_min": 18.81,
                "temp_max": 18.81,
                "pressure": 1016,
                "sea_level": 1016,
                "grnd_level": 1012,
                "humidity": 45,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04d"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 4.88,
                "deg": 281,
                "gust": 5.99
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-06-01 18:00:00"
        },
        {
            "dt": 1748811600,
            "main": {
                "temp": 15.92,
                "feels_like": 15.06,
                "temp_min": 15.92,
                "temp_max": 15.92,
                "pressure": 1017,
                "sea_level": 1017,
                "grnd_level": 1013,
                "humidity": 57,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04n"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 3.03,
                "deg": 275,
                "gust": 7.05
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "n"
            },
            "dt_txt": "2025-06-01 21:00:00"
        },
        {
            "dt": 1748822400,
            "main": {
                "temp": 13.98,
                "feels_like": 13.13,
                "temp_min": 13.98,
                "temp_max": 13.98,
                "pressure": 1017,
                "sea_level": 1017,
                "grnd_level": 1013,
                "humidity": 65,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04n"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 2.96,
                "deg": 260,
                "gust": 7.4
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "n"
            },
            "dt_txt": "2025-06-02 00:00:00"
        },
        {
            "dt": 1748833200,
            "main": {
                "temp": 12.19,
                "feels_like": 11.5,
                "temp_min": 12.19,
                "temp_max": 12.19,
                "pressure": 1017,
                "sea_level": 1017,
                "grnd_level": 1012,
                "humidity": 78,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 804,
                    "main": "Clouds",
                    "description": "overcast clouds",
                    "icon": "04n"
                }
            ],
            "clouds": {
                "all": 100
            },
            "wind": {
                "speed": 2.39,
                "deg": 253,
                "gust": 6.26
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "n"
            },
            "dt_txt": "2025-06-02 03:00:00"
        },
        {
            "dt": 1748844000,
            "main": {
                "temp": 13.09,
                "feels_like": 12.39,
                "temp_min": 13.09,
                "temp_max": 13.09,
                "pressure": 1017,
                "sea_level": 1017,
                "grnd_level": 1013,
                "humidity": 74,
                "temp_kf": 0
            },
            "weather": [
                {
                    "id": 802,
                    "main": "Clouds",
                    "description": "scattered clouds",
                    "icon": "03d"
                }
            ],
            "clouds": {
                "all": 50
            },
            "wind": {
                "speed": 2.42,
                "deg": 274,
                "gust": 3.95
            },
            "visibility": 10000,
            "pop": 0,
            "sys": {
                "pod": "d"
            },
            "dt_txt": "2025-06-02 06:00:00"
        }
    ],
    "city": {
        "id": 2643743,
        "name": "London",
        "coord": {
            "lat": 51.5085,
            "lon": -0.1257
        },
        "country": "GB",
        "population": 1000000,
        "timezone": 3600,
        "sunrise": 1748404356,
        "sunset": 1748462600
    }
}
```

*  Status Code - 200 OK
*  Response Time - 361ms

📌 Notes
* Units:
  *  metric: Celsius
  *  imperial: Fahrenheit
  *  If not specified, the default is Kelvin.
* API Key Security:
  *  Keep your API key confidential.
  *  Do not expose it in public repositories or client-side code.
________________________________________
📞 Support
For further assistance or inquiries:
*  Website: [OpenWeatherMap Support](https://home.openweathermap.org/questions)
*  Email: info@openweathermap.org


