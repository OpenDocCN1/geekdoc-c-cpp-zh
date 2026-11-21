
foreach 语句用于遍历集合，显示每个产品的名称。此代码的输出如下：

![](img/d9ef2aad03011fc9c19e1bfdac39751d_588_0.png)

## 再探延迟和立即提取

本章前面我提到过，LINQ to SQL 会延迟提取数据，直到实际请求数据时才进行提取，但你可以应用 ToList 或 ToArray 扩展方法来立即检索数据。此技术不适用于作为 EntitySet<TEntity> 或 EntityRef<TEntity> 属性引用的数据；即使使用 ToList 或 ToArray，数据也仅在访问时才会被提取。如果你想强制 LINQ to SQL 立即查询并提取引用的数据，可以按如下方式设置 DataContext 对象的 LoadOptions 属性：

```
DataContext db = new DataContext(...);
Table<Suppliers> suppliers = db.GetTable<Suppliers>();
DataLoadOptions loadOptions = new DataLoadOptions();
loadOptions.LoadWith<Supplier>(s => s.Products);
db.LoadOptions = loadOptions;
var suppliersAndProducts = from s in suppliers
                           select s;
```

DataLoadOptions 类提供泛型 LoadWith 方法。使用此方法，你可以指定在填充实例时是否应加载实例中的 EntitySet<TEntity> 属性。LoadWith 方法的参数是一个 lambda 表达式，用于标识在提取表数据时要检索的相关数据。此处所示示例会在提取每个 Product 实体的数据时立即填充每个 Supplier 实体的 Products 属性，而不是延迟加载。如果将 DataContext 对象的 LoadOptions 属性与 Table 集合的 ToList 或 ToArray 扩展方法一起指定，则在对 LINQ to SQL 查询求值时，LINQ to SQL 会将整个集合以及该集合中实体的引用属性数据加载到内存中。

> 提示 如果有多个 EntitySet<TEntity> 属性，可以多次调用同一 LoadOptions 对象的 LoadWith 方法，每次指定要加载的 EntitySet<TEntity>。

## 定义自定义 DataContext 类

DataContext 类提供用于管理数据库和数据库连接、创建实体类以及执行命令以检索和更新数据库中数据的功能。虽然可以使用 .NET Framework 提供的原生 DataContext 类，但更好的做法是使用继承并定义自己的专用版本，将各种 Table<TEntity> 集合声明为公共成员。例如，下面是一个专用的 DataContext 类，它将 Products 和 Suppliers Table 集合作为公共成员公开：

```csharp
public class Northwind : DataContext
{
    public Table<Products> Products;
    public Table<Supplier> Suppliers;

    public Northwind(string connectionInfo) : base(connectionInfo)
    {
    }
}
```

请注意，Northwind 类还提供一个接受连接字符串作为参数的构造函数。你可以创建 Northwind 类的新实例，然后像这样定义并在其公开的 Table 集合类上运行 LINQ to SQL 查询：

```csharp
Northwind nwindDB = new Northwind(...);
var suppliersQuery = from s in nwindDB.Suppliers
                     select s;

foreach (var supplier in suppliersQuery)
{
    ...
}
```

此做法可使你的代码更易于维护。使用普通 DataContext 对象时，可以使用 GetTable 方法实例化任何实体类，而不论 DataContext 对象连接到哪个数据库。只有在运行时尝试检索数据时，你才会发现使用了错误的 DataContext 对象并连接到了错误的数据库。使用自定义 DataContext 类时，你通过 DataContext 对象引用 Table 集合。（基础 DataContext 构造函数使用一种称为反射的机制来检查其成员，并自动实例化任何为 Table 集合的成员——反射的工作原理超出了本书的范围。）

很明显，要检索特定表的数据，需要连接到哪个数据库；如果在定义 LINQ to SQL 查询时 IntelliSense 未显示你的表，则说明你选择了错误的 DataContext 类，代码将无法编译。

## 使用 LINQ to SQL 查询订单信息

在以下练习中，你将编写前一练习中开发的控制台应用程序的一个版本，该版本会提示用户输入客户 ID，并显示该客户下的任何订单的详细信息。你将使用 LINQ to SQL 检索数据。然后，你将能够将 LINQ to SQL 与使用 ADO.NET 编写的等效代码进行比较。

### 定义 Order 实体类

- 1. 使用 Visual Studio 2010，基于控制台应用程序模板创建名为 LINQOrders 的新项目。将其保存在你的 Documents 文件夹下的 \Microsoft Press\Visual CSharp Step By Step\Chapter 25 文件夹中。

- 2. 在解决方案资源管理器中，将文件 Program.cs 的名称更改为 LINQReport.cs。在 Microsoft Visual Studio 消息框中，单击“是”以将 Program 类的所有引用更改为 LINQReport。

- 3. 在“项目”菜单上，单击“添加引用”。在“添加引用”对话框中，单击“.NET”选项卡，选择 System.Data.Linq 程序集，然后单击“确定”。此程序集包含 LINQ to SQL 类型和特性。

- 4. 在代码和文本编辑器窗口中，将以下 using 语句添加到文件顶部的列表中：

```
using System.Data.Linq;
using System.Data.Linq.Mapping;
using System.Data.SqlClient;
```

- 5. 将 Order 实体类添加到 LINQReport.cs 文件中 LINQReport 类之后。使用 Table 特性标记 Order 类，如下所示：

```
[Table(Name = "Orders")]
public class Order
{
}
```

在 Northwind 数据库中，该表名为 Orders。请记住，使用单数名词作为实体类名称是常见做法，因为实体对象表示数据库中的一行。

- 6. 将此处显示为粗体的属性添加到 Order 类：

```csharp
[Table(Name = "Orders")]
public class Order
{
    [Column(IsPrimaryKey = true, CanBeNull = false)]
    public int OrderID { get; set; }
}
```

OrderID 列是 Northwind 数据库中此表的主键。

- 7. 将以下以粗体显示的属性添加到 Order 类：

```csharp
[Table(Name = "Orders")]
public class Order
{
    ...

    [Column]
    public string CustomerID { get; set; }

    [Column]
    public DateTime? OrderDate { get; set; }

    [Column]
    public DateTime? ShippedDate { get; set; }

    [Column]
    public string ShipName { get; set; }

    [Column]
    public string ShipAddress { get; set; }

    [Column]
    public string ShipCity { get; set; }

    [Column]
    public string ShipCountry { get; set; }
}
```

这些属性保存订单的客户 ID、订单日期和运输信息。在数据库中，所有这些列都允许空值，因此为 OrderDate 和 ShippedDate 属性使用 DateTime 类型的可空版本非常重要。（请注意，string 是引用类型，会自动允许空值。）请注意，LINQ to SQL 会自动将 SQL Server NVarChar 类型映射到 .NET Framework string 类型，并将 SQL Server dateTime 类型映射到 .NET Framework DateTime 类型。

- 8. 将以下 Northwind 类添加到 LINQReport.cs 文件中 Order 实体类之后：

```csharp
public class Northwind : DataContext
{
    public Table<Order> Orders;

    public Northwind(string connectionInfo)
        : base (connectionInfo)
    {
    }
}
```

Northwind 类是一个 DataContext 类，它基于 Order 实体类公开一个 Table 属性。在下一个练习中，你将使用此专用版本的 DataContext 类来访问数据库中的 Orders 表。

### 使用 LINQ to SQL 查询检索订单信息

- 1. 在 LINQReport 类的 Main 方法中，添加接下来显示为粗体的代码，该代码创建一个 Northwind 对象：

```
static void Main(string[] args)
{
    SqlConnectionStringBuilder builder = new SqlConnectionStringBuilder();
    builder.DataSource = ".\\SQLEXpress";
    builder.InitialCatalog = "Northwind";
    builder.IntegratedSecurity = true;

    Northwind northwindDB = new Northwind(builder.ConnectionString);
}
```

使用 SqlConnectionStringBuilder 对象构建的连接字符串与前一练习中的完全相同。northwindDB 对象使用此字符串连接到 Northwind 数据库。

- 2. 在上一步添加的代码之后，向 Main 方法添加 try/catch 块：

```
static void Main(string[] args)
{
    ...
    try
    {
        // You will add your code here in a moment
    }
    catch (SqlException e)
    {
        Console.WriteLine("Error accessing the database: {0}", e.Message);
    }
}
```

与使用普通 ADO.NET 代码时一样，如果在访问 SQL Server 数据库时发生错误，LINQ to SQL 会引发 SqlException。

- 3. 将 try 块中的注释替换为以下以粗体显示的代码：

```
try
{
    Console.Write("Please enter a customer ID (5 characters): ");
    string customerId = Console.ReadLine();
}
```

这些语句提示用户输入客户 ID，并将用户的响应保存在字符串变量 customerId 中。
