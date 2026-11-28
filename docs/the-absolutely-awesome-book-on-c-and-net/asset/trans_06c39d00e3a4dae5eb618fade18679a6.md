

```
mscorlib, Version = 4.0.0.0, Culture = neutral, PublicKeyToken = b77a5c561934e089]
System.Collections.IEnumerable
System.Collections.IList
System.Collections.ICollection
System.Collections.Generic.IReadOnlyList`1[System.Int32, mscorlib, Version = 4.0.0.0, Culture = neutral, PublicKeyToken = b77a5c561934e089]
System.Collections.Generic.IReadOnlyCollection`1[System.Int32, mscorlib, Version = 4.0.0.0, Culture = neutral, PublicKeyToken = b77a5c561934e089]
```

虽然所有这些信息都可以用来检查某个类型的实例能否赋值给另一个类型的变量（或成员），但还有更简便的方法可以执行这一检查：

```csharp
var type = typeof(List<int>);
var interfaceType = typeof(IList<int>);
```

```csharp
Console.WriteLine(interfaceType.IsAssignableFrom(type)); // True
```

必须在目标类型上调用方法才能获得该信息，这可能会让人觉得有点违反直觉，但得益于这个描述性的方法名（IsAssignableFrom），代码仍然足够易于理解。当根据基于文本的配置文件动态创建实例时，这个方法非常有用。它用于判断所创建的实例能否被转换为目标类型，并从那里开始使用：

```csharp
var pluginAssembly = Assembly.LoadFrom(pluginAssemblyPath); // path read from config
var pluginType = pluginAssembly.GetType(pluginTypeName); // type read from config
if (typeof(IPlugin).IsAssignableFrom(pluginType)) {
    var pluginInstance = (IPlugin)Activator.CreateInstance(pluginType);
    // use the plugin
}
```

类型检查并不止步于类型层面。对于每个类型，它的所有成员也都可以被枚举出来：

```csharp
var type = typeof(string);
var members = type.GetMembers();
```

默认情况下，GetMembers 方法会返回所有公共成员。不过，带有 BindingFlags 类型参数的那个重载可以改为返回非公共成员：

```csharp
var type = typeof(string);
var members = type.GetMembers(BindingFlags.NonPublic | BindingFlags.Instance | BindingFlags.Static);
```

通过不同组合的 BindingFlags 值，可以进一步配置返回的成员集合。当这样还不够时，返回的 MemberInfo 对象数组还可以按其属性进行筛选，例如使用 LINQ 方法。

类型的任何已发现的成员都可以被访问。为此它不必是公共的。

可用的操作取决于成员类型。对于属性，如果它们分别具有 getter 或 setter，则其值可以被读取或写入：

```csharp
var text = "Sample text";
var type = text.GetType();
var property = type.GetProperty("Length");
Console.WriteLine(property.GetValue(text)); // 11
// throws System.ArgumentException : Property set method not found.
property.SetValue(text, 10);
```

方法可以被调用：

```csharp
var text = "Sample text";
var type = text.GetType();
var method = type.GetMethod("ToUpper", new Type[0]);
Console.WriteLine(method.Invoke(text, new object[0])); // SAMPLE TEXT
```

在调用 GetMethod 方法时，除了名称之外，我还必须指定参数类型的列表，以标识我想要调用的方法的正确重载。在调用它时，我必须传入一个匹配的参数数组（在我的例子中为空）。

同样，所有其他成员类型也都可以被访问。凡是能用静态编译的代码做到的事情，用反射也都能做到。

但它总是更复杂、性能也更差。

因此，反射只应用于实现那些否则无法完成的事情。例如，序列化就往往严重依赖反射。

## Q75. 使用反射有哪些潜在危险？

除了比静态编译的代码性能更差之外，反射还可能对应用程序的稳定性和安全性产生负面影响。具体影响取决于使用反射的场景。

反射的一个常见用例是通过动态加载的插件来实现应用的可扩展性。在最简单的形式中，应用程序可以指定一个公共接口，类必须实现该接口才能提供需要可扩展的特定功能：

```csharp
public interface IPluggable
{
    string GetString();
}
```

应用程序可以为此类接口内置多个实现。但除此之外，它还可以包含这样的功能：在放置在特定插件目录中的程序集里查找同一接口的实现。

试图扩展此功能的程序集只需像应用程序那样实现该接口即可：

```csharp
namespace AddOns
{
    public class Pluggable : IPluggable
    {
        public string GetString()
        {
            return "Dynamically loaded";
        }
    }
}
```

动态加载这些插件所需的所有额外工作都必须由应用程序来完成。它需要扫描插件目录中的程序集，加载它们，并在其中搜索合适的类：

```csharp
var pluggables = new List<Type>();
var pluggableInterface = typeof(IPluggable);

var pluginsDir = new DirectoryInfo(pluginsPath);
var files = pluginsDir.GetFiles();

foreach (var file in files)
{
    try
    {
        var assembly = Assembly.LoadFile(file.FullName);
        var types = assembly.GetTypes();
        var pluggableTypes = types.Where(type => type.IsClass && !type.IsAbstract && pluggableInterface.IsAssignableFrom(type));
        pluggables.AddRange(pluggableTypes);
    }
    catch (Exception e)
    {
        // log errors
    }
}
```

你刚才看到的代码正是这样做的。它检索每个程序集中声明的所有类型，并检查其中每一个是否可以赋值给插件接口（这实际上意味着它实现了该接口）。它还确保该类型是非抽象类，这意味着可以创建它的实例。

然后，应用程序可以列出它找到的所有插件：

```csharp
foreach (var pluggable in pluggables)
{
    Console.WriteLine(pluggable.FullName);
}
```

一旦用户选择了其中一个实现，应用程序就可以创建它的一个实例（使用其无参构造函数）并使用它：

```csharp
var instance = (IPluggable)Activator.CreateInstance(selectedPluggable);
Console.WriteLine(instance.GetString());
```

这种实现的好处在于，从实例化并转换为目标接口的那一点开始，插件类就可以以静态绑定的方式使用。

不过，从随机程序集动态加载代码仍可能对可靠性产生负面影响。

当然，其中一些可以通过更好的实现来避免（例如，在使用它创建实例之前，我本应检查是否存在可用的无参构造函数）。但即便如此，动态加载的代码仍可能包含导致应用程序崩溃的缺陷。或者它可能是恶意的，可能试图访问用户的文件或试图破坏它们。

在向应用程序添加此类功能之前，应始终彻底分析潜在风险。

反射的另一个可能用例是通过访问和操作类型或库的内部成员来扩展其功能。当然，这只在其他某个人创建了代码、而你无法简单地在库中实现该功能或将所需成员公开时才说得通。

例如，在 Entity Framework Core 中，没有内置的方法可以获取将要发送到数据库服务器的 SQL 查询。既然该查询显然是由 EF Core 生成的，那么它内部必然包含生成该查询的代码。只是这段代码无法通过库的公开接口访问。

由于该项目是开源的，找到负责查询生成的代码并不太难。借助反射，即使这段代码没有被公开暴露，也可以调用它。微软的开发者之一 Smit Patel 甚至在 GitHub 的某个 issue 中发布了这样的代码：

```csharp
public static class IQueryableExtensions
{
    private static readonly TypeInfo QueryCompilerTypeInfo =
        typeof(QueryCompiler).GetTypeInfo();

    private static readonly FieldInfo QueryCompilerField =
        typeof(EntityQueryProvider).GetTypeInfo().DeclaredFields.First(x
        => x.Name == "_queryCompiler");

    private static readonly PropertyInfo NodeTypeProviderField =
        QueryCompilerTypeInfo.DeclaredProperties.Single(x => x.Name ==
        "NodeTypeProvider");

    private static readonly MethodInfo CreateQueryParserMethod
        = QueryCompilerTypeInfo.DeclaredMethods.First(x => x.Name ==
        "CreateQueryParser");

    private static readonly FieldInfo DataBaseField =
        QueryCompilerTypeInfo.DeclaredFields.Single(x => x.Name == "_database");

    private static readonly PropertyInfo DatabaseDependenciesField
        = typeof(Database).GetTypeInfo().DeclaredProperties.Single(x =>
        x.Name == "Dependencies");

    public static string ToSql<TEntity>(this IQueryable<TEntity> query)
        where TEntity : class
    {
        if (!(query is EntityQueryable<TEntity>) && !(query is
```

