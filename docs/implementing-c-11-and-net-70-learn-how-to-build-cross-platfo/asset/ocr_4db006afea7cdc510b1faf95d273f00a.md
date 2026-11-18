Essentially, we have created a separate class that performs the same work that the controller used to do. Now, we can register this class in our dependency injection container. To do so, we just need to add the following line to the Program.cs file anywhere before the Build method called on the builder variable:

```
builder.Services.AddTransient<IWeatherForecastService, WeatherForecastService>();
```

This tells the underlying framework that if any file that is not directly referenced from the code, such as a controller, has a parameter of the type IWeatherForecastService passed into its constructor, it will be automatically resolved to a new instance of the WeatherForecastService class.

Since we have used AddTransient, we will have a new instance of this class per every request. But, if we wanted to use the same instance of the WeatherForecastService class throughout the application, we could use AddSingleton instead.

While we are in the Program.cs file, we can also configure logging to output into the console. To do so, we will add the following two lines before the Build method is called:

```
builder.Logging.ClearProviders();
builder.Logging.AddConsole();
```

Now, we will make the changes to our controller, so it will look like the following:

```
using Microsoft.AspNetCore.Mvc;

namespace WebApiAppWithControllers.Controllers;

[ApiController]
[Route("[controller]")]
public class WeatherForecastController : ControllerBase
{
    private readonly IWeatherForecastService _weatherForecastService;

    private readonly ILogger<WeatherForecastController> _logger;

    public WeatherForecastController(
        ILogger<WeatherForecastController> logger,
        IWeatherForecastService weatherForecastService)
    {
        _logger = logger;
        _weatherForecastService = weatherForecastService;
    }
}
```