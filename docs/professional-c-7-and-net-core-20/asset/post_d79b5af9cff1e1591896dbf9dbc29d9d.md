
```
public string Settings4 { get; set; }
}

public class AppSettings
{
    public string Settings2 { get; set; }
    public string Settings3 { get; set; }
    public SubSettings1 SubSettings1 { get; set; }
}
```

The custom classes to map the custom configuration types are filled by invoking the generic Get method and passing the AppSettings class as a generic parameter.

```
public async Task ShowApplicationSettingsStronglyTyped(HttpContext context)
{
    AppSettings settings = _configuration.GetSection("AppSettings")
        .Get<AppSettings>()!;
    await context.Response.WriteAsync($"Setting 2: {settings.Settings2}, *" +
    $"settings: {settings.Settings3}, " +
    $"settings: {settings.SubSettings1.Settings4}.Div()");
}
```

For running the application and calling the different members of the ConfigurationSample class, the MapWhen defines a map to the /Configuration link and passes the remaining path to the remainingPath variable. Depending on the remaining part, different methods from the ConfigurationSample class are invoked (code file WebSampleApp/Startup.cs):

```
PathString remainingPath;
// MapWhen continues with lambda following in next parameter
app.MapWhen(context =>
    context.Request.Path.StartsWithSegments("/Configuration", out remainingPath),
    configurationApp =>
    {
        configurationApp.Run(async context =>
        {
            var configSample = app.ApplicationServices
                .GetService<ConfigurationSamples>();
            if (remainingPath.StartsWithSegments("/appsettings"))
            {
                await configSample.ShowApplicationSettingsAsync(context);
            }
            else if (remainingPath.StartsWithSegments("/colons"))
            {
                await configSample.ShowApplicationSettingsUsingColonsAsync(context);
            }
            else if (remainingPath.StartsWithSegments("/database"))
            {
                await configSample.ShowConnectionStringSettingsAsync(context);
            }
            else if (remainingPath.StartsWithSegments("/stronglytyped"))
            {
                await configSample.ShowApplicationSettingsStronglyTyped(context);
            }
        });
    });
```

## Changing Configuration Providers

You've seen that five configuration providers are configured with the default host builder. The order of these providers is important. If different values for the same key are specified multiple times, the last configured value is returned. For example, when you pass values from the command line, these values are taken rather than configured in a JSON file. Make a complete custom configuration with a .NET Core console application and add the following NuGet packages to this application:

```
Microsoft.Extensions.Configuration
Microsoft.Extensions.Configuration.CommandLine
Microsoft.Extensions.Configuration.EnvironmentVariables
Microsoft.Extensions.Configuration.Json
```

The configuration of the console application is done using a ConfigurationBuilder. The ConfigurationBuilder class implements the interface IConfigurationBuilder. For this interface, various extension methods are defined in the NuGet packages Microsoft.Extensions.Configuration.*. The method SetupConfiguration adds providers for JSON, environmental variables, and the command line (code file CustomConfiguration/Program.cs):

```
static void SetupConfiguration(string[] args)
{
    var builder = new ConfigurationBuilder()
        .SetBasePath(Directory.GetCurrentDirectory())
        .AddJsonFile("appsettings.json")
        .AddEnvironmentVariables()
        .AddCommandLine(args);

    Configuration = builder.Build();
}
public static IConfigurationRoot Configuration { get; private set; }
```

The configuration is read using the GetSection method and the indexer of the IConfiguration interface, as discussed in earlier sections:

```
private static void ReadConfiguration()
{
    string val1 = Configuration.GetSection("section1")["key1"];
    Console.WriteLine(val1);
    string val2 = Configuration.GetSection("section1")["key2"];
    Console.WriteLine(val2);
}
```

The JSON configuration file defines these settings (configuration file CustomConfiguration/appsettings.json):

```
{
    "section1": {
    "key1": "value 1",
    "key2": "value 2"
    }
}
```

Because the environment variables and the command-line providers are added after the JSON provider, settings defined by these providers override the other settings. When you use the command line with the dotnet command, arguments to the application are assigned after a -- to separate arguments from the application from the arguments of the dotnet command. Hierarchical configuration sections are separated with a colon:

```
> dotnet run -- section1:key1="settings from command line"
```

Command-line arguments and environment variables can be configured from within Visual Studio in the Debug settings as shown in Figure 30-14.

![](img/f39ef1cbdb002552be11a83e02969baf_1029_0.png)

### FIGURE 30-14

The debug settings are written to the file LaunchSettings.json:

```
{
  "profiles": {
    "CustomConfiguration": {
      "commandName": "Project",
      "commandlineArgs": "",
      "environmentVariables": {
        "section1:key2": "app argument",
        "section1:key1": "env variable"
      }
    }
  }
}
```

With an ASP.NET Core web application, you can define the configuration providers, as you've seen previously with the console application. However, ASP.NET Core 2 offers a simpler way to add extra configuration with extension methods of the IWebHostBuilder, such as the ConfigureAppConfiguration method. The following code snippet adds the XML file appsettings.xml by using the AddXmlFile extension method. A runtime exception should not occur when the file does not exist, thus the file is marked as optional (code file WebSampleApp/Program.cs):

```
public static IWebHost BuildWebHost(string[] args) =>
    WebHost.CreateDefaultBuilder(args)
        .UseStartup<Startup>()
        .ConfigureAppConfiguration(configure =>
        {
            configure.AddXmlFile("appsettings.xml", optional: true);
        })
        .Build();
```

## Different Configurations Based on the Environment

When running your web application with different environments—for example, during development, testing, and production—you might also use a staging server because it’s likely you are using some different configurations. You don’t want to add test data to the production database. For the configuration values that should be different, you can use different configuration files.

The default builder of the WebHost adds two JSON configuration files, appsettings.json and appsettings.{env.EnvironmentName}.json. The second file is configured to be optional, just like the XML file configuration from the previous section. The environment name is configured differently based on debug and release builds.

You can configure the environment by setting the environmental variable named ASPNETCORE_ENVIRONMENT in the Visual Studio project properties as shown in Figure 30-15.

![](img/f39ef1cbdb002552be11a83e02969baf_1030_0.png)

### FIGURE 30-15

To verify the hosting environment programmatically, extension methods are defined for the interface IHostingEnvironment, such as IsDevelopment, IsStaging, and IsProduction. You can use these methods, or to test for any environmental name, you can pass a verification string to IsEnvironment:

```
if (env.IsDevelopment())
{
    //...
}
```

## SUMMARY

In this chapter, you explored the foundation of ASP.NET Core and web applications. You’ve seen requests from a browser and returning simple responses after reading request information. You’ve seen the foundation of ASP.NET Core with dependency injection and services, and you’ve seen a concrete implementation using dependency injection such as session state. You’ve also seen how configuration information can be stored in different ways, such as JSON configuration for different environments such as development and production.

The next chapter shows how ASP.NET Core MVC, which uses the foundation discussed in this chapter, can be used to create web applications.
