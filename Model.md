# Model Documentation

## Overview

The **Model** layer in the **Metheo API** project defines the structure of the data used throughout the application. Models represent the core entities in the system, encapsulating data and the business logic needed to interact with that data. These models are often mapped to database tables using Entity Framework Core, which allows for CRUD (Create, Read, Update, Delete) operations on the data.

In the **Metheo API**, models are used to represent entities such as users, weather data, and related data structures. Each model typically corresponds to a table in the database, with properties that map to columns in those tables.

---

## Common Practices

### Naming Conventions
- **Singular Form**: Each model represents a single instance of the data, so models are named in the singular (e.g., `User`, `Weather`, `WeatherData`).
- **Pascal Case**: Models follow the Pascal case convention, where each word in the name begins with a capital letter (e.g., `WeatherData`, `User`).

### Entity Framework Core Mapping
- Each model is often associated with a `DbSet<TEntity>` in the `DbContext` class, representing the collection of entities in the database.
- The properties of the model typically correspond to columns in the database, and Entity Framework Core automatically handles the mapping between the two.

---

## Examples of Models

### 1. **User Model**

The `User` model represents a user in the system, typically storing authentication information (such as email and password) and other profile data.

#### Properties:
- **Id** (Guid): The unique identifier for the user.
- **Email** (string): The user's email address.
- **PasswordHash** (string): The hash of the user's password.
- **FirstName** (string): The user's first name.
- **LastName** (string): The user's last name.
- **CreatedAt** (DateTime): The date when the user was created.
- **UpdatedAt** (DateTime): The date when the user was last updated.

#### Example:

```csharp
public class User
{
    public Guid Id { get; set; }
    public string Email { get; set; }
    public string PasswordHash { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }
}
```

### 2. **Weather Model**

The `Weather` model represents the weather data for a specific location, such as temperature, humidity, and wind speed.

#### Properties:
- **Id** (Guid): The unique identifier for the weather data record.
- **LocationId** (Guid): The identifier for the location where the weather data was recorded.
- **Temperature** (double): The temperature in degrees Celsius.
- **Humidity** (double): The humidity percentage.
- **WindSpeed** (double): The wind speed in meters per second.
- **Timestamp** (DateTime): The date and time the weather data was recorded.

#### Example:

```csharp
public class Weather
{
    public Guid Id { get; set; }
    public Guid LocationId { get; set; }
    public double Temperature { get; set; }
    public double Humidity { get; set; }
    public double WindSpeed { get; set; }
    public DateTime Timestamp { get; set; }
}
```

### 3. **WeatherLocation Model**

The `WeatherLocation` model represents a specific location where weather data is collected. It contains location details such as latitude, longitude, and name.

#### Properties:
- **Id** (Guid): The unique identifier for the location.
- **Name** (string): The name of the location (e.g., city or area).
- **Latitude** (double): The latitude of the location.
- **Longitude** (double): The longitude of the location.

#### Example:

```csharp
public class WeatherLocation
{
    public Guid Id { get; set; }
    public string Name { get; set; }
    public double Latitude { get; set; }
    public double Longitude { get; set; }
}
```

### 4. **UserProfile Model**

The `UserProfile` model represents the extended profile data for a user. This can include preferences, settings, and other personal information not directly related to authentication.

#### Properties:
- **Id** (Guid): The unique identifier for the profile.
- **UserId** (Guid): The identifier of the user this profile belongs to.
- **LanguagePreference** (string): The user's preferred language.
- **Timezone** (string): The user's time zone.
- **ThemePreference** (string): The user's theme preference (e.g., dark mode, light mode).

#### Example:

```csharp
public class UserProfile
{
    public Guid Id { get; set; }
    public Guid UserId { get; set; }
    public string LanguagePreference { get; set; }
    public string Timezone { get; set; }
    public string ThemePreference { get; set; }
}
```

---

## Relationships Between Models

### One-to-Many Relationship

In the **Metheo API**, there is a **one-to-many** relationship between the `User` and `UserProfile` models. Each user can have one profile, but a profile belongs to only one user. This relationship is represented by the `UserId` property in the `UserProfile` model, which refers to the `Id` of the `User` model.

Example:

```csharp
public class User
{
    public Guid Id { get; set; }
    public string Email { get; set; }
    public string PasswordHash { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }

    // One-to-many relationship with UserProfile
    public virtual ICollection<UserProfile> Profiles { get; set; }
}
```

### Many-to-One Relationship

The **Weather** model has a **many-to-one** relationship with the **WeatherLocation** model. Each weather record belongs to a specific weather location, but a location can have multiple weather records over time. This relationship is represented by the `LocationId` property in the `Weather` model, which refers to the `Id` of the `WeatherLocation` model.

Example:

```csharp
public class Weather
{
    public Guid Id { get; set; }
    public Guid LocationId { get; set; } // Foreign key to WeatherLocation
    public double Temperature { get; set; }
    public double Humidity { get; set; }
    public double WindSpeed { get; set; }
    public DateTime Timestamp { get; set; }

    // Many-to-one relationship with WeatherLocation
    public virtual WeatherLocation Location { get; set; }
}
```

---

## Conclusion

The **Model** layer in the **Metheo API** project serves as the foundation for representing the data that is manipulated and stored by the application. Models define the structure of the data, its properties, and the relationships between entities. These models interact with the database through **Entity Framework Core** and allow the API to perform CRUD operations on various types of data, including user information and weather data. Properly defining and organizing these models is crucial for maintaining a clear and efficient application architecture.