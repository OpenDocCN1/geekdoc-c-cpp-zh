IServiceCollection—one overload of this method accepts an Action<ILoggingBuilder> parameter. When you use ILoggingBuilder, you can add providers. The sample code adds providers for the console, debugs (which shows up in the Output window with Visual Studio), and adds the event source (code file LoggingSample/Program.cs):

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
    ...
    });
    services.AddScoped<SampleController>();
    services.AddServices(builder.BuildServiceProvider());
}
public static IServiceProvider AppServices { get; private set; }
```

The Main method of the sample application invokes the RegisterServices method to register the services in the dependency injection container, and then it invokes the RunSampleAsync method (code file LoggingSample/Program.cs):

```
private static string s_url = "https://csharp.christiannagel.com";
static async Task Main(string[] args)
{
    if (args.Length == 1)
    {
        s_url = args[0];
    }
    RegisterServices();
    await RunSampleAsync();
    Console.ReadLine();
}
static async Task RunSampleAsync()
{
    var controller = AppServices.GetService<SampleController>();
    await controller.NetworkRequestSampleAsync(s_url);
}
```

When you run the application successfully, you can see these informational logs on the console output:

> info: LoggingSample.SampleController(2002)
> NetworkRequestSampleAsync started with url https://csharp.christiannagel.com
> info: LoggingSample.SampleController(2002)
> NetworkRequestSampleAsync completed, received 76318 characters

Passing an invalid hostname results in the error information shown here:

> info: LoggingSample.SampleController(2002)
> NetworkRequestSampleAsync started with url https://csharp.christiannagel.com
> fail: LoggingSample.SampleController(2002)
> Error in NetworkRequestSampleAsync, error message: An error occurred
> while sending the request., HResult: -2147012889

# Using Scopes

With scopes, you can combine log information that belongs with the output.