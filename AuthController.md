# `AuthController.cs` Documentation

## Overview

The **`AuthController.cs`** file is a part of the **Metheo API** project and is responsible for handling authentication-related functionality. This controller manages user authentication, including login and token generation, and ensures that users can securely access the protected parts of the API. It provides endpoints for logging in and validating user credentials.

## Purpose

The **`AuthController`** is designed to:
- Handle user authentication by validating login credentials.
- Issue authentication tokens (e.g., JWT tokens) upon successful login.
- Protect sensitive endpoints by ensuring users have valid authentication tokens.
- Provide a central place to manage user-related authentication logic.

### Common Use Cases:
- Logging in users.
- Returning JWT or other authentication tokens.
- Verifying token validity for protected endpoints.

## Key Components

### 1. **Namespace Declaration**

The **`AuthController.cs`** is usually placed under the `Controllers` namespace of the project and inherits from **`ControllerBase`**, which provides the basic structure for all API controllers in ASP.NET Core.

```csharp
namespace Metheo.API.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class AuthController : ControllerBase
    {
        // Controller logic goes here
    }
}
```

- **`Route`**: The controller's route is defined by the `Route` attribute. In this case, the controller responds to routes starting with `api/auth`.
- **`ApiController`**: The `ApiController` attribute automatically enables features like model validation and request routing.

### 2. **Dependencies**

The **`AuthController`** may require various services to handle authentication and validation. These services are typically injected into the controller through Dependency Injection (DI). Common services include:
- **UserManager**: A service for managing users and user-related tasks like registration and validation.
- **SignInManager**: A service for managing user login and validating credentials.
- **JwtTokenService**: A custom service for generating and validating JSON Web Tokens (JWT).

```csharp
private readonly UserManager<ApplicationUser> _userManager;
private readonly SignInManager<ApplicationUser> _signInManager;
private readonly IJwtTokenService _jwtTokenService;
```

These services are injected through the controller’s constructor.

### 3. **Login Method**

The **login** method is responsible for authenticating users. It receives user credentials (e.g., email and password), validates them, and generates a JWT token if the credentials are correct.

```csharp
[HttpPost("login")]
public async Task<IActionResult> Login([FromBody] LoginRequest model)
{
    var user = await _userManager.FindByEmailAsync(model.Email);
    if (user == null || !await _userManager.CheckPasswordAsync(user, model.Password))
    {
        return Unauthorized("Invalid login attempt");
    }

    var token = _jwtTokenService.GenerateToken(user);
    return Ok(new { Token = token });
}
```

- **Input**: The method accepts a **`LoginRequest`** model, which typically contains the email and password provided by the user.
- **Validation**: The method uses **`UserManager`** to check if the user exists and if the password is correct.
- **JWT Token**: If the credentials are valid, it generates a JWT token using the **`JwtTokenService`**.
- **Response**: If authentication is successful, it returns an HTTP 200 OK response with the generated token. Otherwise, it returns a 401 Unauthorized response.

### 4. **Register Method**

The **register** method is responsible for handling user registration. It takes the user’s details, validates the data, and creates a new user account in the system.

```csharp
[HttpPost("register")]
public async Task<IActionResult> Register([FromBody] RegisterRequest model)
{
    var user = new ApplicationUser
    {
        UserName = model.Email,
        Email = model.Email
    };

    var result = await _userManager.CreateAsync(user, model.Password);
    if (!result.Succeeded)
    {
        return BadRequest(result.Errors);
    }

    var token = _jwtTokenService.GenerateToken(user);
    return Ok(new { Token = token });
}
```

- **Input**: The method accepts a **`RegisterRequest`** model, which contains the user’s email, password, and other required information.
- **User Creation**: The **`UserManager.CreateAsync`** method is used to create the user in the database.
- **JWT Token**: After successful registration, it generates a JWT token for the new user.
- **Response**: The method returns an HTTP 200 OK response with the generated token if the registration is successful. If there is an error (e.g., a weak password or duplicate email), it returns a 400 Bad Request response.

### 5. **JWT Token Service**

The **`JwtTokenService`** is a custom service responsible for generating and validating JWT tokens. This service typically uses the **`System.IdentityModel.Tokens.Jwt`** library to issue tokens and verify their integrity.

```csharp
public class JwtTokenService : IJwtTokenService
{
    private readonly string _secretKey;

    public JwtTokenService(string secretKey)
    {
        _secretKey = secretKey;
    }

    public string GenerateToken(ApplicationUser user)
    {
        var claims = new[] {
            new Claim(ClaimTypes.Name, user.UserName),
            new Claim(ClaimTypes.NameIdentifier, user.Id.ToString())
        };

        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_secretKey));
        var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var token = new JwtSecurityToken(
            expires: DateTime.Now.AddHours(1),
            claims: claims,
            signingCredentials: creds
        );

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

### 6. **Protecting Routes with Authorization**

In addition to login and registration functionality, the **`AuthController`** ensures that other parts of the application require a valid JWT token for access. The **`[Authorize]`** attribute is used on controllers or actions to enforce authentication.

```csharp
[Authorize]
[HttpGet("protected-resource")]
public IActionResult GetProtectedResource()
{
    return Ok("This is a protected resource.");
}
```

### 7. **Error Handling**

The **`AuthController`** handles errors by returning appropriate HTTP status codes:
- **400 Bad Request**: For invalid data or registration errors.
- **401 Unauthorized**: For failed login attempts or invalid tokens.
- **500 Internal Server Error**: For unexpected server errors.

## Example of `AuthController.cs`

Here’s an example of a typical **`AuthController.cs`** implementation:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Identity;
using System.Threading.Tasks;
using Metheo.API.Models;
using Metheo.API.Services;

namespace Metheo.API.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class AuthController : ControllerBase
    {
        private readonly UserManager<ApplicationUser> _userManager;
        private readonly SignInManager<ApplicationUser> _signInManager;
        private readonly IJwtTokenService _jwtTokenService;

        public AuthController(UserManager<ApplicationUser> userManager, SignInManager<ApplicationUser> signInManager, IJwtTokenService jwtTokenService)
        {
            _userManager = userManager;
            _signInManager = signInManager;
            _jwtTokenService = jwtTokenService;
        }

        [HttpPost("login")]
        public async Task<IActionResult> Login([FromBody] LoginRequest model)
        {
            var user = await _userManager.FindByEmailAsync(model.Email);
            if (user == null || !await _userManager.CheckPasswordAsync(user, model.Password))
            {
                return Unauthorized("Invalid login attempt");
            }

            var token = _jwtTokenService.GenerateToken(user);
            return Ok(new { Token = token });
        }

        [HttpPost("register")]
        public async Task<IActionResult> Register([FromBody] RegisterRequest model)
        {
            var user = new ApplicationUser
            {
                UserName = model.Email,
                Email = model.Email
            };

            var result = await _userManager.CreateAsync(user, model.Password);
            if (!result.Succeeded)
            {
                return BadRequest(result.Errors);
            }

            var token = _jwtTokenService.GenerateToken(user);
            return Ok(new { Token = token });
        }
    }
}
```

## Conclusion

The **`AuthController.cs`** file is central to handling authentication in the **Metheo API** project. It provides endpoints for user registration, login, and the generation of JWT tokens. By leveraging **UserManager**, **SignInManager**, and a **JWT token service**, the controller ensures secure and efficient authentication for users, allowing access to protected resources in the API. Proper error handling and response messages ensure that users are informed about the status of their authentication attempts.