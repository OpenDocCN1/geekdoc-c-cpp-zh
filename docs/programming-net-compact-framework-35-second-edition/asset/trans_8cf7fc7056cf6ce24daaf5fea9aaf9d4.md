

```
AS
BEGIN
    SET NOCOUNT ON;
    SELECT *
    FROM dbo.Employees
    WHERE EmployeeID = @EmployeeID
    SELECT *
    FROM dbo.Customers
    SELECT *
    FROM dbo.Products
    SELECT *
    FROM dbo.Orders
    WHERE EmployeeID = @EmployeeID
    SELECT *
    FROM dbo.[Order Details]
    WHERE OrderID IN
    ( SELECT OrderID
    FROM dbo.Orders
    WHERE EmployeeID = @EmployeeID )
END
GO
```

此存储过程检索的信息，当加载到应用程序的内存空间中时，会生成图 7.2 所示的应用程序数据结构。在本章中，无论这些数据是存储在数据集中的数据表内，还是包含在父级 XML 可序列化对象中的业务对象集合里，我们都将此数据称为应用程序数据。

在应用程序中，从 [Order Details] 表检索的数据将以单词名 Details 来标识。本书作者对在对象名称中使用空格持有强烈的、且并非正面的看法。

既然服务器端存储过程已就绪，我们现在将注意力转向客户端应用程序以及接收和处理数据所需的代码。我们从 LINQ to Datasets 版本开始。由于将使用 LINQ to Datasets，我们可以将示意图做得更具体一些，如图 7.3 所示。

![](img/2f1aa64dd495785f02701c4a6de4cd61_386_0.png)

## 应用程序图

![](img/2f1aa64dd495785f02701c4a6de4cd61_386_1.png)

### 7.2.1 LINQ to Datasets

如同在第 6 章 ADO.NET 编程中所做的那样，我们将使用 DataAdapter 对象从存储过程接收数据并将其放入数据集中。但这次，我们的存储过程包含五条 SELECT 语句。因此，适配器需要在数据集中生成五个表，并分别用不同 SELECT 语句的结果填充每个表。在执行适配器的 Fill 方法之前，我们需要告诉适配器为数据集中的每个表指定什么名称。我们无需告诉适配器使用了哪些数据源表，因为适配器会根据多条 SELECT 命令输出中的每个传入结果集，分别以 Table、Table1、Table2 等名称来识别，而不考虑底层数据库表的名称。

我们通过向适配器的 TableMappings 集合添加条目，将希望适配器为每个数据表指定的名称与传入的结果集（Table、Table1、Table2 等）进行匹配。在我们的情况中，需要五个条目，如下面的代码片段所示：

```
dapt.TableMappings.Add("Table", "Employees");
dapt.TableMappings.Add("Table", "Customers");
dapt.TableMappings.Add("Table", "Products");
dapt.TableMappings.Add("Table", "Orders");
dapt.TableMappings.Add("Table4", "Details");
```

清单 7.4 提供了完成以下四项任务所需的完整代码。

- 1. 创建一个空的 Dataset。
- 2. 创建连接、命令和适配器对象。
- 3. 设置 TableMappings 集合。
- 4. 检索数据并将其加载到数据集中。

connectionString 和 employeeID 将传递到包含该代码的函数中。生成的 DataSet 具有图 7.4 所示的结构，并且是此版本应用程序的应用程序数据对象。为了使我们应用程序的三个版本尽可能一致，我们将始终将对应用程序数据对象的引用放置在 Program 类中名为 AppData 的静态字段中。在此版本中，数据集即为应用程序数据对象。

清单 7.4 中的代码不包含任何 LINQ 语句，因为它只是将数据从远程数据库加载到设备上的数据集中。只有在将数据放入数据集之后，我们才会开始使用 LINQ 来操作这些数据。

![](img/2f1aa64dd495785f02701c4a6de4cd61_388_0.png)

图 7.4：数据集的结构

## 清单 7.4：加载多表数据集的客户端代码

```
DataSet dsEmployee = new DataSet();
SqlDataAdapter dapt;

SqlConnection conn =
    new SqlConnection(connectionString);
SqlCommand cmd = conn.CreateCommand();
cmd.Parameters.AddWithValue("@Return", 0);
cmd.Parameters[0].Direction =
    ParameterDirection.ReturnValue;

dapt = new SqlDataAdapter(cmd);

dapt.SelectCommand.CommandType =
    CommandType.StoredProcedure;
dapt.SelectCommand.CommandText =
    "dbo.procGetEmployee";
dapt.SelectCommand.Parameters
    .AddWithValue("@EmployeeID", employeeID);
dapt.TableMappings.Add("Table", "Employees");
dapt.TableMappings.Add("Table2", "Customers");
dapt.TableMappings.Add("Table3", "Products");
dapt.TableMappings.Add("Table4", "Orders");
dapt.TableMappings.Add("Table5", "Details");

dapt.Fill(dsEmployee);
```

一旦获得数据，我们就需要将其显示给用户。LINQ 的功能正是在此处开始发挥作用。例如，考虑一个名为 FormEmployee 的窗体，它允许员工选择要处理的订单。该窗体必须在 ComboBox 中显示订单下拉列表。组合框对于每个列出的项目需要两个信息：作为项目标识键的值，以及要显示给用户的文本值。

不幸的是，Orders 数据表中没有我们希望显示的单个列，也没有单个列包含我们希望用户看到的所有信息。我们希望向用户显示字段的组合。这是一种常见需求。开发人员有多少次需要显示一个下拉列表，列出来自某个表中的人员，该表有 FirstName 和 LastName 列但没有 FullName 列——或者在此示例中，需要将客户 ID、订单日期和净值组合到列表中？

多亏了 LINQ——在 Visual Studio 的 IntelliSense 的帮助下——我们编写了清单 7.5 中的代码，以将 Orders 数据表中的行绑定到组合框。结果如图 7.5 所示。

## 清单 7.5：客户端用户界面代码

```
```csharp
cbxOrders.DisplayMember = "Text";
cbxOrders.ValueMember = "Id";
cbxOrders.DataSource =
(
    employeeOrders
    .OrderBy(order => order.parentCustomer.CompanyName)
    .ThenByDescending(order => order.NetValue)
    .ThenByDescending(order => order.OrderDate)
    .Select(sorted =>
    new
    {
        Id = sorted.OrderID,
        Text = sorted.parentCustomer.CustomerID
        + " - "
        + sorted.NetValue.ToString("c")
        .PadLeft(9).Substring(0, 9)
        + " - "
        + sorted.OrderDate
        .ToString("dd-MMM-yy")
    }))
.ToList();
```
```

再次提醒读者，一种替代语法（即查询表达式语法）已在清单 7.2 中展示。

在代码中，通过一条语句，我们从数据表生成了一个排序后的对象列表，这些对象属于在语句开始时不存在的类。我们在语句本身中定义了该类，即一个包含 Id 和 Text 属性的类。数据表中的每一行都用于创建该新类的一个对象，

![](img/2f1aa64dd495785f02701c4a6de4cd61_390_0.png)

图 7.5：在智能设备屏幕上显示的 LINQ 查询结果

并且该对象被放入一个新集合中，随后该集合被转换为 System.Collections.Generic.List 对象并绑定到组合框。

与任何与编程相关的事物一样，括号的位置至关重要。如果出现在 ToList 之前的那个括号出现在其之后，该语句将无法编译。创建新对象集合所涉及的步骤必须完整指定，然后该集合才能转换为 List。

关于 ToList 运算符还必须说明一点：即它在此 LINQ 语句中存在是为了满足 DataSource 的需求，而不是 LINQ 的需求。也就是说，Select 运算符生成一个实现 IEnumerable 的集合。如果只需要一个可枚举集合，ToList 就不会成为语句的一部分。但是，ComboBox 的 DataSource 需要一个实现 IList 而非 IEnumerable 的集合，因此需要最后一步将可枚举集合转换为可列表化的集合。

我们还对行进行了排序，不是在数据表内部，而是针对输出。一些开发人员可能会说：“没什么大不了的。数组和许多集合类一直都能对其包含的对象进行排序。” 这是事实，但那种排序与 LINQ 排序之间存在巨大差异。以前的集合排序要求用于比较的字段的确定必须由被排序的对象或第三个支持对象来做出，并且这些对象必须实现 IComparer 或 IComparable 接口。在 LINQ 排序中，我们在语句本身中指定排序条件，正如我们在本章前面提到的，这些条件可以在运行时定义和修改。

