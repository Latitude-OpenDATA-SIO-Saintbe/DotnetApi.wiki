# `GetDateRange` Method Documentation

## Overview

The **`GetDateRange`** method is an important utility within the **Metheo API** project that helps retrieve a range of dates based on certain parameters, such as the current date or a user-specified date. This method is especially useful for applications that need to work with time-based data, such as weather forecasting, event tracking, or historical data analysis.

The **`GetDateRange`** method ensures that the start and end dates of the range are calculated correctly, while also considering edge cases like handling different months, leap years, or year transitions.

## Purpose

The **`GetDateRange`** method is designed to return a valid range of dates, typically the start and end of a given time period (e.g., the current week, current month, or any other period). It is most commonly used in scenarios where you need to calculate a time range that can later be used to filter data, generate reports, or display time-based information.

## Parameters

The method accepts the following parameters:

- **Date** (`DateTime`): A `DateTime` value representing a reference date. This date serves as the anchor point to calculate the range. Typically, this is the current date, but it can be any valid `DateTime` value.
  
- **PeriodType** (`PeriodType`): An enum or string that defines the period type for the range. Common options might include "Week", "Month", "Year", etc. This parameter determines the kind of range the method will calculate.

## Return Value

The method returns a tuple containing two `DateTime` objects: the **start date** and the **end date** of the calculated range. The dates are always calculated with proper consideration for time zones, daylight saving changes, and valid date transitions.

- **Start Date** (`DateTime`): The beginning of the calculated period (e.g., the first day of the current week or month).
  
- **End Date** (`DateTime`): The end of the calculated period (e.g., the last day of the current week or month).

## Method Logic

### For a "Week" Period:
- The method calculates the start and end dates of the current week. The start of the week is typically considered Sunday (or Monday, depending on your locale), and the end of the week is the following Saturday (or Sunday, depending on your locale).

### For a "Month" Period:
- The method returns the start and end dates of the current month. The start date is the first day of the month, and the end date is the last day of the month, which is dynamically calculated based on the month and year (to account for different month lengths and leap years).

### For a "Year" Period:
- The method returns the start and end dates of the current year. The start date is January 1st of the current year, and the end date is December 31st.

## Usage Example

Here’s an example of how to use the **`GetDateRange`** method to calculate the start and end dates of the current month:

```csharp
DateTime currentDate = DateTime.Now; // Today's date
var dateRange = ApiHelper.GetDateRange(currentDate, "Month");
Console.WriteLine($"Start Date: {dateRange.startDate}");
Console.WriteLine($"End Date: {dateRange.endDate}");
```

### Example Output:

```
Start Date: 2024-11-01
End Date: 2024-11-30
```

## Error Handling

The method may throw exceptions in the following scenarios:

- **ArgumentException**: If an invalid `PeriodType` is passed (e.g., a string that does not match any supported period type like "Week", "Month", "Year").
  
- **ArgumentNullException**: If the provided `DateTime` value is `null` or invalid.
  
- **ArgumentOutOfRangeException**: If the input `DateTime` is outside the valid range of dates supported by the method (e.g., before 1/1/0001 or after 12/31/9999).

## Best Practices

- **Valid Period Types**: Always ensure that the `PeriodType` passed into the method is valid and correctly formatted. Use enums if possible to avoid passing incorrect strings.
  
- **Edge Cases**: Consider edge cases such as the transition between months or years, especially if the input date is near the end or beginning of a period.

- **Date Handling**: When working with time zones, ensure that the `DateTime` value passed to the method is in the correct time zone, or adjust for it if necessary.

## Example Application

The **`GetDateRange`** method is especially useful in applications that require time-based filtering of data, such as weather forecasting or event scheduling applications. For instance, if you are building a weather application that needs to fetch data for a specific week or month, you can use this method to calculate the date range and then fetch the relevant weather data for that period.

### Scenario: Fetching Weather Data for a Week
In a weather forecasting application, you could use **`GetDateRange`** to calculate the start and end dates of the current week, then use those dates to query the database or an external API for weather data for that specific week.

### Code Example:

```csharp
DateTime today = DateTime.Now; // Current date
var weeklyRange = ApiHelper.GetDateRange(today, "Week");

Console.WriteLine($"Fetching weather data from {weeklyRange.startDate} to {weeklyRange.endDate}...");
```

### Example Output:

```
Fetching weather data from 2024-11-24 to 2024-11-30...
```

## Conclusion

The **`GetDateRange`** method is an essential utility for time-based applications that need to calculate date ranges based on a reference date and a specified period. By using this method, you can easily determine the start and end dates of a given period, making it highly useful for applications that involve data segmentation by time. Proper error handling and consideration of time zone changes will help ensure its robustness in production environments.
[mermaid scheme](https://www.mermaidchart.com/raw/a2c0521e-90ca-42a2-97e5-ea13af34b491?theme=dark&version=v0.1&format=svg)