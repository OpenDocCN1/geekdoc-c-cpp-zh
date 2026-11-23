

```
Console.ReadLine();
            }
        }
```

在这种情况下，使用默认的 DataContext 对象，并将 Northwind SQL Server Express 数据库的连接字符串作为参数传入。然后使用 GetTable<TEntity>() 方法填充类型为 Customer 的 Table 类。对于此示例，GetTable<TEntity>() 操作使用你自定义的 Customer 类：

```
dc.GetTable<Customer>();
```

发生的情况是，LINQ to SQL 使用 DataContext 对象代你向 SQL Server 数据库发出查询，并将返回的行作为强类型的 Customer 对象获取。这样你就可以遍历 Table 对象集合中的每个 Customer 对象，并获取所需的信息，如这里的 Console.WriteLine() 语句所示：

```
foreach (Customer item in myCustomers)
    {
        Console.WriteLine("{0} | {1}",
            item.CompanyName, item.Country);
    }
```

在控制台应用程序中运行此代码会产生以下结果：

```
SELECT [t0].[CustomerID], [t0].[CompanyName], [t0].[ContactName],
    [t0].[ContactTitle], [t0].[Address], [t0].[City], [t0].[Region],
    [t0].[PostalCode], [t0].[Country], [t0].[Phone], [t0].[Fax]
FROM [Customers] AS [t0]
-- Context: SqlProvider(Sql2005 Model: AttributedMetaModel Build: 4.0.21006.1

Alfreds Futterkiste | Germany
Ana Trujillo Emparedados y helados | Mexico
Antonio Moreno Taquería | Mexico
Around the Horn | UK
Berglunds snabbköp | Sweden

// Output removed for clarity

Wartian Herkku | Finland
Wellington Importadora | Brazil
White Clover Markets | USA
Wilman Kala | Finland
wolski Zajazd | Poland
```

## 限制查询调用的列

你会注意到查询检索了 Customer 类文件中指定的每一列。如果移除不需要的列，则可以拥有如下所示的新 Customer 类文件：

```
using System.Data.Linq.Mapping;

namespace ConsoleApplication1
{
    [Table(Name = "Customers")]
    public class Customer
    {
        [Column(IsPrimaryKey = true)]
        public string CustomerID { get; set; }
        [Column]
        public string CompanyName { get; set; }
        [Column]
        public string Country { get; set; }
    }
}
```

代码片段 Customer.cs

在此示例中，我移除了应用程序未使用的所有列。现在，如果你运行控制台应用程序并查看生成的 SQL 查询，将看到以下结果：

```
SELECT [t0].[CustomerID], [t0].[CompanyName], [t0].[Country]
FROM [Customers] AS [t0]
```

你可以看到，查询到 Customers 表时仅使用了 Customer 类中定义的三个列。

CustomerID 属性很有趣，因为你可以通过 Column 特性中的 IsPrimaryKey 设置来指示该列是表的主键。该设置采用布尔值，在此示例中，它被设置为 true。

## 使用列名

列的另一个重要点是，你在 Customer 类中定义的属性名称需要与数据库中使用的名称相同。例如，如果将 CustomerID 属性的名称更改为 MyCustomerID，则在尝试运行控制台应用程序时会出现以下异常：

```
System.Data.SqlClient.SqlException was unhandled
  Message="Invalid column name 'MyCustomerID'."
  Source=".Net SqlClient Data Provider"
  ErrorCode=-2146232060
  Class=16
  LineNumber=1
  Number=207
  Procedure=""
  Server=".\\pipe\\5E2E37-1AF9-44\\tsql\\query"
```

为了解决这个问题，你需要在自定义的 Customer 类中定义列的名称。你可以通过使用 Column 特性来实现，如下所示：

```
[Column(IsPrimaryKey = true, Name = "CustomerID")]
public string MyCustomerID { get; set; }
```

与 Table 特性类似，Column 特性包含一个 Name 属性，允许你指定列在 Customers 表中显示的名称。

这样做将生成如下所示的查询：

```
SELECT [t0].[CustomerID] AS [MyCustomerID], [t0].[CompanyName], [t0].[Country]
FROM [Customers] AS [t0]
```

这也意味着你现在需要使用新名称 MyCustomerID 来引用该列（例如，item.MyCustomerID）。

## 创建你自己的 DataContext 对象

现在，使用原生的 DataContext 对象可能不是最佳方法，相反，你会发现通过创建自己的 DataContext 类可以拥有更多控制权。要完成此任务，请创建一个名为 MyNorthwindDataContext.cs 的新类，并使该类继承自 DataContext。你的类的最简单形式如下所示：

```
using System.Data.Linq;

namespace ConsoleApplication1
{
    public class MyNorthwindDataContext : DataContext
    {
        public Table<Customer> Customers;

        public MyNorthwindDataContext() :
            base(@"Data Source=.\SQLEXPRESS;
        AttachDbFilename=|DataDirectory|\NORTHWND.MDF;
        Integrated Security=True;User Instance=True")
        {
        }
    }
}
```

代码片段 MyNorthwindDataContext.cs

在此处，类 MyNorthwindDataContext 继承自 DataContext，并提供你之前创建的 Customer 类的 Table<Customer> 对象实例。构造函数是此类的另一个要求。此构造函数使用 base 来初始化对对象的新实例的引用，该引用指向一个文件（在此例中为 SQL 数据库文件的连接）。

现在使用你自己的 DataContext 对象，允许你将应用程序中的代码更改为以下内容：

```
using System;
using System.Data.Linq;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main()
        {
            MyNorthwindDataContext dc = new MyNorthwindDataContext();
            Table<Customer> myCustomers = dc.Customers;

            foreach (Customer item in myCustomers)
            {
                Console.WriteLine("{0} | {1}",
                    item.CompanyName, item.Country);
            }

            Console.ReadLine();
        }
    }
}
```

代码下载 ConsoleApplication1.sln

通过创建 MyNorthwindDataContext 对象的实例，你现在允许该类管理与数据库的连接。你还会注意到，现在你可以通过 dc.Customers 语句直接访问 Customer 类。

> 请注意，本章提供的示例被视为精简示例，因为它们不包含构建应用程序时通常会包含的所有错误处理和日志记录。这样做仅是为了说明本章讨论的要点，仅此而已。

## 自定义对象和 O/R 设计器

除了在自己的 .cs 文件中构建自定义对象，然后将该类绑定到你构建的 DataContext 之外，你还可以使用 Visual Studio 2010 中的 O/R 设计器来构建类文件。以这种方式使用 Visual Studio 时，它会代你创建相应的 .cs 文件，但通过使用 O/R 设计器，你还将拥有类文件及任何建立的可能关系的可视化表示。

查看 .dbml 文件的设计器视图时，你会注意到工具箱中有三个项目。这些项目是 Class、Association 和 Inheritance。

为此示例，从工具箱中获取 Class 对象并将其拖放到设计图面上。你将看到如图 56-7 所示的通用类图像。

![](img/70ec1e507fa16a933b9a183760a019c9_1808_0.png)

从此处，你现在可以单击 Class1 名称并将此类重命名为 Customer。在名称旁边右键单击可让你从提供的菜单中选择“添加属性”来向类文件添加属性。对于此示例，为 Customer 类提供三个属性——CustomerID、CompanyName 和 Country。如果你突出显示 CustomerID 属性，则可以从 Visual Studio 的“属性”对话框中配置该属性，并将主键设置从 False 更改为 True。你还希望突出显示整个类并转到“属性”对话框，将 Source 属性更改为 Customers，因为这是此 Customer 对象需要使用的表的名称。完成所有这些后，你将拥有如图 56-8 所示的类的可视化表示。

![](img/70ec1e507fa16a933b9a183760a019c9_1808_1.png)

如你从这张图中所见，CustomerID 属性在名称旁边正确地带有主键图标表示。设置好此项后，你可以展开 Northwind.dbml 文件旁边的加号，你将在此处找到三个文件——Northwind.dbml.layout、Northwind.designer.cs 和 Northwind.dbml.diagram。Northwind.dbml.layout 文件是一个 XML 文件，可帮助 Visual Studio 显示 O/R 设计器中的可视化表示。最重要的文件是 Northwind.designer.cs。这是代你创建的类数据文件。打开此文件时，你可以看到 Visual Studio 为你创建的内容。

首先，你将在页面代码中找到 Customer 类文件：

```
[Table(Name="Customers")]
public partial class Customer : INotifyPropertyChanging,
                                         INotifyPropertyChanged
{
    // Code removed for clarity
}
```

Customer 类是你在设计器中提供的类的名称。该类带有 Table 特性，并提供名为 Customers 的名称值，因为这是此对象在连接到 Northwind 数据库时需要使用的数据库名称。

在 Customer 类中，你将找到定义的三个属性。此处仅展示其中一个属性——CustomerID：

```
[Column(Storage="_CustomerID", CanBeNull=false, IsPrimaryKey=true)]
public string CustomerID
{
    get
    {
        return this._CustomerID;
    }
    set
{
```

