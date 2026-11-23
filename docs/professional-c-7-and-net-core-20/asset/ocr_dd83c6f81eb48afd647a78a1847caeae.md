```
"SubSection1": {
    "Setting4": "Value4"
},
"ConnectionStrings": {
    "DefaultConnection": "Server=(LocalDb)\\MSSQLLocalDB;Database=_CHANGE_ME;
Trusted_Connection=True;MultipleActiveResultSets=true"
}
}
```

This setting will be accessed in the next section.

# Reading the Configuration

To read the configuration, you can use the IConfiguration interface and access the sections. The
ConfigurationSample class accesses this interface via dependency injection (code file WebSampleApp/
ConfigurationSample.cs):

```
public class ConfigurationSample
{
    private readonly IConfiguration _configuration;
    public ConfigurationSample(IConfiguration configuration) =>
    _configuration = configuration;
    //...
```

The settings can be retrieved using an indexer, and the sections within the configuration file can be accessed
using GetSection. GetSection("SampleSettings") retrieves the SampleSettings section, followed by
accessing the indexer passing the string Setting1. With this, the value Value1 is retrieved:

```
public async Task ShowApplicationSettingsAsync(HttpContext context)
{
    string settings = _configuration.GetSection("SampleSettings")["Setting1"];
    await context.Response.WriteAsync(settings.Div());
}
```

Instead of using the GetSection method to access hierarchical configuration, the colon syntax can be used
with the indexer to separate all the hierarchies. The following code snippet retrieves the same values from
the configuration file as the previous one:

```
public async Task ShowApplicationSettingsUsingColonsAsync(HttpContext context)
{
    string settings = _configuration["SampleSettings:Setting1"];
    await context.Response.WriteAsync(settings.Div());
}
```

For the section named ConnectionStrings an extension method exists to easily access connection strings.
Instead of using GetSection and the indexer, you can use just the method GetConnectionString, retriev-
ing the settings in this section:

```
public async Task ShowConnectionStringSettingAsync(HttpContext context)
{
    string connectionString = _configuration
    .GetConnectionString("DefaultConnection");
    await context.Response.WriteAsync(connectionString.Div());
}
```

You can also create a class for strongly typed access to configuration values. To use this feature, you can
create the classes AppSettings and SubSection1 with property names that map directly to keys in the con-
figuration file (code file WebSampleApp/ConfigurationSample.cs):

```
public class SubSection1
{
```