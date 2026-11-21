

## 4. 在刚才输入的代码后键入此处以粗体显示的语句：

```
try
{
    ...
    var ordersQuery = from o in northwindDB.Orders
        where Shipping.Equals(o.CustomerID, customerID)
        select o;
}
```

此语句定义了将检索指定客户订单的 LINQ to SQL 查询。

## 5. 在上一步中添加的代码后，键入此处以粗体显示的 foreach 语句和 if...else 块：

```
try
{
    ...
    foreach (var order in ordersQuery)
    {
        if (order.ShippedDate == null)
        {
            Console.WriteLine("Order {0} not yet shipped\n\n", order.OrderID);
        }
        else
        {
            // Display the order details
        }
    }
}
```

foreach 语句遍历客户的订单。如果数据库中 ShippedDate 列的值为 null，则 Order 实体对象中的相应属性也为 null，然后 if 语句输出一条合适的消息。

## 6. 将前一步中添加的 if 语句 else 部分中的注释替换为此处以粗体显示的代码：

```
if (order.ShippedDate == null)
{
    ...
}
else
{
    Console.WriteLine("Order: {0}\nPlaced: {1}\nShipped: {2}\n" +
        "To Address: {3}\n{4}\n{5}\n{6}\n\n", order.OrderID,
        order.OrderDate, order.ShippedDate,
        order.ShipName, order.ShipAddress, order.ShipCity,
        order.ShipCountry);
}
```

## 7. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

8. 在显示消息“请输入客户 ID（5 个字符）；”的控制台窗口中，键入 VINET。

应用程序应显示该客户的订单列表。应用程序完成后，按 Enter 返回到 Visual Studio 2010。

9. 再次运行应用程序。这次在提示输入客户 ID 时键入 BONAP。

该客户的最后一笔订单尚未发货，并且 ShippedDate 列包含 null 值。验证应用程序是否检测并处理了此 null 值。

应用程序完成后，按 Enter 返回到 Visual Studio 2010。

在本章中，您已了解 LINQ to SQL 用于从数据库查询信息的基本元素。LINQ to SQL 具有许多您可以在应用程序中使用的其他功能，包括修改数据和更新数据库的功能。您将在下一章中简要了解 LINQ to SQL 的这些方面。

- 如果要继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 26 章。

- 如果要立即退出 Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果看到“保存”对话框，请单击“是”并保存项目。

## 第 25 章快速参考

| 要执行的操作 | 操作方法 |
| :--- | :--- |
| 使用 ADO.NET 连接到 SQL Server 数据库 | 创建 SqlConnection 对象，使用指定要使用的数据库的详细信息设置其 ConnectionString 属性，并调用 Open 方法。 |
| 使用 ADO.NET 创建并执行数据库查询 | 创建 SqlCommand 对象。将其 Connection 属性设置为有效的 SqlConnection 对象。将其 CommandText 属性设置为有效的 SELECT 语句。调用 ExecuteReader 方法运行查询，并创建 SqlDataReader 对象。 |
| 使用 ADO.NET SqlDataReader 对象获取数据 | 使用 IsDBNull 方法确保数据不为 null。如果数据不为 null，请使用相应的 GetXXX 方法（例如 GetString 或 GetInt32）检索数据。 |
| 定义实体类 | 为每个列定义带有公共属性的类。在类定义前加上 Table 特性，指定基础数据库中表的名称。为每个属性加上 Column 特性，并指定指示数据库中相应列的名称、类型和可空性的参数。 |
| 使用 LINQ to SQL 创建并执行查询 | 创建 DataContext 对象，并为数据库指定连接字符串。基于要查询的表对应的实体类创建 Table 集合。定义一个 LINQ to SQL 查询，该查询标识要从数据库检索的数据并返回实体的可枚举集合。遍历可枚举集合以检索每行的数据并处理结果。 |

## 使用实体框架和数据绑定显示和编辑数据

完成本章后，您将能够：

- 使用 ADO.NET 实体框架生成实体类。
- 在 Microsoft Windows Presentation Foundation (WPF) 应用程序中使用数据绑定来显示和维护从数据库检索的数据。
- 使用实体框架更新数据库。
- 检测并解决多个用户所做的冲突更新。

在第 25 章“查询数据库中的信息”中，您了解了使用 Microsoft ADO.NET 和 LINQ to SQL 执行数据库查询的基础知识。LINQ to SQL 的主要目的是为 Microsoft SQL Server 提供 LINQ 接口。但是，LINQ to SQL 使用的基础模型是可扩展的，一些第三方供应商已构建可访问不同数据库管理系统的数据提供程序。

Visual Studio 2010 还提供了一种名为实体框架的技术，您可以使用它来查询和操作数据库。但是，与 LINQ to SQL 生成与数据库结构紧密相似的代码不同，您可以使用实体框架生成名为实体数据模型的数据库逻辑模型，并针对该逻辑模型编写代码。通过使用实体框架，您可以构建将逻辑模型中的项目（或实体）映射到数据库物理表的类。此映射层可以帮助保护您的应用程序免受日后可能发生的数据库结构变化的影响，还可以用于提供一定程度的独立性，使其不依赖于用于实现数据库的技术。例如，您可以构建一个使用实体框架访问 Oracle 数据库中数据的应用程序，以后将数据库迁移到 SQL Server。您的应用程序中的逻辑不应需要更改；您只需更新映射层中逻辑实体的实现方式即可。

实体框架可以与一种名为 LINQ to Entities 的 LINQ 变体一起使用。通过使用 LINQ to Entities，您可以通过 LINQ 语法通过实体对象模型查询和操作数据。

在本章中，您将学习如何使用实体框架生成逻辑数据模型，然后编写使用数据绑定通过该模型显示和修改数据的应用程序。

> **注意** 本章仅简要介绍实体框架和 LINQ to Entities。有关详细信息，请参阅 Microsoft Visual Studio 2010 随附的文档，或访问 Microsoft 网站上的 ADO.NET 实体框架页面 http://msdn.microsoft.com/en-us/library/bb399572(VS.100).aspx。

### 将数据绑定与实体框架一起使用

您首次在 WPF 应用程序中接触数据绑定的概念是在第 24 章“执行验证”中，当时您使用此技术将 WPF 窗体上控件的属性与类实例中的属性相关联。您可以采用类似策略，将控件属性绑定到实体对象，以便使用图形用户界面显示和维护存储在数据库中的数据。但是，首先，您需要定义映射到数据库表的实体类。

在第 25 章中，您使用 LINQ to SQL 构建了一系列实体类和上下文类。实体框架的运行方式类似但更广泛，您在第 25 章中学习的许多概念仍然适用。实体框架提供 ADO.NET 实体数据模型模板和向导，可从数据库生成实体类。（您也可以手动定义实体模型并使用它来创建数据库。）实体框架还生成一个自定义上下文类，您可以使用它来访问实体并连接到数据库。

在第一个练习中，您将使用 ADO.NET 实体数据模型模板为 Northwind 数据库中管理产品和供应商生成数据模型。

> **重要** 本章中的练习假设您已创建并填充了 Northwind 数据库。有关详细信息，请参阅第 25 章“创建数据库”部分中的练习。

