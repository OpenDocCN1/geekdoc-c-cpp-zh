than configured in a JSON file. Make a complete custom configuration with a .NET Core console application and add the following NuGet packages to this application:

```
Microsoft.Extensions.Configuration
Microsoft.Extensions.Configuration.Commandline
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