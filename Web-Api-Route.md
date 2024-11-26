### **AuthController - Authentication Routes**

#### **POST /api/auth/login**

- **Description**: Authenticates the user based on email and password, and returns a JWT token for authenticated access.
- **Method**: `POST`
- **Request Body**: 
    ```json
    {
      "email": "user@example.com",
      "password": "password123"
    }
    ```
  - `email` (string): User's email.
  - `password` (string): User's password.

- **Response**:
    - **200 OK**:
    ```json
    {
      "token": "eyJhbGciOiAiSFMyNTYiLCJ0eXAiOiAiSldUIn0.eyJzdWIiOiAiMTIzNDU2Nzg5MCIsICJuYW1lIjogIkpvaG4gRG9lIiwgInJvbGUiOiAiYWRtaW4iLCAiUGVybWlzc2lvbiI6ICJ2aWV3IGRhdGEiLCAiaWF0IjogMTYxNTgyNDUyMCwgImV4cCI6IDE2MTU4MjgxMjAsICJpc3MiOiAieW91ci1pc3N1ZXIiLCAiYXVkIjogInlvdXItYXVkaWVuY2UifQ",
      "expiration": "2025-11-26T00:00:00Z"
    }
    ```
    - **401 Unauthorized**:
    ```json
    {
      "message": "Invalid credentials."
    }
    ```
    - **400 Bad Request**:
    ```json
    {
      "message": "Invalid login request."
    }
    ```

- **Functionality**:
  - Validates user credentials (email and password).
  - Retrieves user roles and permissions from the database.
  - If credentials are valid, a JWT token is created and returned.
  - The JWT token includes user `id`, `email`, roles, and permissions.
  - The token expires in one year.

- **Model**:
  - **LoginRequest**: Contains `email` and `password` fields.
  - **UserLoginResult**: Contains user information, roles, and permissions.

---

### **WeatherController - Weather Data Routes**

#### **GET /api/categoriestypes**

- **Description**: Retrieves a list of category types (column names) from the `WeatherDatas` table in the database.
- **Method**: `GET`
- **Authorization**: Requires `CanViewData` permission.
  
- **Response**:
    - **200 OK**:
    ```json
    [
      "Temperature",
      "Humidity",
      "Pressure"
    ]
    ```
    - **403 Forbidden**: If the user does not have the required permission.

- **Functionality**:
  - Connects to the PostgreSQL database.
  - Retrieves column names from the `WeatherDatas` table, excluding certain columns (`Id`, `WeatherStationId`, `Timestamp`).

- **Model**:
  - No specific model is used here, but the return type is a list of `string` representing column names.

---

#### **GET /api/city**

- **Description**: Retrieves the list of cities and departments from the database.
- **Method**: `GET`
- **Authorization**: Requires `CanViewData` permission.
  
- **Response**:
    - **200 OK**:
    ```json
    [
      {"cityName": "Paris", "department": "Île-de-France"},
      {"cityName": "Lyon", "department": "Auvergne-Rhône-Alpes"}
    ]
    ```

- **Functionality**:
  - Retrieves a list of cities and departments from the database (`WeatherDatas` table).
  - Returns a combined list of city and department data.

- **Model**:
  - **City**: Represents cities.
  - **Departement**: Represents departments.

---

#### **GET /api/{dateRange}/{city?}/{category?}**

- **Description**: Retrieves weather data for a given date range, optionally filtered by city and category.
- **Method**: `GET`
- **Parameters**:
  - `dateRange` (string): A date range in the format `YYYY-MM-DD to YYYY-MM-DD`.
  - `city` (optional, string): The city or department for which weather data is retrieved.
  - `category` (optional, string): The specific weather category (e.g., `Temperature`, `Humidity`).

- **Response**:
    - **200 OK**: A list of `WeatherData` objects (sample response format):
    ```json
    [
      {
        "timestamp": "2024-11-25T12:00:00Z",
        "temperature": 15.5,
        "humidity": 80,
        "pressure": 1012
      }
    ]
    ```
    - **400 Bad Request**: Invalid date range format.
    - **404 Not Found**: No data found for the specified city or date range.

- **Functionality**:
  - Accepts a date range and optional city and category.
  - Parses the date range and filters the weather data.
  - If the city is "France", retrieves the closest weather stations for each department.
  - If a city is provided, retrieves the weather data for that city.
  - If a category is provided, it filters the data by that category.

- **Model**:
  - **WeatherData**: Represents the weather data for a specific city or station.
  - **DateUtils**: Used for date range parsing and validation.

---

### General Notes:

- **Authorization**:
  - Routes such as `GetCategoryTypes`, `GetCities`, and `GetWeatherData` require the user to have the `CanViewData` permission. This is checked using the `[Authorize]` attribute and can be part of role-based access control in your authentication mechanism.

- **Database**:
  - Both controllers interact with a PostgreSQL database using Dapper and Entity Framework (`WeatherDbContext`).
  - Data is fetched dynamically based on the provided parameters (e.g., `dateRange`, `city`, and `category`).

- **Logging**:
  - The `AuthController` logs successful login attempts using `ILogger` for tracking user login activities.