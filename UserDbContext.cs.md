# `UserDbContext.cs` Documentation

## Overview

The **`UserDbContext.cs`** file is responsible for interacting with the database related to user data in the **Metheo API** project. It is a critical part of the data access layer that connects the application to the database using Entity Framework Core (EF Core). The `UserDbContext` class is designed to handle user-related entities, such as authentication, user profiles, roles, and permissions.

## Purpose

The **`UserDbContext`** is designed to:
- Manage user-related entities in the database.
- Perform CRUD (Create, Read, Update, Delete) operations for user data.
- Provide an abstraction layer between the database and the application logic, allowing developers to work with objects rather than SQL queries.
  
### Common Use Cases:
- Storing and retrieving user information (e.g., user profiles, login credentials).
- Managing user roles and permissions.
- Handling user authentication and authorization.

## Key Components

### 1. **Namespace Declaration**

The **`UserDbContext.cs`** file is typically part of the `Data` or `Persistence` namespace of the project.

```csharp
namespace Metheo.API.Data
{
    public class UserDbContext : DbContext
    {
        // DbContext logic for user entities goes here
    }
}
```

- **`UserDbContext`**: This is the main class that manages user-related data access and interactions with the database.

### 2. **Dependencies**

The **`UserDbContext`** depends on Entity Framework Core (EF Core), which is used for interacting with the database. It also requires any necessary configuration values (e.g., connection string) to connect to the database.

```csharp
public class UserDbContext : DbContext
{
    private readonly IConfiguration _configuration;

    public UserDbContext(DbContextOptions<UserDbContext> options, IConfiguration configuration)
        : base(options)
    {
        _configuration = configuration;
    }
}
```

- **`DbContextOptions`**: Provides configuration for the database context, including the database provider (e.g., SQL Server, PostgreSQL) and connection string.
- **`IConfiguration`**: Used to retrieve configuration values like connection strings, which are stored in `appsettings.json` or environment variables.

### 3. **DbSets**

In Entity Framework Core, **`DbSet<TEntity>`** is used to represent a collection of entities in the database. The `UserDbContext` includes one or more **`DbSet`** properties for each entity class representing user data.

For example, a `Users` table might be represented by a `User` entity, and the `UserDbContext` would include a `DbSet<User>` property.

```csharp
public DbSet<User> Users { get; set; }
```

- **`Users`**: This represents the table in the database that stores user data, and it allows operations like querying, adding, updating, and deleting users.

### 4. **Constructor and Configuration**

The constructor of the **`UserDbContext`** class is responsible for setting up the database connection using **`DbContextOptions`** and any other necessary configuration values.

```csharp
public UserDbContext(DbContextOptions<UserDbContext> options, IConfiguration configuration)
    : base(options)
{
    _configuration = configuration;
}
```

- **`DbContextOptions`**: Specifies the database provider and connection settings.
- **`IConfiguration`**: This is used to retrieve the necessary settings (e.g., database connection string).

### 5. **OnModelCreating Method**

The **`OnModelCreating`** method allows for further configuration of the models. It is used for setting up database schemas, relationships, indexes, and other constraints.

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<User>()
        .HasKey(u => u.Id); // Example: Define the primary key for the 'User' entity
}
```

- **`ModelBuilder`**: Used to define entity configurations such as primary keys, relationships, and indexes.

### 6. **Example of `UserDbContext.cs`**

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;

namespace Metheo.API.Data
{
    public class UserDbContext : DbContext
    {
        private readonly IConfiguration _configuration;

        public UserDbContext(DbContextOptions<UserDbContext> options, IConfiguration configuration)
            : base(options)
        {
            _configuration = configuration;
        }

        public DbSet<User> Users { get; set; }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            base.OnModelCreating(modelBuilder);
            modelBuilder.Entity<User>().HasKey(u => u.Id);
        }
    }
}
```

---

# `WeatherDbContext.cs` Documentation

## Overview

The **`WeatherDbContext.cs`** file is responsible for interacting with the database related to weather data in the **Metheo API** project. It is another essential part of the data access layer that manages the weather-related entities and provides access to weather information such as weather forecasts, current weather conditions, and historical weather data.

## Purpose

The **`WeatherDbContext`** is designed to:
- Manage weather-related data in the database.
- Handle CRUD operations for weather data, such as temperature, humidity, and wind speed.
- Provide a structured way to interact with weather data stored in the database.

### Common Use Cases:
- Storing and retrieving weather data for specific locations.
- Storing historical weather data for later analysis.
- Managing weather forecasts and conditions over time.

## Key Components

### 1. **Namespace Declaration**

The **`WeatherDbContext.cs`** file is typically part of the `Data` or `Persistence` namespace of the project.

```csharp
namespace Metheo.API.Data
{
    public class WeatherDbContext : DbContext
    {
        // DbContext logic for weather-related entities goes here
    }
}
```

- **`WeatherDbContext`**: This is the main class that manages weather-related data access and interactions with the database.

### 2. **Dependencies**

The **`WeatherDbContext`** depends on Entity Framework Core (EF Core), just like `UserDbContext`. It requires configuration values (e.g., connection string) to connect to the database.

```csharp
public class WeatherDbContext : DbContext
{
    private readonly IConfiguration _configuration;

    public WeatherDbContext(DbContextOptions<WeatherDbContext> options, IConfiguration configuration)
        : base(options)
    {
        _configuration = configuration;
    }
}
```

- **`DbContextOptions`**: Provides configuration for the database context, including the database provider (e.g., SQL Server, PostgreSQL) and connection string.
- **`IConfiguration`**: Used to retrieve configuration values like connection strings, which are stored in `appsettings.json` or environment variables.

### 3. **DbSets**

In Entity Framework Core, **`DbSet<TEntity>`** is used to represent a collection of entities in the database. The `WeatherDbContext` includes **`DbSet`** properties for entities related to weather data.

For example, a `WeatherData` table might be represented by a `Weather` entity, and the `WeatherDbContext` would include a `DbSet<Weather>` property.

```csharp
public DbSet<Weather> WeatherData { get; set; }
```

- **`WeatherData`**: Represents the table that stores weather information such as temperature, humidity, and wind speed.

### 4. **Constructor and Configuration**

The constructor of the **`WeatherDbContext`** class is responsible for setting up the database connection using **`DbContextOptions`** and any other necessary configuration values.

```csharp
public WeatherDbContext(DbContextOptions<WeatherDbContext> options, IConfiguration configuration)
    : base(options)
{
    _configuration = configuration;
}
```

- **`DbContextOptions`**: Specifies the database provider and connection settings.
- **`IConfiguration`**: This is used to retrieve the necessary settings (e.g., database connection string).

### 5. **OnModelCreating Method**

The **`OnModelCreating`** method allows further configuration of the models, including setting up relationships, indexes, and database constraints.

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Weather>()
        .HasKey(w => w.Id); // Example: Define the primary key for the 'Weather' entity
}
```

- **`ModelBuilder`**: Used to define entity configurations such as primary keys, relationships, and indexes.

### 6. **Example of `WeatherDbContext.cs`**

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;

namespace Metheo.API.Data
{
    public class WeatherDbContext : DbContext
    {
        private readonly IConfiguration _configuration;

        public WeatherDbContext(DbContextOptions<WeatherDbContext> options, IConfiguration configuration)
            : base(options)
        {
            _configuration = configuration;
        }

        public DbSet<Weather> WeatherData { get; set; }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            base.OnModelCreating(modelBuilder);
            modelBuilder.Entity<Weather>().HasKey(w => w.Id);
        }
    }
}
```

---

## Conclusion

The **`UserDbContext`** and **`WeatherDbContext`** classes are key components in the **Metheo API** project that manage the interaction between the application and the database. These classes use Entity Framework Core to define database schemas, manage user data, and store weather-related information. They provide an abstraction layer over the database and enable efficient data management for user authentication and weather data retrieval.