### WeatherDataService.cs - API Documentation

The `WeatherDataService.cs` file handles the retrieval of weather data in the application. This service interacts with the database and external weather APIs, providing the necessary data to users based on their request.

#### Authorization

Routes in this service require the user to be authorized with the **CanViewData** permission. The **[Authorize]** attribute ensures that only users who have the necessary claims can access the weather data endpoints.

The **CanViewData** policy is based on the presence of a claim for the permission **"view data"**. Only users with this claim will be able to access these endpoints, ensuring that sensitive weather data is protected and accessible only to those who have the right authorization.

```csharp
[Authorize(Policy = "CanViewData")]
public class WeatherDataService
{
    // Service methods
}
```

#### Authentication Configuration

The authentication system uses **JWT (JSON Web Tokens)** for user authentication. The following configuration sets up JWT bearer token support:

```csharp
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    options.UseSecurityTokenValidators = true;
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = false,
        ValidateAudience = false,
        ValidateLifetime = false,
        ValidateIssuerSigningKey = false,
        ValidIssuer = jwtIssuer,
        ValidAudience = jwtIssuer,
        IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwtKey))
    };

    options.Events = new JwtBearerEvents
    {
        OnAuthenticationFailed = context =>
        {
            Console.WriteLine($"Authentication failed: {context.Exception.Message}");
            return Task.CompletedTask;
        },
        OnTokenValidated = context =>
        {
            Console.WriteLine("Token validated successfully.");
            return Task.CompletedTask;
        }
    };
});
```

In the `AddJwtBearer` configuration, **JWT tokens** are validated, including issuer, audience, and signing key parameters. The token is used for securing API routes, ensuring only authenticated users can interact with the API.

#### Authorization Policies

The following authorization policies are defined to control access to different parts of the application:

- **CanViewData**: Users must have the `Permission` claim with the value `view data` to access routes that display weather data.
- **Other Policies**: Other policies such as `CanCreateData`, `CanEditData`, and `CanDeleteData` are used for other routes and actions within the system.

These policies ensure fine-grained access control based on roles and permissions assigned to users.

#### Example Usage

The `WeatherDataService` class uses the `[Authorize(Policy = "CanViewData")]` attribute to restrict access to only those with the appropriate permissions. For example, when a user with the **"view data"** permission attempts to access the weather data endpoint, they will be authenticated and authorized to proceed.

```csharp
[HttpGet("weather")]
[Authorize(Policy = "CanViewData")]
public async Task<IActionResult> GetWeatherData()
{
    // Logic to retrieve weather data
}
```

This ensures that only authorized users can access sensitive weather data, safeguarding it against unauthorized access.

---

A JWT (JSON Web Token) is typically composed of three parts: a **header**, a **payload**, and a **signature**. Here is an example of what you might see in the **JSON payload** of a JWT token used for authorization in your API:

### Example JWT Token Structure:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

- **Header**: This part usually contains the type of the token (`JWT`) and the signing algorithm (e.g., `HS256`).

---

**Payload (Claims)**: This contains the claims, which are statements about an entity (typically, the user) and additional data.

Example Payload (claims):

```json
{
  "sub": "1234567890",              // Subject (typically the user ID)
  "name": "John Doe",               // The user's name
  "role": "admin",                  // The user's role (can be used for access control)
  "Permission": "view data",       // The user's permission, could be a claim for "CanViewData"
  "iat": 1615824520,                // Issued at time (UNIX timestamp)
  "exp": 1615828120,                // Expiration time (UNIX timestamp)
  "iss": "your-issuer",            // Issuer of the token (e.g., your API or authentication service)
  "aud": "your-audience"           // Audience, typically the target system
}
```

- **sub**: The subject of the token, often used for the user's unique identifier.
- **name**: The name of the user.
- **role**: The role assigned to the user, such as "admin" or "user", for role-based access control.
- **Permission**: Custom claims for specific permissions, such as `"view data"`, used for access control.
- **iat**: Issued At (timestamp when the token was issued).
- **exp**: Expiration Time (timestamp when the token will expire).
- **iss**: Issuer of the token (to identify the source of the token).
- **aud**: Audience claim, which specifies who the token is intended for.

---

**Signature**: This part is used to verify the authenticity of the token. It is created by signing the header and payload with a secret key. The signature ensures that the token was not tampered with during transmission.

Example JWT Token (encoded):

```
<Header Base64URL>.<Payload Base64URL>.<Signature Base64URL>
```

This entire string is what you would send to the server, and the server would decode it, verify the signature, and then check the claims (like `role`, `Permission`, `exp`, etc.) to ensure the user is authorized to access the requested resources.

### Example of a Complete JWT Token:

[```
eyJhbGciOiAiSFMyNTYiLCJ0eXAiOiAiSldUIn0.eyJzdWIiOiAiMTIzNDU2Nzg5MCIsICJuYW1lIjogIkpvaG4gRG9lIiwgInJvbGUiOiAiYWRtaW4iLCAiUGVybWlzc2lvbiI6ICJ2aWV3IGRhdGEiLCAiaWF0IjogMTYxNTgyNDUyMCwgImV4cCI6IDE2MTU4MjgxMjAsICJpc3MiOiAieW91ci1pc3N1ZXIiLCAiYXVkIjogInlvdXItYXVkaWVuY2UifQ.PtN-cP3f8HofGVFwt1fHHqV1TXvhXGOV3L0v7UbOMcQ
```](https://jwt.io/#debugger-io?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI4IiwiZW1haWwiOiJjbGVtZW50Ym9iaW4yMUBnbWFpbC5jb20iLCJqdGkiOiJkMzUwNzI0MS00MjU3LTRlNTMtOTUyZi0zMTYzMDY2ZTM0ODciLCJyb2xlIjoiYWRtaW4iLCJQZXJtaXNzaW9uIjpbImNyZWF0ZSBkYXRhIiwiZWRpdCBkYXRhIiwiZGVsZXRlIGRhdGEiLCJ2aWV3IGRhdGEiLCJjYW4gaW52aXRlIiwiZWRpdCBwcm9maWxlIiwidmlldyBkYXNoYm9hcmQiXSwibmJmIjoxNzMyMDg2Njc5LCJleHAiOjE3NjM2MjI2NzksImlhdCI6MTczMjA4NjY3OSwiaXNzIjoibWV0aGVvZGF0YWxhdGl0dWRlLmNvbSIsImF1ZCI6Im1ldGhlb2RhdGFsYXRpdHVkZS5jb20ifQ.qEJkJHUEJtg0z9_grXgpXLdQ2hadhaccCm3eRdk4ytA)

In this example, the token contains the header and payload (both Base64 encoded), followed by the signature.

The server would decode the token, validate its signature, and check the `role` and `Permission` claims to determine whether the user has access to the requested data or operation.