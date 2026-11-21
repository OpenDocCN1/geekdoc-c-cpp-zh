

使用完数据库后，关闭连接并释放正在使用的任何资源是良好的做法。

## 断开数据库连接并测试应用程序

- 1. 在 try 块的 while 循环后添加下一行所示的**粗体**语句：

```
try
{
    ...
    while(dataReader.Read())
    {
        ...
    }
    dataReader.Close();
}
```

此语句关闭 SqlDataReader 对象。使用完 SqlDataReader 对象后应始终将其关闭，因为在关闭之前，无法使用当前的 SqlConnection 对象运行更多命令。即使接下来的操作只是关闭 SqlConnection，这样做也被视为良好的做法。

> **注意** 如果使用 SQL Server 2008 激活多个活动结果集 (MARS)，则可以针对同一 SqlConnection 对象打开多个 SqlDataReader 对象并处理多组数据。MARS 默认处于禁用状态。要了解有关 MARS 以及如何激活和使用它的更多信息，请参阅 SQL Server 2008 联机丛书。

- 2. 在 catch 块之后添加以下 finally 块：

```
catch(SqlException e)
{
    ...
}
finally
{
    dataConnection.Close();
}
```

数据库连接是稀缺资源。需要确保在使用完它们后将其关闭。将此语句放在 finally 块中可保证即使发生异常，SqlConnection 也会被关闭；请记住，finally 块中的代码将在 catch 处理程序完成后执行。

提示 使用 finally 块的替代方法是将创建 SqlConnection 对象的代码包装在 using 语句中，如下面的代码所示。在 using 语句定义的块结束时，SqlConnection 对象会自动关闭，即使发生异常也是如此：

```
using (SqlConnection dataConnection = new SqlConnection())
{
    try
    {
        SqlConnectionStringBuilder builder = new SqlConnectionStringBuilder();
        ...
    }
    catch (SqlException e)
    {
        Console.WriteLine("Error accessing the database: {0}", e.Message);
    }
}
```

- 3. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

- 4. 在客户 ID 提示符处，键入客户 ID VINET，然后按 Enter。

SQL SELECT 语句将出现，随后显示该客户的订单，如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_576_0.png)

可以在控制台窗口中向上滚动以查看所有数据。完成后，按 Enter 键关闭控制台窗口。

- 5. 以非调试模式运行应用程序，然后在提示输入客户 ID 时键入 BONAP。

将出现一些行，但随后会发生错误，并显示一条消息为 "ReportOrders has stopped working" 的消息框。如果出现消息 "Do you want to send more information about the problem?"，请单击“取消”。

控制台窗口中将出现一条包含文本 "Unhandled Exception: System.Data.SqlTypes.SqlNullValueException: Data is Null. This method or property cannot be called on Null values" 的错误消息。

问题在于关系数据库允许某些列包含 null 值。null 值有点像 C# 中的 null 变量：它没有值，但如果尝试读取它，就会出错。在 Orders 表中，如果订单尚未发货，ShippedDate 列可以包含 null 值。还应注意，这是 SqlNullValueException，因此不会被 SqlException 处理程序捕获。

- 6. 按 Enter 关闭控制台窗口并返回到 Visual Studio 2010。

## 关闭连接

在许多旧应用程序中，可能会注意到一种趋势：应用程序启动时打开连接，并在应用程序终止之前不关闭连接。采用此策略的理由是，打开和关闭数据库连接是昂贵且耗时的操作。此策略影响了应用程序的可扩展性，因为运行应用程序的每个用户在应用程序运行期间都有一个打开的数据库连接，即使用户出去吃几个小时的午饭也是如此。大多数数据库限制它们允许的并发连接数量。（有时这是因为许可，但通常是因为每个连接都会消耗数据库服务器上并非无限的资源。）最终，数据库将达到可同时操作的用户数量限制。

大多数 .NET Framework 数据提供程序（包括 SQL Server 提供程序）都实现了连接池。数据库连接在池中创建并保留。当应用程序需要连接时，数据访问提供程序从池中提取下一个可用连接。当应用程序关闭连接时，它会返回到池中，并供下一个想要连接的应用程序使用。这意味着打开和关闭数据库连接不再是昂贵的操作。关闭连接并不会断开与数据库的连接；它只是将连接返回到池中。打开连接只是从池中获取一个已打开的连接。因此，不应比需要的时间更长地保持连接——需要时打开连接，使用完后立即关闭。

应注意，SqlCommand 类的 ExecuteReader 方法（用于创建 SqlDataReader）是重载的。可以指定 System.Data.CommandBehavior 参数，以便在关闭 SqlDataReader 时自动关闭 SqlDataReader 使用的连接，如下所示：

```
SqlDataReader dataReader =
dataCommand.ExecuteReader(System.Data.CommandBehavior.CloseConnection);
```

从 SqlDataReader 对象读取数据时，应检查正在读取的数据是否为 null。接下来将看到如何执行此操作。

## 处理 null 数据库值

- 1. 在 Report 类的 Main 方法中，将 while 循环体中的代码更改为包含 if ... else 块，如下面**粗体**所示：

```
while (dataReader.Read())
{
    int orderId = dataReader.GetInt32(0);
    if (dataReader.IsDBNull(2))
    {
        Console.WriteLine("Order {0} not yet shipped\n", orderId);
    }
    else
    {
        DateTime orderDate = dataReader.GetDateTime(1);
        DateTime shipDate = dataReader.GetDateTime(2);
        string shipName = dataReader.GetString(3);
        string shipAddress = dataReader.GetString(4);
        string shipCity = dataReader.GetString(5);
        string shipCountry = dataReader.GetString(6);
        Console.WriteLine(
            "Order {0}\nPlaced {1}\nShipped{2}\n" +
            "To Address {3}\n{4}\n{5}\n{6}\n\n", orderId, orderDate,
            shipDate, shipName, shipAddress, shipCity, shipCountry);
    }
}
```

if 语句使用 IsDBNull 方法来确定 ShippedDate 列（表中的第 2 列）是否为 null。如果为 null，则不会尝试获取它（或任何其他列，如果没有 ShippedDate 值，这些列也应为 null）；否则，将像以前一样读取并打印列。

- 2. 重新生成并运行应用程序。

- 3. 在提示时为客户 ID 键入 BONAP。

这次不会出现任何错误，但会收到一个包含尚未发货的订单的列表。

- 4. 应用程序完成后，按 Enter 并返回到 Visual Studio 2010。

## 使用 LINQ to SQL 查询数据库

在第 20 章“使用查询表达式查询内存中数据”中，你了解了如何使用 LINQ 检查内存中可枚举集合的内容。LINQ 提供查询表达式，这些表达式使用类似 SQL 的语法来执行查询并生成可逐步查看的结果集。不足为奇的是，你可以使用 LINQ 的扩展形式（称为 LINQ to SQL）来查询和操作数据库的内容。LINQ to SQL 构建在 ADO.NET 之上。LINQ to SQL 提供高度抽象，消除了你需要担心构建 ADO.NET Command 对象的详细信息、遍历 DataReader 对象返回的结果集或使用各种 GetXXX 方法逐列获取数据的必要。

## 定义实体类

在第 20 章中，你了解到使用 LINQ 要求要查询的对象必须是可枚举的；它们必须是实现 IEnumerable 接口的集合。LINQ to SQL 可以根据你定义的类（这些类直接映射到数据库中的表）创建其自身的对象可枚举集合。这些类称为实体类。连接到数据库并执行查询时，LINQ to SQL 可以检索查询识别的数据，并为每个获取的行创建一个实体类实例。

解释 LINQ to SQL 的最佳方法是查看示例。Northwind 数据库中的 Products 表包含有关 Northwind Traders 销售的各种产品的不同方面的信息。你在本章第一个练习中运行的 instnwnd.sql 脚本包含一个 CREATE TABLE 语句，其外观类似于此（已省略一些列、约束和其他详细信息）：

```
CREATE TABLE "Products" (
"ProductID" "int" NOT NULL ,
"ProductName" nvarchar (40 ) NOT NULL ,
"SupplierID" "int" NULL ,
"UnitPrice" "money" NULL,
CONSTRAINT "PK_Products" PRIMARY KEY CLUSTERED ("ProductID"),
CONSTRAINT "FK_Products_Suppliers" FOREIGN KEY ("SupplierID")
REFERENCES "dbo"."Suppliers" ("SupplierID")
)
```

可以像这样定义与 Products 表对应的实体类：

```
[Table(Name = "Products")]
public class Product
{
    [Column(IsPrimaryKey = true, CanBeNull = false)]
    public int ProductID { get; set; }

    [Column(CanBeNull = false)]
    public string ProductName { get; set; }
```

