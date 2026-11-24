

![](img/bf92d391bea708e23aaa0fb3cdafba5b_373_0.png)

### 图 6.40: 已重命名的引用条目

### 清单 6.26: 调用 Primes 客户端

```
private void cmdGet_Click(object sender, EventArgs e)
{
    Primes.Primes refPrimes = new Primes.Primes();

    lbFloorPrime.Text =
        refPrimes.GetFloorPrime(
        int.Parse(txtTarget.Text).ToString());
}
```

我们已经看到，为了向服务提交一个整数并接收返回的一个质数，需要传输多少 SOAP 文本。

我们的第二个窗体创建 DataSupplier 类的实例，并通过调用其 GetNorthwindData 方法检索数据集。数据集中的 Category 表被分配给数据网格的 DataSource 属性。如清单 6.27 所示，代码比第一个窗体的代码更简单，但正如我们已知，客户端和服务器之间传输的字节数要大得多。图 6.31 显示了结果。

### 清单 6.27: 调用 DataSupplier 客户端

```
private void FormData_Load(object sender, EventArgs e)
{
    DataSupplier.DataSupplier refDataSupplier =
        new DataSupplier.DataSupplier();
    dgridNorthwind.DataSource =
    refDataSupplier.GetNorthwindData().Tables["Categories"];
}
```

**注意**

因此，在本节中，我们已经了解了 Web 服务的优点和缺点。如果您需要提供需要少量数据交换的功能，Web 服务是一个不错的选择。如果您计划定期与服务器机器交换大型数据集，Web 服务则不是一个好的选择；下一章中介绍的 SQL Server 合并复制和远程数据访问技术可能是更好的选择。

## 6.6 结论

我们现在已完成对 ADO.NET 编程的介绍。我们从内存驻留数据库（即数据集及其包含的对象）开始，接着讨论了 SQL Server CE 数据库和 SQL Server 数据库。我们介绍了检索、呈现和更新这些数据库中信息的各种技术，强调了两层和三层方法。最后，我们探讨了 Web 服务作为从远程服务器检索数据（包括整个数据集）的一种方式。

但很少有移动应用程序能孤立存在。更常见的是依赖外部数据的应用程序——而外部世界正在迅速变化。在下一章中，我们将探讨如何在移动应用程序和 SQL Server 之间传输数据。

## 7 LINQ

.NET 3.5 引入了 LINQ，这是一种操作对象集合的机制。本章展示了如何使用 LINQ 功能（如选择、排序、筛选和聚合）来简化数据的检索、显示、修改和持久化。

### 7.1 概述

当关系数据库管理系统（DBMS）在 20 世纪 70 年代首次出现时，帮助其获得普遍接受的功能之一就是 SQL，即结构化查询语言。在 SQL 出现之前，所有数据都是以编程方式从 DBMS 中检索的。例如：

查找此文件中此列具有此值的记录，然后遍历此记录链，直到找到具有该列该值的记录，然后将该记录添加到临时记录文件中。完成后，对临时文件进行排序。

这种（当时新颖的）向 DBMS 请求所需数据而无需编程检索的概念，很快被用户和开发人员广泛采用。如下所示的代码很快成为从一组记录中请求选择性、关联性、有序数据的首选方法：

```
SELECT x.ColA, x.ColB, z.ColC
FROM TableX x
JOIN TableZ z
ON z.ColA = x.ColA
WHERE z.ColC = "MS"
AND x.ColD > 44
ORDER BY x.ColDesc, z.ColF
```

.NET 3.5 版——无论是在桌面还是设备上——通过语言集成查询（LINQ）将此功能扩展到客户端。LINQ 使客户端程序能够通过调用镜像此 SQL 功能的对象方法来查询对象集，例如 DataRow 的表、Customer 的字典或包含 PurchaseOrder 元素的 XML 文档。客户端数据可以使用 LINQ 的标准查询运算符进行选择、筛选、关联、聚合和排序；这些运算符的名称反映了其 SQL 等价物——Select、Where、Join、Sum、OrderBy 以及更多。

许多桌面程序员将 LINQ 视为简化关系数据库访问的工具。虽然这对桌面来说是正确的，但正如我们很快将解释的，对于 .NET 紧凑框架则不然。随着本章及其示例程序的展开，重点将放在 LINQ 作为对象集操作器对设备应用程序带来的巨大好处上，无论是数据对象数组还是业务对象集合。

从对象集中执行选择的 LINQ 代码可能像下面这样简单：

```
myList
.Where(order => order.CustomerID == "BERGS")
.Select(order => order);
```

上述代码将从一组对象中提取 BERGS 条目，每个对象都有一个 CustomerId 属性。请注意，这三行是一条 C# 语句，如果不是因为页面宽度限制，我们本可以将其放在一行上。

此外，LINQ 提供了一种替代语法，允许您以同样的方式进行选择：

```
from order in myList
where order.CustomerID == "BERGS"
select order;
```

习惯于“.”表示法的面向对象程序员可能更喜欢前一种风格，而数据库程序员则倾向于后者。在本书的大部分内容中，我们将使用第一种风格，仅仅是因为我们想强调 LINQ 作为对象集操作器，但我们会定期展示两种风格，因为我们不想暗示一种风格比另一种更好。

虽然前面的示例非常简单，但 LINQ 语句可能像清单 7.1 中所示的那样复杂。

### 清单 7.1: 长而复杂的 LINQ 查询

```
cbxOrders.DisplayMember = "Text";
cbxOrders.ValueMember = "Id";
cbxOrders.DataSource =
(
    employee.Orders
    .Where(order =>
    (OrderEntry.Data.IsActive(order.objectState)))
    .OrderBy(active =>
    active.parentCustomer.CompanyName)
    .ThenByDescending(active => active.NetValue)
    .ThenByDescending(active => active.OrderDate)
    .Select(sorted =>
    new
    {
        Id = sorted.OrderID,
        Text =
        sorted.parentCustomer.CustomerID
        + " - "
        + sorted.NetValue.ToString("c")
        .PadLeft(9).Substring(0, 9)
        + " - "
        + sorted.OrderDate
        .ToString("dd-MMM-yy")
    })
)
.ToList();
```

清单 7.1 中的代码来自本章的一个示例程序。它执行以下操作：

- 1. 从 employee.Orders 引用的 Orders 字典对象中提取所有活动订单
- 2. 将它们按客户序列排序，在同一客户内按净值降序排列，在同一净值内按订单日期降序排列
- 3. 将每个订单转换为一个未命名类的对象，该对象包含
  - a. 名为 Id 的订单 ID 属性
  - b. 一个名为 Text 的新属性，它是客户 ID、净值和订单日期属性的串联
- 4. 将该集合转换为 List
- 5. 将该 List 分配给 ComboBox 的数据源属性，以便可以轻松确定用户随后选择的订单的 OrderID

清单 7.2 显示了清单 7.1 中所示语句的替代语法。

### 清单 7.2: 相同的 LINQ 查询—替代语法

```
cbxOrders.DisplayMember = "Text";
cbxOrders.ValueMember = "Id";
cbxOrders.DataSource =
    (from order in employee.Orders
    where AppData.IsActive(order.objectState)
    orderby order.parentCustomer.CompanyName,
            order.NetValue descending,
            order.OrderDate descending
    select new
    {
        Id = order.OrderID,
        Text = String.Format("{0} - {1} - {2}",
                                     order.parentCustomer.CustomerID,
                                     order.NetValue.ToString("c").PadLeft(9).Substring(0, 9),
                                     order.OrderDate.ToString("dd-MMM-yy"))
    }).ToList();
```

任何初次接触 LINQ 的人，只要看一眼清单 7.1 或清单 7.2 中的代码，都会意识到在开始编程之前，有必要了解这些 LINQ 方法及其语法的更多信息。但我们需要从比 LINQ 本身更早的地方开始我们的 LINQ 编程讨论。由于 LINQ 提供了对对象集的操作，我们必须确保了解 .NET 提供的集合类以及 LINQ 构建所依赖的那些类的具体功能。

### 7.1.1 .NET 中的集合类

.NET 集合类分为多种不同的组，例如数组与集合，或泛型集合类与专用集合

