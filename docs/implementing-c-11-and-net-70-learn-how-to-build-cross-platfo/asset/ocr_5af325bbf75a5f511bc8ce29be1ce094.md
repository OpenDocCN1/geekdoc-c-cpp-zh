We will then add the following method, which will replace the method we had before:

```
[HttpGet(Name = "GetWeatherForecast")]
public IActionResult Get()
{
    _logger.LogInformation("Obtaining 5-day weather forecast.");
    try
    {
        var forecast = _weatherForecastService.GetFiveDayForecast();
        return Ok(forecast);
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Error obtaining weather forecast.");
        throw;
    }
}
```

The HttpGet attribute indicates that this method is called when a client submits a GET HTTP request. As this method does not have the path specified, it will be triggered when the base path of the controller is used.

This method relies on the IWeatherForecastService implementation that was injected into the constructor. But you can also apply dependency injection to the individual methods. Version 7 of ASP.NET Core will do it implicitly. To test it, you can add the following method:

```
[HttpGet("injected-service")]
public IActionResult GetFromService(
    IWeatherForecastService weatherForecastService)
{
    _logger.LogInformation("Obtaining 5-day weather forecast.");
    try
    {
        var forecast = weatherForecastService.GetFiveDayForecast();
        return Ok(forecast);
    }
}
```