# `GenerateApiUrl` Method Documentation

## Overview

The **`GenerateApiUrl`** method is a utility function that is part of the **Metheo API** project. This method is designed to dynamically generate a URL that can be used to query weather data or other related information from external APIs. By providing specific parameters such as geographical coordinates and a selected forecast period, the method constructs a fully-formed URL suitable for making requests to a weather data source.

## Purpose

The primary purpose of the **`GenerateApiUrl`** method is to allow developers to generate API URLs for weather forecasting services, based on user-defined input. This method streamlines the process of constructing the appropriate URL for API calls, reducing the need for hardcoding URLs and providing flexibility for various input parameters.

## Parameters

The method typically requires the following parameters:

- **Latitude** (`double`): A numeric value representing the latitude of the location for which weather data is being requested. It should be a valid geographical coordinate between -90 and 90 degrees.
  
- **Longitude** (`double`): A numeric value representing the longitude of the location for which weather data is being requested. It should be a valid geographical coordinate between -180 and 180 degrees.
  
- **StartDate** (`DateTime`): The start date for the weather forecast query. This date marks the beginning of the forecast period and should be in the future relative to the current date to provide accurate results.
  
- **EndDate** (`DateTime`): The end date for the weather forecast query. This date marks the end of the forecast period. It should be later than the start date and can represent a specific day or a broader forecast window (e.g., a week or a month).
  
- **ForecastType** (`string`): The type of weather forecast data being requested, such as temperature, precipitation, or wind speed. This allows users to focus the query on specific weather parameters based on their needs.

## Return Value

The method returns a **string** that represents the fully-constructed URL. This URL can be used to make an HTTP request to the external weather data provider, retrieving the forecast based on the input parameters.

The returned URL typically includes the base URL of the API endpoint, followed by query parameters such as latitude, longitude, start date, end date, and the type of weather data requested.

Example:

```
https://api.weather.com/v3/forecast?lat=40.7128&lon=-74.0060&start=2024-11-01&end=2024-11-07&type=temperature
```

This URL corresponds to a forecast request for temperature data between November 1, 2024, and November 7, 2024, for the coordinates of New York City (latitude: 40.7128, longitude: -74.0060).

## Usage Example

In a typical scenario, developers would call the `GenerateApiUrl` method when they need to generate a URL for a weather forecast query. Here is an example of how the method might be used within the code:

```csharp
double latitude = 40.7128;
double longitude = -74.0060;
DateTime startDate = new DateTime(2024, 11, 1);
DateTime endDate = new DateTime(2024, 11, 7);
string forecastType = "temperature";

string apiUrl = ApiHelper.GenerateApiUrl(latitude, longitude, startDate, endDate, forecastType);
Console.WriteLine("Generated API URL: " + apiUrl);
```

Output:

```
Generated API URL: https://api.weather.com/v3/forecast?lat=40.7128&lon=-74.0060&start=2024-11-01&end=2024-11-07&type=temperature
```

## Error Handling

The method may throw exceptions under certain conditions, such as:

- **ArgumentOutOfRangeException**: If the latitude or longitude is out of the valid range (-90 to 90 for latitude and -180 to 180 for longitude), the method will throw an exception indicating that the geographical coordinates are invalid.
  
- **ArgumentException**: If the start date or end date is invalid (e.g., if the start date is later than the end date), the method will throw an exception. Additionally, if the forecast type is not recognized or unsupported, the method will throw an exception indicating an invalid forecast type.

- **FormatException**: If the date parameters are provided in an incorrect format or are not valid DateTime objects, the method will throw an exception.

## Best Practices

- **Parameter Validation**: Ensure that the input parameters, such as latitude, longitude, start date, and end date, are validated before passing them to the method. This will help avoid unnecessary errors during API URL generation.
  
- **Error Handling**: Always use a try-catch block when calling the `GenerateApiUrl` method to handle any potential exceptions that may arise from invalid inputs.

- **Cache Results**: For frequently used locations or forecast data, consider caching the generated URLs or the corresponding results to improve performance and reduce redundant API calls.

## Conclusion

The **`GenerateApiUrl`** method is a valuable tool in the **Metheo API** project, providing developers with an easy way to generate weather data query URLs based on dynamic inputs. By offering flexibility in terms of geographical coordinates, date ranges, and forecast types, it supports a wide variety of use cases for weather data integration. Proper validation and error handling are essential for ensuring reliable API calls and optimal performance when using this method.