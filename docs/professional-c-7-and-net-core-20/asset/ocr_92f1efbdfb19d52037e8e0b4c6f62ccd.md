scope for logging. The members from the ILogger interface are really all that's needed for logging. The Log method just has many parameters that need to be filled. To make logging easier, extension methods for the ILogger interface are defined in the LoggerExtensions class. You will see extension methods such as LogDebug, LogTrace, LogInformation, LogWarning, LogError, LogCritical, and BeginScope with several overloads and easier-to-use parameters.

Let's make use of dependency injection and inject the ILogger interface using the contained class SampleController as a generic parameter. The generic parameter defines the category of the logger. With the generic parameter, the category is made of the class name, including the namespace (code file LoggingSample/SampleController.cs):

```
class SampleController
{
    private readonly ILogger<SampleController> _logger;

    public SampleController(ILogger<SampleController> logger)
    {
        _logger = logger;
    }
    // ...
}
```

In the section “Filtering” you can read how the category name can be used to filter the logs.

> NOTE Dependency injection is discussed in detail in Chapter 20, “Dependency Injection.”

The logging samples make use of the following dependencies and namespaces:

+   Dependencies
+   Microsoft.Extensions.DependencyInjection
+   Microsoft.Extensions.Logging
+   Microsoft.Extensions.Logging.Configuration
+   Microsoft.Extensions.Logging.Console
+   Microsoft.Extensions.Logging.Debug
+   Microsoft.Extensions.Logging.EventSource
+   Microsoft.Extensions.Logging.Filter

+   Namespaces
+   Microsoft.Extensions.DependencyInjection
+   Microsoft.Extensions.Logging
+   Microsoft.Extensions.Logging.Console
+   System
+   System.Net.Http
+   System.Threading.Tasks