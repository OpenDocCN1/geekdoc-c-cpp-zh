```
} else
{
    // Metric measurements are in millimeters.
    // Multiply metric measurement by 0.03937 to convert
    // from millimeters to inches.
    // Convert from an integer value to a decimal.
    decimal MetricMeasurementValue =
    Convert.ToDecimal(mostRecentMeasurement);
    decimal conversionFactor = 0.03937M;
    imperialMostRecentMeasure =
    decimal MetricMeasurementValue * conversionFactor;
}

return imperialMostRecentMeasure;
}

public void StartCollecting()
{
    controller =
    DeviceController.StartDevice(measurementType);
    GetMeasurements();
}

private void GetMeasurements()
{
    dataCaptured = new int[10];
    System.Threading.ThreadPool.QueueUserWorkItem((dummy) =>
    {
    int x = 0;
    Random timer = new Random();
    while (controller != null)
    {
    System.Threading.Thread.Sleep(
    timer.Next(1000, 5000));
    dataCaptured[x] = controller != null ?
    controller.TakeMeasurement()
    : dataCaptured[x];
    mostRecentMeasure = dataCaptured[x];
    x++;
    if (x == 10)
    {
    x = 0;
    }
    });
}
}
```