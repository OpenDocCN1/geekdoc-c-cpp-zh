
There is a significant issue with this solution — it's static. This approach explicitly enumerates the parts composing the application. It uses types that should be known at compile time, and lacks dynamic discovery of parts.

Instead, the MefGreetings sample builds up the composition container utilizing a catalog:

```csharp
var catalog = new AssemblyCatalog(Assembly.GetExecutingAssembly());
var container = new CompositionContainer(catalog);
container.ComposeParts(this);
```

A catalog in MEF is an abstraction of an inventory that contains parts. The great thing about a catalog is the fact that it has dynamic behavior. Its content is established at run-time, and so it can be used for dynamic discovery. For example, the AssemblyCatalog used in the code snippet is an inventory for all composable parts contained in a concrete physical assembly.

MEF is shipped with a number of catalogs out-of-the-box. Table 10-9 describes them.

## TABLE 10-9: MEF Catalogs

| TYPE NAME | DESCRIPTION |
|---|---|
| TypeCatalog | This catalog is a container for types. During the discovery, all exports are collected that are exploited by the types in the catalog. You can use this catalog when you know exactly the types providing exports — for example, when you create unit tests. |
| AssemblyCatalog | This catalog discovers all exports in a specified assembly. You can use this catalog when you know which assemblies contain exports. With AssemblyCatalog, you can put dynamism into your application. You can separate the static (not affected by changes) and dynamic (subject to changes) partitions of the application into different assemblies. Creating an AssemblyCatalog on the dynamic partition allows you better change management. |
| DirectoryCatalog | This catalog discovers all the exports in all the assemblies in a directory. You can set an absolute or a relative path when creating a DirectoryCatalog. If you specify a relative path, it is relative to the base directory of the current AppDomain. With this catalog, you can add enormous flexibility to an application! Just drop an assembly into the folder of the catalog, restart your application, and it can immediately use the exports in the newly dropped assembly. |
| AggregateCatalog | As the name of this type suggests, it combines multiple catalogs into a single catalog. A common pattern is that you aggregate several DirectoryCatalog instances to aggregate all folders where you allow/expect extension assemblies into a combined catalog. (Visual Studio 2010 internally utilizes this.) |

MEF allows you to create your own catalogs. For example, when you store parts in a database, you can create a DatabaseCatalog type to discover them.

## Parts and Metadata

In many cases, you must associate information with exports, to provide a more granulated control over the composition mechanism. Here is a short list of reasons why this control can be important:

- Contracts can have capabilities that certain implementations provide, while others do not. For example, a part can work only when the computer running the application has specific software installed (for example, Microsoft Word).
- A part intends to tell some information about itself that is used by its potential consumers. For example, a part implementing a new user control may tell its host window that it must be docked at the bottom.
- A part can tell information about itself that determines how its services are processed on the consumer side. Assume your part represents a step in a pipeline handled by a processor. The processor executes those steps in a specific order, and so you must assign the correct order information to your part.

MEF allows attaching metadata to the exports. This information can be used by the composition engine during the matchmaking, and is accessible by the consumers of parts so that they may utilize this data.

The ExportMetadata attribute provides the easiest way to add this information to a part. For example, you can sign that your component is able to be involved in a database transaction:

```csharp
[Export(typeof(IDatabaseTask))]
[ExportMetadata("SupportsTransaction", true)]
[ExportMetadata("PMC", "Remove_Customer")]
public class RemoveCustomerTask: IDatabaseTask
{
    // ...
}
```

```csharp
[Export(typeof(IDatabaseTask))]
[ExportMetadata("SupportsTransaction", false)]
public class CalculateBonusTask: IDatabaseTask
{
    // ...
}
```

The parameters of ExportMetadata are name and value pairs. You can attach as many metadata attributes to an export as you need. However, as you can see, this kind of metadata is weakly typed. MEF allows you to attach strongly typed metadata to exports — moreover, it encourages you to do so. You can create your own metadata attributes. The following code snippet is an example of using this feature:

```csharp
[MetadataAttribute]
[AttributeUsage(AttributeTargets.Class, AllowMultiple=false)]
public class DalMetadataAttribute: Attribute
{
    public bool SupportsTransaction { get; set; }
    public bool AllowsNestedTransaction { get; set; }
}
```

Create your own attribute and decorate it with MetadataAttribute. Add properties to the attribute to represent the strongly typed information to which you intend to attach exports. Now, you can attach this attribute to the export:

```csharp
[Export(typeof(IDatabaseTask))]
[DalMetadata(SupportsTransaction = true, AllowsNestedTransaction = false)]
public class RemoveCustomerTask: IDatabaseTask
{
    // ...
}
```

You can derive the metadata attribute from ExportAttribute and, in this case, you have a more compact form to describe your export:

```csharp
[MetadataAttribute]
[AttributeUsage(AttributeTargets.Class, AllowMultiple=false)]
public class DalExportAttribute: ExportAttribute
{
    public DalExportAttribute(): base(typeof(IDatabaseTask)) { }
    public bool SupportsTransaction { get; set; }
    public bool AllowsNestedTransaction { get; set; }
}

// ...

[DalExport(SupportsTransaction = true, AllowsNestedTransaction = false)]
public class RemoveCustomerTask: IDatabaseTask
{
    // ...
}
```

Metadata attached to exports can be queried and used during composition and later, when a part is about to be used.

## Composition

Parts only declare their intention to be exported. Composition is the mechanism that makes the matching among the parts. This matchmaking is triggered by any of the parts — primarily by the MEF host — either explicitly or implicitly.

When you have a large number of parts with complex connections among them — by means of exports and imports — the composition process can be expensive. The default composition container is frugal with these costs, and joins only the dependencies of the part triggering the matchmaking process.

## Explicit and Implicit Composition

Earlier, in Listing 10-21, explicit composition was used:

```csharp
class Program
{
    [ImportMany]
    private IEnumerable<IGreetings> Greetings { get; set; }

    // ...

    private void Run()
    {
        var catalog = new AssemblyCatalog(Assembly.GetExecutingAssembly());
        var container = new CompositionContainer(catalog);
        container.ComposeParts(this);
        // ...
    }
}
```

The ComposeParts call on a container explicitly triggered the composition for the current Program instance, and, as a result, the Greetings property's value was set — in MEF terms, “the import was satisfied.”

You could have used implicit composition by querying the composition container for a specific part:

```csharp
class Program
{
    // ...

    private void Run()
    {
        var catalog = new AssemblyCatalog(Assembly.GetExecutingAssembly());
        var container = new CompositionContainer(catalog);
        var greetings = container.GetExportedValues<IGreetings>();
        // ...
    }
}
```

In this pattern, the Program class does not have the Greetings imported property, instead, the GetExportedValues<> generic method is used to retrieve all parts implementing the IGreetings contract.

As these small examples show, the matchmaking can be started with a concrete part (explicit composition) or with a contract type (implicit composition). During this process, the dependencies of the initiating contract or part are resolved. If necessary, this resolution traverses through the graph of all direct and indirect dependencies.

## Part Instantiation

When exports and imports are resolved, the composition container may need to create new object instances for a variety of reasons:
