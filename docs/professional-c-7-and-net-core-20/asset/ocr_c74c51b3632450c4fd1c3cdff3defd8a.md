Dependency injection (DI) allows injection dependencies from the outside of a class, thus the class where the dependency is injected only needs to know about a contract (usually a C# interface). The class can be independent of the creation of its objects.

Dependency injection allows for easier unit tests. With the unit test, only a specific class needs testing, and the dependencies needed can be replaced by a special mock class that contains test data.

You can also use different implementations to differentiate between production mode and development mode. For example, in production you might need to access an SAP server, or you might need to authenticate with a specific active directory that is not accessible for all developers. During development, during every debug session you don’t want to wait to have a successful authentication, and you don’t need the SAP server to develop the user interface. Here you can have—for the same contract—different implementations where authentication is simulated, and you can work with test data instead of accessing the SAP server.

You can also use different implementations with different platforms. You can, for example, create a .NET Standard library where all the common functionality is implemented for UWP, WPF, and Xamarin applications, and you can redirect to platform-specific code as needed.

Dependency injection also enables you to replace standard functionality with custom features. ASP.NET Core and Entity Framework Core is heavily based on dependency injection. These technologies use hundreds of contracts—for example, to find a controller, to map a HTTP request to a controller, to convert data received to a parameter, to map a database table to an entity type, and so on. You easily can replace the custom functionality by using a different implementation.

DI is the core pattern of agile software development and continuous software delivery practices.

A dependency injection container is not required with dependency injection, but it helps for managing the dependencies. As soon as you have a growing list of services managed by the dependency injection container, you can see its advantages. ASP.NET Core and Entity Framework Core use Microsoft.Extensions.DependencyInjection as a container to manage all the dependencies to manage hundreds of services.

Although dependency injection and dependency injection containers increase the complexity in very small applications, as soon as your application grows larger and needs more services, dependency injection reduces the complexity and fosters implementations that are not tightly bound.

This chapter starts with a small application that doesn’t use dependency injection; in subsequent examples it turns into an application that does use dependency injection and uses a dependency injection container. This chapter also covers lifetime management and configuration of services. In the last sections of this chapter you see how you can use dependency injection to cover platform-specific services with WPF, UWP, and Xamarin. Finally, the chapter discusses integrating third-party containers with Microsoft.Extensions.DependencyInjection.

# Using a Service Without Dependency Injection

Let’s start an example without using dependency injection; later we’ll change it to use dependency injection. The service implementation that is used is defined in the class GreetingService. This class defines the method Greet that returns a string (code file NoDI/GreetingService.cs):

```
public class GreetingService
{
    public string Greet(string name) => $"Hello, {name}";
}
```

The class HomeController makes use of this service. In the Hello method, the GreetingService is instantiated, and the Greet method is invoked (code file NoDI/HomeController.cs):

```
public class HomeController
{
    public string Hello(string name)
```