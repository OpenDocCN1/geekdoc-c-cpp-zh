# Namespaces

+   - System
+   - Microsoft.Extensions.Configuration
+   - Microsoft.Extensions.DependencyInjection
+   - Microsoft.Extensions.Options

The sample code is based on the sample from the previous section, but now options are extended with configuration. No change needs to be done with the GreetingService class; it’s still initialized using the IOptions interface. What’s changed is the AddGreetingService extension method, which makes it easier to use the service. The second parameter of this method is now of type IConfiguration to receive configuration values. The config parameter is used for passing it to the Configure extension method named GreetingServiceOptions, which is different one from the one used previously; this one is defined in the NuGet package Microsoft.Extensions.Options. ConfigurationExtensions (code file DIWithConfiguration/GreetingServiceExtensions.cs):

```
public static class GreetingServiceExtensions
{
    public static IServiceCollection AddGreetingService(
        this IServiceCollection collection, IConfiguration config)
    {
        if (collection == null)
            throw new ArgumentNullException(nameof(collection));
        if (config == null) throw new ArgumentNullException(nameof(config));
        collection.Configure<GreetingServiceOptions>(config);
        return collection.AddTransient<IGreetingService, GreetingService>();
    }
}
```

Configuration can be read from environmental variables, program arguments, and from files with different formats such as XML, INI, and JSON files. Here, the provider to read JSON configuration is used for adding the NuGet packages Microsoft.Extensions.Configuration and Microsoft.Extensions.Json. In the method DefineConfiguration, first a ConfigurationBuilder is created, and then fluent API is used to configure the base path for the directory where the JSON file can be read and to configure the JSON file itself. The file appsettings.json is used to read the configuration. After the setup of the ConfigurationBuilder, invoking the Build method returns an object that implements IConfiguration where the configuration values can be accessed (code file DIWithConfiguration/Program.cs):

```
static void DefineConfiguration()
{
    IConfigurationBuilder configBuilder = new ConfigurationBuilder()
        .SetBasePath(Directory.GetCurrentDirectory())
        .AddJsonFile("appsettings.json");
    Configuration = configBuilder.Build();
}

public static IConfiguration Configuration { get; set; }
```

The configuration file specifies the From settings for the GreetingService configuration (configuration file DIWithConfiguration/appsettings.json):

```
{
    "GreetingService": {
```