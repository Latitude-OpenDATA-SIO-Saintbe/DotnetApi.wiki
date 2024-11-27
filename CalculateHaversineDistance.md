# `CalculateHaversineDistance` Method Documentation

## Overview

The **`CalculateHaversineDistance`** method is a key function in the **Metheo API** project, designed to compute the great-circle distance between two points on the Earth's surface. This distance is calculated using the Haversine formula, which is a mathematical model that takes into account the spherical shape of the Earth.

The method is particularly useful for geographical applications where it's necessary to determine the distance between two locations based on their latitude and longitude coordinates.

## Purpose

The **`CalculateHaversineDistance`** method calculates the shortest distance over the Earth's surface between two geographical points. This distance is crucial in a variety of applications such as weather forecasting, geolocation-based services, and navigation systems.

## Parameters

The method takes two sets of geographical coordinates as input parameters:

- **Latitude1** (`double`): The latitude of the first location (in degrees), which should be between -90 and 90.
  
- **Longitude1** (`double`): The longitude of the first location (in degrees), which should be between -180 and 180.
  
- **Latitude2** (`double`): The latitude of the second location (in degrees), which should also be between -90 and 90.
  
- **Longitude2** (`double`): The longitude of the second location (in degrees), which should be between -180 and 180.

## Return Value

The method returns a **double** value representing the great-circle distance between the two geographical points, expressed in kilometers. This value is computed using the Haversine formula, which accounts for the curvature of the Earth, resulting in a more accurate distance calculation than simple Euclidean geometry.

## Formula

The Haversine formula calculates the distance between two points on the surface of a sphere based on their latitudes and longitudes:

\[
a = \sin^2\left(\frac{\Delta \phi}{2}\right) + \cos(\phi_1) \cdot \cos(\phi_2) \cdot \sin^2\left(\frac{\Delta \lambda}{2}\right)
\]

\[
c = 2 \cdot \text{atan2}\left(\sqrt{a}, \sqrt{1-a}\right)
\]

\[
d = R \cdot c
\]

Where:
- \( \phi_1 \) and \( \phi_2 \) are the latitudes of the two points (in radians),
- \( \lambda_1 \) and \( \lambda_2 \) are the longitudes of the two points (in radians),
- \( \Delta \phi = \phi_2 - \phi_1 \) and \( \Delta \lambda = \lambda_2 - \lambda_1 \),
- \( R \) is the radius of the Earth (mean radius = 6,371 km),
- \( d \) is the distance between the two points (in kilometers).
![image](https://sketchplanations.com/_next/image?url=https%3A%2F%2Fimages.prismic.io%2Fsketchplanations%2Fe1e45776-aa40-4806-820e-b5c5b8050f4b_SP%2B687%2B-%2BThe%2Bhaversine%2Bformula.png%3Fauto%3Dcompress%2Cformat&w=1080&q=75)

## Usage Example

To use the **`CalculateHaversineDistance`** method, simply provide the latitude and longitude of the two locations whose distance you want to calculate. Below is an example usage:

```csharp
double latitude1 = 40.7128;
double longitude1 = -74.0060;  // New York City
double latitude2 = 34.0522;
double longitude2 = -118.2437; // Los Angeles

double distance = ApiHelper.CalculateHaversineDistance(latitude1, longitude1, latitude2, longitude2);
Console.WriteLine("The distance between New York City and Los Angeles is: " + distance + " kilometers.");
```

Output:

```
The distance between New York City and Los Angeles is: 3935.748 kilometers.
```

## Error Handling

The method may throw exceptions under the following conditions:

- **ArgumentOutOfRangeException**: If any of the latitude or longitude values are outside the valid geographical ranges (latitude between -90 and 90, longitude between -180 and 180), the method will throw an exception.
  
- **ArgumentException**: If the provided coordinates are NaN or invalid for any other reason, an exception will be thrown.

## Best Practices

- **Coordinate Validation**: Always ensure that the input latitude and longitude values are within the valid ranges before calling the method. This can be done with a validation check before invoking the method.
  
- **Handling Large Distances**: For very large distances (e.g., distances that span continents), the method performs well, but consider caching the results for frequently requested locations to optimize performance.

- **Error Handling**: Make sure to wrap calls to **`CalculateHaversineDistance`** in a try-catch block to handle potential exceptions when working with user input or external data sources.

## Example Application

Here is an example of how the **`CalculateHaversineDistance`** method could be used in a weather-based application:

### Scenario: Determine the distance between two weather stations
If you are building an application that needs to calculate the distance between two weather stations for the purpose of forecasting, you could use this method to find the distance between their locations. This can be useful in cases where you want to prioritize nearby weather stations or calculate the proximity of stations to a specific location.

### Code Example:

```csharp
double station1Latitude = 40.7128; // New York City
double station1Longitude = -74.0060;
double station2Latitude = 34.0522; // Los Angeles
double station2Longitude = -118.2437;

double distanceBetweenStations = ApiHelper.CalculateHaversineDistance(station1Latitude, station1Longitude, station2Latitude, station2Longitude);
Console.WriteLine($"Distance between Station 1 and Station 2: {distanceBetweenStations} km");
```

Output:

```
Distance between Station 1 and Station 2: 3935.748 km
```

## Conclusion

The **`CalculateHaversineDistance`** method is an essential utility in the **Metheo API** project for calculating the great-circle distance between two geographical points. By using the Haversine formula, it ensures accurate results based on the curvature of the Earth, making it suitable for applications that involve geographical and distance-based calculations. With proper input validation and error handling, it can be seamlessly integrated into any weather or geolocation-based service.