# `Program.cs` Documentation

## Overview

The **`Program.cs`** file is the entry point of the **Metheo API** project. This file contains the main configuration and setup logic required to initialize and run the application. It sets up the necessary services, middleware, and dependencies to ensure that the API functions properly and is ready to handle incoming requests.

## Purpose

The primary purpose of the **`Program.cs`** file is to:
- Configure the application’s services and middleware.
- Set up any dependency injection (DI) containers that the application relies on.
- Define the HTTP request pipeline and specify how the application will respond to requests.
- Set up logging, error handling, and other necessary configurations for a smooth application lifecycle.

## Key Components

### 1. **Namespace Declaration**
   - The `Program.cs` file typically resides in the root of the project and is part of the project’s main namespace, ensuring it’s part of the application’s broader architecture.

### 2. **Static Main Method**
   - The `Main` method is the entry point when the application starts. In .NET Core, it’s the method that initializes and runs the application.
   
   ```csharp
   public static void Main(string[] args)
   {
       CreateHostBuilder(args).Build().Run();
   }
   ```

   This method calls `CreateHostBuilder`, which configures and starts the application’s host. The `Run()` method is responsible for starting the web server.

### 3. **CreateHostBuilder Method**
   - The **`CreateHostBuilder`** method is used to configure the application's web host. It sets up all necessary configurations for running the application, including setting up the web server and services.

   Example:
   
   ```csharp
   public static IHostBuilder CreateHostBuilder(string[] args) =>
       Host.CreateDefaultBuilder(args)
           .ConfigureWebHostDefaults(webBuilder =>
           {
               webBuilder.UseStartup<Startup>();
           });
   ```

   - **`Host.CreateDefaultBuilder`**: This method sets up the default configuration for the application, such as reading from `appsettings.json`, environment variables, and more.
   - **`ConfigureWebHostDefaults`**: This method configures the web host to use default settings for a web application, including specifying the startup class (`Startup.cs`) for configuring services and the HTTP pipeline.
   
### 4. **Dependency Injection Setup**
   - Dependency Injection (DI) is used in the **`Program.cs`** to register services that will be injected into controllers, services, and other components of the application. Common services like database contexts, logging, or custom services are set up here.

   Example:
   
   ```csharp
   public static IHostBuilder CreateHostBuilder(string[] args) =>
       Host.CreateDefaultBuilder(args)
           .ConfigureWebHostDefaults(webBuilder =>
           {
               webBuilder.ConfigureServices(services =>
               {
                   services.AddTransient<IMyService, MyService>(); // Register custom services
               });
           });
   ```

   In this example, `IMyService` is registered as a transient service, meaning a new instance of `MyService` will be created each time it is needed.

### 5. **Middleware Configuration**
   - Middleware is configured in the **`Program.cs`** file to handle requests and responses in the HTTP request pipeline. This includes middleware for error handling, logging, authentication, authorization, and routing.

   Example:
   
   ```csharp
   webBuilder.Configure(app =>
   {
       app.UseRouting();
       app.UseEndpoints(endpoints =>
       {
           endpoints.MapControllers(); // Maps the controllers to handle incoming requests
       });
   });
   ```

   - **`app.UseRouting()`**: This middleware is used to define the routing behavior for incoming HTTP requests.
   - **`app.UseEndpoints()`**: This is used to map the application's endpoints (i.e., controllers) to the correct routes.

### 6. **Logging Configuration**
   - Logging can be set up within the **`Program.cs`** file to capture application logs. This is important for monitoring, debugging, and error tracking.

   Example:
   
   ```csharp
   public static IHostBuilder CreateHostBuilder(string[] args) =>
       Host.CreateDefaultBuilder(args)
           .ConfigureLogging(logging =>
           {
               logging.ClearProviders();  // Clears default log providers
               logging.AddConsole();      // Adds console logging
           });
   ```

### 7. **Environment Configuration**
   - The **`Program.cs`** file can access configuration settings from various sources, such as `appsettings.json`, environment variables, or command-line arguments. It uses these settings to set up the application environment, including connection strings, API keys, and more.

   Example:
   
   ```csharp
   public static IHostBuilder CreateHostBuilder(string[] args) =>
       Host.CreateDefaultBuilder(args)
           .ConfigureAppConfiguration((context, config) =>
           {
               var env = context.HostingEnvironment;
               config.AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
                     .AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true)
                     .AddEnvironmentVariables();
           });
   ```

   This example configures the application to use environment-specific settings from `appsettings.Development.json`, `appsettings.Production.json`, and environment variables.

### 8. **Error Handling**
   - In **`Program.cs`**, error handling middleware can be set up to catch any unhandled exceptions that occur during request processing. This ensures that the application responds appropriately to errors.

   Example:
   
   ```csharp
   webBuilder.Configure(app =>
   {
       app.UseExceptionHandler("/Home/Error"); // Redirects to a general error page
   });
   ```

   This middleware ensures that if an exception occurs, the user is redirected to a generic error page.

### 9. **Running the Application**
   - The application is built and run using the following line of code in the `Main` method:

   ```csharp
   CreateHostBuilder(args).Build().Run();
   ```

   This starts the web server and listens for incoming HTTP requests.

## Example of `Program.cs`

Here is an example of a typical **`Program.cs`** file:

```csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

namespace Metheo.API
{
    public class Program
    {
        public static void Main(string[] args)
        {
            CreateHostBuilder(args).Build().Run();
        }

        public static IHostBuilder CreateHostBuilder(string[] args) =>
            Host.CreateDefaultBuilder(args)
                .ConfigureLogging(logging =>
                {
                    logging.ClearProviders();
                    logging.AddConsole();
                })
                .ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder.UseStartup<Startup>();
                });
    }
}
```

## Conclusion

The **`Program.cs`** file is crucial for the initialization and configuration of a .NET-based API project. It is responsible for setting up the host, configuring services, and defining the request pipeline. This file serves as the starting point for running the application and ensuring that it is ready to handle incoming requests efficiently and securely. Proper configuration in **`Program.cs`** ensures that the application is set up with all necessary services, middleware, and configurations required for optimal operation.