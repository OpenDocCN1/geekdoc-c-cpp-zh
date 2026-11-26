```
return String.Format("{0} (1) {2}", measurement_name,
measurement_value, measurement_unit);
}
}
```

Code snippet MeasurementService.cs

2. Create the DailyMeasurementSummary class that will contain the measurement values as well as the URL to the most recently uploaded image. Don't forget that in order for this class to be exposed to the client by WCF RIA Services, you need the [EnableClientAccess()] attribute and a public property marked with the [Key] attribute. In this case, you'll simply use the entry_date property as the key. The following code shows the DailyMeasurementSummary class.

![](bbox=[0.1, 0.33, 0.18, 0.4])

```
[EnableClientAccess()]
public class DailyMeasurementSummary
{
    public DailyMeasurementSummary() { values = new List<string>(); }

    [Key]
    public DateTime entry_date { get; set; }

    public List<string> values { get; set; }
    public string latest_image { get; set; }
}
```

Code snippet MeasurementService.cs

3. Add the GetDailyMeasurementSummary method to the MeasurementService class. This method needs to populate and return a DailyMeasurementSummary instance with the list of most recent measurement values and the URL to the most recently uploaded image if one is available. If the user has not provided an image, you will simply return the default image. The following code shows the implementation for the GetDailyMeasurementSummary method.

![](bbox=[0.1, 0.68, 0.18, 0.75])

```
[Invoke]
public DailyMeasurementSummary GetDailyMeasurementSummary(int user_id,
    DateTime entry_date)
{
    DailyMeasurementSummary summary = new DailyMeasurementSummary();
    DataLoadOptions options = new DataLoadOptions();

    options.LoadWith<MeasurementLogEntry>(e => e.Measurement);
    options.LoadWith<MeasurementLogEntry>(e => e.MeasurementUnit);

    this.DataContext.LoadOptions = options;

    // Use the grouping feature of LINQ to SQL in order
    // to get the latest measurement
    // log entries for each available measurement
    var latestEntries = (from c in this.DataContext.MeasurementLogEntries
```