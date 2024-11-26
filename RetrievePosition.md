# `RetrievePosition` Method Documentation

## Overview

The **`RetrievePosition`** method is a critical function within the **Metheo API** project that retrieves and validates geographical positions based on latitude and longitude values. This method ensures that the provided coordinates are valid and fall within acceptable ranges for latitude and longitude. It is widely used in applications that require geolocation functionality, such as weather apps, mapping services, or location-based services.

## Purpose

The **`RetrievePosition`** method serves the purpose of:
- Validating geographical coordinates (latitude and longitude) to ensure they are within the valid range.
- Throwing exceptions for invalid or out-of-range values, such as values that are not numbers (NaN) or coordinates outside the valid geographical limits.
- Returning a tuple containing the validated latitude and longitude values when they meet the required criteria.

This method is crucial for ensuring that any geolocation-related operations only proceed with valid data, preventing errors and data corruption in location-based services.

## Parameters

- **Latitude** (`double`): A `double` value representing the latitude coordinate. It must be between -90 and 90, inclusive.
- **Longitude** (`double`): A `double` value representing the longitude coordinate. It must be between -180 and 180, inclusive.

## Return Value

The method returns a tuple containing:
- **Latitude** (`double`): The validated latitude value.
- **Longitude** (`double`): The validated longitude value.

Both values are returned together as a tuple `(double lat, double lon)` if they meet the validation criteria.

## Method Logic

1. **Validation**:
   - The method first checks if the `Latitude` or `Longitude` values are `NaN` (Not a Number). If either value is `NaN`, the method throws an `ArgumentOutOfRangeException`.
   - The method then checks if the `Latitude` value is between -90 and 90. If it is outside this range, it throws an exception.
   - Similarly, the method checks if the `Longitude` value is between -180 and 180. If the longitude is outside this range, it throws an exception.

2. **Return**:
   - If both the latitude and longitude pass the validation checks, the method returns them as a tuple in the format `(Latitude, Longitude)`.

## Usage Example

Here’s an example of how to use the **`RetrievePosition`** method to validate geographical coordinates:

```csharp
try
{
    double latitude = 48.8566;  // Latitude for Paris
    double longitude = 2.3522;  // Longitude for Paris
    var position = Position.RetrievePosition(latitude, longitude);
    Console.WriteLine($"Validated Position: Latitude = {position.lat}, Longitude = {position.lon}");
}
catch (ArgumentOutOfRangeException ex)
{
    Console.WriteLine($"Error: {ex.Message}");
}
```

### Example Output:

```
Validated Position: Latitude = 48.8566, Longitude = 2.3522
```

In this case, the coordinates for Paris are valid, and the method returns the tuple `(48.8566, 2.3522)`.

### Example of Invalid Coordinates:

```csharp
try
{
    double latitude = 100.0;  // Invalid latitude
    double longitude = 200.0; // Invalid longitude
    var position = Position.RetrievePosition(latitude, longitude);
}
catch (ArgumentOutOfRangeException ex)
{
    Console.WriteLine($"Error: {ex.Message}");
}
```

### Example Output:

```
Error: Invalid latitude or longitude value.
```

In this case, both the latitude and longitude are outside the valid ranges, so an exception is thrown, and the error message is displayed.

## Error Handling

The **`RetrievePosition`** method throws an **`ArgumentOutOfRangeException`** in the following cases:
- If either the `Latitude` or `Longitude` is `NaN` (Not a Number).
- If the `Latitude` is outside the valid range of -90 to 90.
- If the `Longitude` is outside the valid range of -180 to 180.

The exception message provides a clear explanation of what went wrong, allowing developers to handle errors appropriately.

## Best Practices

- **Data Validation**: Always ensure that the input data is validated before passing it to the **`RetrievePosition`** method. If there is any chance the coordinates might be invalid or come from an unreliable source, this method will prevent further errors by throwing exceptions when the input is invalid.
  
- **Exception Handling**: Properly handle the `ArgumentOutOfRangeException` to catch any invalid coordinates and handle them gracefully, whether by providing a fallback location, prompting the user for new coordinates, or logging the error for further investigation.

- **Use of `double` Type**: Latitude and longitude are typically expressed as `double` values due to the precision required for representing geographical coordinates. Ensure that the values passed to this method are of type `double` to match the method’s parameter types.

## Example Application

The **`RetrievePosition`** method is typically used in location-based services, such as:
- **Weather Forecasting**: Retrieving weather data for a specific location by validating the coordinates first.
- **Geolocation**: Determining the location of a user or device based on GPS coordinates.
- **Mapping Services**: Using valid coordinates to display locations on a map or calculate distances between two points.

### Scenario: Validating User-Submitted Coordinates

In a location-based app, users may input their coordinates (latitude and longitude) to search for nearby locations, services, or points of interest. The **`RetrievePosition`** method ensures the coordinates are valid before making API requests or performing calculations.

```csharp
try
{
    double userLatitude = 40.730610;  // User-provided latitude
    double userLongitude = -73.935242; // User-provided longitude
    var validatedPosition = Position.RetrievePosition(userLatitude, userLongitude);
    Console.WriteLine($"User's location is valid: Latitude = {validatedPosition.lat}, Longitude = {validatedPosition.lon}");
}
catch (ArgumentOutOfRangeException ex)
{
    Console.WriteLine($"Error: {ex.Message}");
}
```

### Example Output:

```
User's location is valid: Latitude = 40.73061, Longitude = -73.935242
```

## Conclusion

The **`RetrievePosition`** method is an essential tool for any geolocation-based application. By validating the geographical coordinates before use, it helps ensure that the application behaves as expected, preventing errors caused by invalid or out-of-range data. Proper handling of exceptions ensures that the application remains stable, even when incorrect coordinates are provided.