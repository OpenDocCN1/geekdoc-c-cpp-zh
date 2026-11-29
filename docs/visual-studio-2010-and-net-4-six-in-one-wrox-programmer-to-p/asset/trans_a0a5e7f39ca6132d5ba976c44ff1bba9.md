

此解决方案存在一个重大问题——它是静态的。这种方法显式枚举了构成应用程序的部件。它使用应在编译时已知的类型，并且缺乏对部件的动态发现。

相反，MefGreetings 示例通过使用目录来构建组合容器：

```csharp
var catalog = new AssemblyCatalog(Assembly.GetExecutingAssembly());
var container = new CompositionContainer(catalog);
container.ComposeParts(this);
```

MEF 中的目录是包含部件的清单的抽象。目录的优点在于它具有动态行为。其内容在运行时建立，因此可用于动态发现。例如，代码片段中使用的 AssemblyCatalog 是包含在特定物理程序集中的所有可组合部件的清单。

MEF 随附多种开箱即用的目录。表 10-9 对它们进行了描述。

## 表 10-9：MEF 目录

| TYPE NAME | DESCRIPTION |
|---|---|
| TypeCatalog | 此目录是类型的容器。在发现过程中，会收集目录中类型所利用的所有导出。当您确切知道提供导出的类型时，可以使用此目录——例如，在创建单元测试时。 |
| AssemblyCatalog | 此目录发现指定程序集中的所有导出。当您知道哪些程序集包含导出时，可以使用此目录。使用 AssemblyCatalog，您可以为应用程序引入动态性。您可以将应用程序的静态（不受更改影响）和动态（可能更改）分区分离到不同的程序集中。在动态分区上创建 AssemblyCatalog 可让您更好地进行变更管理。 |
| DirectoryCatalog | 此目录发现目录中所有程序集的所有导出。创建 DirectoryCatalog 时，可以设置绝对路径或相对路径。如果指定相对路径，则它相对于当前 AppDomain 的基目录。使用此目录，可以为应用程序添加巨大的灵活性！只需将程序集放入目录的文件夹中，重启应用程序，它就可以立即使用新放入程序集中的导出。 |
| AggregateCatalog | 正如此类型名称所暗示的，它将多个目录合并为一个目录。一种常见模式是聚合多个 DirectoryCatalog 实例，将允许/预期扩展程序集的所有文件夹聚合到一个组合目录中。（Visual Studio 2010 内部使用此功能。） |

MEF 允许您创建自己的目录。例如，当您将部件存储在数据库中时，可以创建 DatabaseCatalog 类型来发现它们。

## 部件和元数据

在许多情况下，您必须将信息与导出相关联，以便对组合机制提供更细粒度的控制。以下是此控制可能重要的原因简要列表：

- 合同可能具有某些实现提供而其他实现不提供的功能。例如，仅当运行应用程序的计算机安装了特定软件（例如 Microsoft Word）时，部件才能工作。
- 部件打算告知其潜在消费者关于其自身的一些信息。例如，实现新用户控件的部件可能会告诉其宿主窗口，它必须停靠在底部。
- 部件可以告知关于其自身的信息，该信息决定其服务在消费者端如何处理。假设您的部件表示处理器处理的管道中的一个步骤。处理器按特定顺序执行这些步骤，因此您必须为部件分配正确的顺序信息。

MEF 允许将元数据附加到导出。此信息可在匹配过程中由组合引擎使用，并可由部件的消费者访问，以便他们可以利用此数据。

ExportMetadata 特性提供了将此信息添加到部件的最简单方式。例如，您可以标记您的组件能够参与数据库事务：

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

ExportMetadata 的参数是名称和值对。您可以根据需要向导出附加任意数量的元数据特性。但是，如您所见，这种元数据是弱类型的。MEF 允许您向导出附加强类型元数据——而且，它鼓励您这样做。您可以创建自己的元数据特性。以下代码片段是使用此功能的示例：

```csharp
[MetadataAttribute]
[AttributeUsage(AttributeTargets.Class, AllowMultiple=false)]
public class DalMetadataAttribute: Attribute
{
    public bool SupportsTransaction { get; set; }
    public bool AllowsNestedTransaction { get; set; }
}
```

创建您自己的特性，并使用 MetadataAttribute 修饰它。向特性添加属性以表示您打算将导出附加到的强类型信息。现在，您可以将此特性附加到导出：

```csharp
[Export(typeof(IDatabaseTask))]
[DalMetadata(SupportsTransaction = true, AllowsNestedTransaction = false)]
public class RemoveCustomerTask: IDatabaseTask
{
    // ...
}
```

您可以从 ExportAttribute 派生元数据特性，在这种情况下，您有一种更紧凑的形式来描述您的导出：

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

附加到导出的元数据可以在组合期间以及稍后（当部件即将被使用时）进行查询和使用。

## 组合

部件仅声明其导出意图。组合是实现部件之间匹配的机制。此匹配由任何部件触发——主要由 MEF 主机触发——可以是显式或隐式的。

当您拥有大量部件且它们之间存在复杂连接（通过导出和导入）时，组合过程可能代价高昂。默认组合容器对这些成本非常节省，仅连接触发匹配过程的部件的依赖项。

## 显式和隐式组合

此前，在清单 10-21 中，使用了显式组合：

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

对容器的 ComposeParts 调用显式触发了当前 Program 实例的组合，结果是 Greetings 属性的值被设置——在 MEF 术语中，“导入已满足。”

您也可以通过向组合容器查询特定部件来使用隐式组合：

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

在此模式中，Program 类没有导入的 Greetings 属性，而是使用 GetExportedValues<> 泛型方法来检索实现 IGreetings 合同的所有部件。

正如这些小示例所示，匹配可以从具体部件（显式组合）或合同类型（隐式组合）启动。在此过程中，启动合同或部件的依赖项将被解析。如果需要，此解析将遍历所有直接和间接依赖项的图。

## 部件实例化

当导出和导入被解析后，组合容器可能出于各种原因需要创建新对象实例：

