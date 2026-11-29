Non-shared parts that do not have references in the container are not disposed together with the container. Continuously requesting non-shared parts from the container may lead to memory issues, so you must use them very carefully.

# Accessing Metadata

You can decorate exported parts with metadata attributes holding additional custom properties about the part. This metadata is used by the composition container for implicit filtering — to decide whether if an import matches the export or not. You can also access this metadata and utilize it in the program control logic.

Let's assume you develop parts implementing the ILoggerTask contract:

```
interface ILoggerTask
{
    void WriteLog(LogItemType type, object message);
}
```

You want to be able to filter parts according to the log entry item types they accept, and you also want to know if they support transactional behavior or not. You also would like to assign names to the parts for diagnostic purposes. When these exported parts are ready, they look like these sample classes:

```
[LogChannelExport(ItemType = LogItemType.Error, IsTransactional = false)]
[ExportMetadata("Name", "Local Errors")]
public class LocalErrorsChannel: ILoggerTask
{
    public void WriteLog(LogItemType type, object message) { /* ... */ }
}
```

```
[LogChannelExport(ItemType = LogItemType.All, IsTransactional = true)]
[ExportMetadata("Name", "All Log Messages")]
public class GeneralLogChannel : ILoggerTask
{
    public void WriteLog(LogItemType type, object message) { /* ... */ }
}
```

```
[Export(typeof(ILoggerTask))]
[ExportMetadata("Name", "Simple Channel")]
public class SimpleChannel : ILoggerTask
{
    public void WriteLog(LogItemType type, object message) { /* ... */ }
}
```

The export definitions use both weakly typed metadata specified with the ExportMetadata attribute and strongly typed metadata defined by the LogChannelExport attribute:

```
[MetadataAttribute]
[AttributeUsage(AttributeTargets.Class, AllowMultiple = false)]
public class LogChannelExportAttribute : ExportAttribute
```