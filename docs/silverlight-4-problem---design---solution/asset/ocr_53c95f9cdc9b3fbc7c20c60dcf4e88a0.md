```
public IQueryable<MeasurementLogEntry> GetMeasurementLogEntries(int user_id,
    DateTime entry_date)
{
    DataLoadOptions options = new DataLoadOptions();
    options.LoadWith<Measurement>(e => e.MeasurementUnits);
    options.LoadWith<Measurement>(e => e.Calculator);
    options.LoadWith<MeasurementUnits>(e => e.MeasurementUnit);
    options.LoadWith<MeasurementLogEntry>(e => e.Measurement);
    options.LoadWith<MeasurementLogEntry>(e => e.MeasurementUnit);
    this.DataContext.LoadOptions = options;
    return this.DataContext.MeasurementLogEntries.Where(e => e.user_id ==
        user_id &&
        e.entry_date.Date == entry_date.Date);
}
```

Code snippet MeasurementService.cs

Don't forget that in addition to the DataLoadOptions, you still need to add the [Include] attribute on the entities you are trying to return. The following code highlights where areas of the metadata need to be modified to ensure that both the GetMeasurements and GetMeasurementLogEntries methods retrieve the required data correctly.

```
[MetadataTypeAttribute(typeof(MeasurementLogEntry.MeasurementLogEntryMetadata))]
public partial class MeasurementLogEntry
{
    internal sealed class MeasurementLogEntryMetadata
    {
        private MeasurementLogEntryMetadata()
        {
        }
        public DateTime entry_date;
        public int id;
        [Include]
        public Measurement Measurement;
        public int measurement_id;
        public MeasurementUnit MeasurementUnit;
        public int unit_id;
        public int user_id;
        public Nullable<double> value;
    }
}
[MetadataTypeAttribute(typeof(Measurement.MeasurementMetadata))]
public partial class Measurement
```