# `WeatherDataService.cs` Documentation

## Overview

The **`WeatherDataService.cs`** file is responsible for handling weather-related data in the **Metheo API** project. It interacts with external weather data sources, fetches relevant weather information, and processes the data to be used by the API. The service abstracts the complexity of data retrieval and provides an easy-to-use interface for other components of the system to access weather data.

## Purpose

The **`WeatherDataService`** is designed to:
- Fetch weather data from external APIs or sources.
- Process and format the weather data to match the required structure.
- Provide easy access to weather information such as temperature, humidity, wind speed, etc.
- Handle errors and ensure data consistency.

### Common Use Cases:
- Fetching real-time weather data for a specified location.
- Retrieving weather forecasts (e.g., hourly, daily).
- Handling historical weather data if required.
- Integrating third-party APIs (such as OpenWeather, Meteo, or other weather services).

## Key Components

### 1. **Namespace Declaration**

The **`WeatherDataService.cs`** file is typically part of the `Services` namespace of the project.

```csharp
namespace Metheo.API.Services
{
    public class WeatherDataService
    {
        // Service logic goes here
    }
}
```

- **`WeatherDataService`**: This is the main class that handles the weather data logic and interacts with external APIs.
  
### 2. **Dependencies**

The **`WeatherDataService`** depends on services such as:
- **HttpClient**: A service for making HTTP requests to external APIs.
- **API keys or Configuration values**: To interact with weather APIs, often stored in a configuration file (like `appsettings.json` or environment variables).
- **DTOs (Data Transfer Objects)**: These objects are used to structure and format the data retrieved from the external weather API.

```csharp
private readonly HttpClient _httpClient;
private readonly string _weatherApiKey;
```

These services are injected through the constructor of the **`WeatherDataService`**.

### 3. **Constructor**

The constructor of **`WeatherDataService`** typically receives dependencies such as **`HttpClient`** and any required API keys or configuration values.

```csharp
public WeatherDataService(HttpClient httpClient, IConfiguration configuration)
{
    _httpClient = httpClient;
    _weatherApiKey = configuration["WeatherApi:ApiKey"];
}
```

- **`HttpClient`**: Used to send requests to external weather services and retrieve the weather data.
- **`IConfiguration`**: Used to fetch configuration values (like API keys, endpoints, etc.) from settings files or environment variables.

### 4. **Fetching Weather Data**

The **`WeatherDataService`** may expose methods for fetching weather data for a specific location, such as current weather or forecasts.

#### Example: Fetching Current Weather

```csharp
public async Task<WeatherData> GetCurrentWeatherAsync(string city)
{
    var response = await _httpClient.GetAsync($"https://api.weather.com/v3/weather/current?city={city}&apiKey={_weatherApiKey}");
    if (!response.IsSuccessStatusCode)
    {
        throw new Exception("Failed to retrieve weather data.");
    }

    var weatherData = await response.Content.ReadAsAsync<WeatherData>();
    return weatherData;
}
```

- **Input**: The method accepts a `city` parameter, which is used to specify the location for which the weather data is requested.
- **Output**: The method returns an instance of **`WeatherData`**, which contains the current weather data for the requested city.
- **Error Handling**: If the request fails or the response is not successful, an exception is thrown.

### 5. **Parsing and Formatting Data**

The **`WeatherDataService`** is also responsible for transforming the raw data retrieved from external APIs into a structured format. This may involve:
- Parsing JSON responses.
- Mapping API responses to **DTOs** or domain models.
- Filtering and formatting the data to match the API’s requirements.

For example, the **`WeatherData`** DTO might look like this:

```csharp
public class WeatherData
{
    public double Temperature { get; set; }
    public double Humidity { get; set; }
    public double WindSpeed { get; set; }
    public string Description { get; set; }
}
```

- **`Temperature`**: The current temperature for the location.
- **`Humidity`**: The current humidity level.
- **`WindSpeed`**: The wind speed at the location.
- **`Description`**: A textual description of the weather (e.g., "Clear skies").

### 6. **Error Handling**

The **`WeatherDataService`** class is responsible for handling errors that may occur during the weather data retrieval process. This includes:
- **Invalid API responses**: When the external weather API returns an error or an unexpected result.
- **Network issues**: When the service cannot connect to the external API due to network issues.
- **Data parsing errors**: When the weather data cannot be properly parsed into the expected format.

To ensure proper handling, the service should catch exceptions, log the errors, and return appropriate error messages or status codes.

### 7. **Example API Endpoint**

The **`WeatherDataService`** can be integrated into a controller to expose weather data through an API endpoint.

```csharp
[Route("api/weather")]
[ApiController]
public class WeatherController : ControllerBase
{
    private readonly WeatherDataService _weatherDataService;

    public WeatherController(WeatherDataService weatherDataService)
    {
        _weatherDataService = weatherDataService;
    }

    [HttpGet("current/{city}")]
    public async Task<IActionResult> GetCurrentWeather(string city)
    {
        try
        {
            var weatherData = await _weatherDataService.GetCurrentWeatherAsync(city);
            return Ok(weatherData);
        }
        catch (Exception ex)
        {
            return StatusCode(500, new { Message = ex.Message });
        }
    }
}
```

### 8. **Caching (Optional)**

To improve performance and reduce the load on the external weather API, the **`WeatherDataService`** may implement caching mechanisms. This would involve storing the retrieved weather data for a short period (e.g., 5-10 minutes) and serving cached data for subsequent requests within that period.

This could be done using an in-memory cache (e.g., **`MemoryCache`**) or a distributed cache if required.

```csharp
public class WeatherDataService
{
    private readonly IMemoryCache _cache;

    public WeatherDataService(IMemoryCache memoryCache)
    {
        _cache = memoryCache;
    }

    public async Task<WeatherData> GetCurrentWeatherAsync(string city)
    {
        if (_cache.TryGetValue(city, out WeatherData cachedData))
        {
            return cachedData;
        }

        var weatherData = await FetchWeatherDataFromApi(city);
        _cache.Set(city, weatherData, TimeSpan.FromMinutes(10));
        return weatherData;
    }
}
```

### 9. **Example of `WeatherDataService.cs`**

```csharp
using System;
using System.Net.Http;
using System.Threading.Tasks;
using Metheo.API.Models;
using Microsoft.Extensions.Configuration;

namespace Metheo.API.Services
{
    public class WeatherDataService
    {
        private readonly HttpClient _httpClient;
        private readonly string _weatherApiKey;

        public WeatherDataService(HttpClient httpClient, IConfiguration configuration)
        {
            _httpClient = httpClient;
            _weatherApiKey = configuration["WeatherApi:ApiKey"];
        }

        public async Task<WeatherData> GetCurrentWeatherAsync(string city)
        {
            var response = await _httpClient.GetAsync($"https://api.weather.com/v3/weather/current?city={city}&apiKey={_weatherApiKey}");
            if (!response.IsSuccessStatusCode)
            {
                throw new Exception("Failed to retrieve weather data.");
            }

            var weatherData = await response.Content.ReadAsAsync<WeatherData>();
            return weatherData;
        }
    }
}
```

## Conclusion

The **`WeatherDataService.cs`** class is an essential part of the **Metheo API** project, handling the retrieval, processing, and formatting of weather data. By abstracting the complexities of interacting with external weather APIs, the service ensures that the rest of the application can easily access weather data for various locations. It also incorporates error handling, caching (optional), and configuration management to improve performance and reliability.