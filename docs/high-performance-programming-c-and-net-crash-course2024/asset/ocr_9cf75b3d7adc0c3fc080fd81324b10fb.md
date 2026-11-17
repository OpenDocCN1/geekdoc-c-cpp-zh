```
'''csharp
// Example of service registration in ASP.NET Core using Consul
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllers();
    services.AddConsul(Configuration); // Add Consul service registration
    services.AddHttpClient(); // Add HTTP client for inter-service communication
}
'''
```

2. API Gateway: Implement an API Gateway to provide a single entry point for clients and route requests to appropriate microservices based on routing rules or policies.

```
'''csharp
// Example of API Gateway using ASP.NET Core and Ocelot
public void ConfigureServices(IServiceCollection services)
```