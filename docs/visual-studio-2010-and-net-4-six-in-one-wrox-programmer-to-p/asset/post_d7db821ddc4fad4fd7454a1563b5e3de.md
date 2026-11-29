
Exported parts can control their shareability with the PartCreationPolicy attribute that takes an argument with the type of CreationPolicy, as shown in the following example:

```
[PartCreationPolicy(CreationPolicy.NonShared)]
[Export(typeof(IGreetings))]
public class MyNonSharedGreeting: IGreetings
{
    // ...
}
```

The CreationPolicy enumeration has three values. Shared and NonShared have the meaning as discussed earlier, and Any means the part author allows the part to be used as either Shared or NonShared. The attribute in the sample declares that every request for the MyNonSharedGreeting part should retrieve a new instance of this part.

Imports can also constrain the creation policy of parts used to supply the import values. The Import and ImportMany attributes have a property called RequiredCreationPolicy, and you can specify its value from the CreationPolicy enumeration type, as shown in the following example:

```
[Export]
class Program
{
    [ImportMany(RequiredCreationPolicy = CreationPolicy.NonShared)]
    private IEnumerable<IGreetings> Greetings { get; set; }
}
```

The behavior of the composition container is determined by the part creation policies of the export and the related imports. Table 10-10 summarizes this behavior.

### TABLE 10-10: Part Creation Behavior

| IMPORT BEHAVIOR | PART: ANY | PART: SHARED | PART: NONSHARED |
|---|---|---|---|
| Any | Shared | Shared | Non-shared |
| Shared | Shared | Shared | No match |
| NonShared | Non-shared | No match | Non-shared |

When any of the import and export part creation policies are set to Shared while the other is set to NonShared, the composition container does not make a match between the exported part and the import.

The composition container that is responsible for creating parts holds references for shared parts and for all non-shared parts that implement IDisposable, or are used in an import configured to allow recomposition. When the container is disposed, all references to parts held by the container will be cleaned up. For parts implementing IDisposable, the Dispose method is called.

Non-shared parts that do not have references in the container are not disposed together with the container. Continuously requesting non-shared parts from the container may lead to memory issues, so you must use them very carefully.

## Accessing Metadata

You can decorate exported parts with metadata attributes holding additional custom properties about the part. This metadata is used by the composition container for implicit filtering — to decide whether an import matches the export or not. You can also access this metadata and utilize it in the program control logic.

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
{
    public LogChannelExportAttribute() : base(typeof(ILoggerTask)) { }
    public bool IsTransactional { get; set; }
    public LogItemType ItemType { get; set; }
}
```

You can access the metadata of your parts in a weakly typed fashion with the following Import pattern:

```
[ImportMany]
public Lazy<ILoggerTask, IDictionary<string, object>>[]
    AllChannelsWithMetadata { get; set; }
```

The second generic argument of the Lazy<,> type allows you access the part metadata properties through the Metadata collection:

```
foreach (var item in AllChannelsWithMetadata)
{
    Console.WriteLine("{0} {1}", item.Metadata["Name"],
        item.Metadata.ContainsKey("ItemType")
        ? item.Metadata["ItemType"] : "<none>");
}
```

When you intend to access the metadata in a strongly typed fashion, or you want to use it for implicit filtering, you must use a separate approach. You define a metadata view interface with read-only properties matching with your metadata property names, as shown in the following example:

```
public interface ILogChannelProperties
{
    LogItemType ItemType { get; }
    [DefaultValue(false)]
    string Name { get; }
    [DefaultValue(false)]
    bool IsTransactional { get; }
}
```

As you can see, this metadata view contains all properties. While ItemType and IsTransactional were assigned to the exported part in a strongly typed manner, Name was used in a weakly typed way. In the Import definitions, use the following pattern:

```
[ImportMany]
public Lazy<ILoggerTask, ILogChannelProperties>[] Channels { get; set; }
```

The second generic argument of the Lazy<,> type provides you access to the metadata through view properties:

```
foreach (var item in Channels)
{
    Console.WriteLine("{0}: {1}", item.Metadata.Name, item.Metadata.ItemType);
}
```

The metadata view interface also provides a way for the composition container to perform implicit filtering. The `ILogChannelProperties` type contains three read-only properties. The container checks if the exported parts define a metadata property for those that are defined by the view. If they do, the import is satisfied; otherwise, it is not.

If you want to avoid filtering by a metadata view property, you can do so by decorating it with the `DefaultValue(false)` attribute. You can see the `ILogChannelProperties` view defines implicit filtering only for the `ItemType` property. From the three parts implementing the `ILoggerTask` contract (`LocalErrorsChannel`, `GeneralLogChannel`, `SimpleChannel`), the `Channels` property container contains only two. The `SimpleChannel` part is implicitly filtered out, because it does not have an `ItemType` metadata property.

## A Few More Points on MEF

From the concepts and patterns introduced in this section you can see that MEF provides you with sophisticated tools for composing your application from smaller and pluggable parts. Under the covers, MEF provides many more features and design principles to enable you to tailor it to your custom need. Following are a few of them (without the need for completeness) to give you further direction to dive in deeper into MEF:

- MEF itself was designed with extensibility in mind. All elements in MEF (parts, catalogs, and composition containers) can be tailored to your custom needs. The `Export` and `Import` attributes and all related notations are a concrete implementation — called the _Attributed Programming Model_ — of an abstract mechanism. Instead of using attributes, you can create your own programming model — for example, utilizing configuration files — to represent exports and imports.

- From the examples presented earlier, you can see only some very simple ways to query the composition container for parts. You can look up the reference documentation of `GetExport`, `GetExportedValue`, `GetExportedValueOrDefault`, and related methods in the `CompositionContainer` class to obtain more information about other ways to query the container.

- You can have much more control handling changes (even dynamically) in catalogs. More information and samples can be obtained through the `CompositionBatch` and `PartCreator` types. You can even write your own dynamic catalogs triggering the change of context and recomposing your application — for example, responding to the event when the network becomes unavailable or an online connection is restored.

- Although the samples in this chapter used only console applications, you can use MEF in all application or component types, including Windows Forms or WPF applications, ASP.NET, or ASP.NET MVC web sites.

- MEF is also available for Silverlight 3 and Silverlight 4 applications.

> The MEF run-time is part of .NET Framework 4.0. The MEF samples and tools are not. They can be found on CodePlex, primarily in the MEF (http://MEF.codeplex.com/) and MEFContrib (http://MEFContrib.codeplex.com/) projects.
