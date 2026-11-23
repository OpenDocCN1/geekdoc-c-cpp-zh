The following code snippet defines a filter for the ConsoleLoggerProvider and the category name LoggingSample to filter only errors with the log level Error and higher (code file LoggingSample/Program.cs):

```
static void RegisterServices()
{
    var services = new ServiceCollection();
    services.AddLogging(builder =>
    {
        builder.AddEventSourceLogger();
        builder.AddConsole();
    }
    #if DEBUG
        builder.AddDebug();
    #endif
    builder.AddFilter<ConsoleLoggerProvider>("LoggingSample", LogLevel.Error);
    //...
}
```

Instead of just specifying the name of the category and the LogLevel, you can also pass a delegate with category and LogLevel parameters. The following code snippet returns a filter value true if the category name includes SampleController, and the received LogLevel is at least Information. For all other categories, the filter returns true if the LogLevel has at least the value Error:

```
builder.AddFilter<ConsoleLoggerProvider>((category, LogLevel) =>
{
    if (category.Contains("SampleController") &&
        LogLevel >= LogLevel.Information) return true;
    else if (LogLevel >= LogLevel.Error) return true;
    else return false;
});
```

# Configure Logging

Filtering can also be defined by using a configuration file.

With .NET Core, you can use providers for configuration files, such as reading configuration from JSON or XML files, environment variables, or command-line arguments. You just need to create a ConfigurationBuilder from the NuGet package Microsoft.Extensions.Configuration and add an add provider to this builder. To add the JSON provider, you need to invoke the extension method AddJsonFile. The Build method of the builder returns an object that implements IConfiguration. You can use this interface to access configured values with any of the configured providers. With the sample code, the section LoggingConfigurationSample/Program.cs)

```
var configurationBuilder = new ConfigurationBuilder();
configurationBuilder.AddJsonFile("appsettings.json");
IConfiguration configuration = configurationBuilder.Build();
RegisterServices(configuration);
```

The configuration file of the sample application configures different configuration values based on providers and categories. For the Debug provider, the LogLevel is set to Information. With this, for all categories, Information and up is logged to the Output window of Visual Studio. With the Console provider, the LogLevel differs based on categories. Below the configuration of the Console provider, the default configuration for all other providers is defined with specific log levels based on categories (configuration file LoggingConfigurationSample/appsettings.json):

```
{
    "Logging": {
        "Debug": {
            "LogLevel": "Information"
        }
    },
}
```