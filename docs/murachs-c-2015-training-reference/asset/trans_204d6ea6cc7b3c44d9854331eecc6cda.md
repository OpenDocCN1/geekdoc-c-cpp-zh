

## 改变应用程序获取发票数据的方式

- 4. 删除绑定导航器工具栏以及保存按钮 Click 事件的事件处理程序，并注释掉窗体加载事件处理程序中用于填充 Customers 表的代码。接下来，使用图 19-4 中的过程创建名为 FillByCustomerID 的参数化查询，用于获取特定 CustomerID 的客户数据。然后，运行窗体并使用类似 10 和 20 的客户 ID，查看客户数据和发票数据的显示方式。

- 5. 使用图 19-9 和 19-10 中的过程，禁用 DataGridView 控件中行的添加、编辑和删除，删除 CustomerID 列，将 InvoiceID、SalesTax 和 Shipping 列的宽度设置为 80，并修改列标题中的文本。然后，为 InvoiceDate 列设置格式，使其显示方式如图 19-13 所示。接下来，将 ProductTotal、SalesTax、Shipping 和 InvoiceTotal 列的格式设置为带 2 位小数的数值，并将其 Alignment 属性设置为 MiddleRight。现在，运行应用程序以确保一切正确。

## 完成应用程序

- 6. 检查窗体加载事件处理程序的代码。在那里，你可以看到窗体加载时 Invoices 表中的所有行都会加载到数据集中。然后，每次 CustomerID 更改时，特定 CustomerID 的数据行就会在 DataGridView 控件中显示。对于某些应用程序这可能没问题，但如果数据集中有数千行发票，这可能效率低下。

- 7. 要更改此工作方式，请为 DataGridView 控件创建名为 FillByCustomerID 的参数化查询，用于获取特定 CustomerID 的发票行，并删除生成的 ToolStrip 和事件处理程序。然后，修改 FillByCustomerIDToolStripButton 的 Click 事件事件处理程序中的代码，使其如图 19-15 所示（但无需处理错误处理代码）。

- 8. 删除此窗体的加载事件处理程序。然后，再次测试应用程序。它应该与之前的工作方式相同，但现在数据集的 Invoices 表中仅包含所选客户的发票行。

- 9. 此时，你已拥有应用程序的原型，并且应该已经了解了使用数据源和数据集构建应用程序的许多知识。现在，如果你想完成此应用程序，只需：(1) 为窗体添加错误处理代码，以及 (2) 确保窗体及所有控件的所有属性都已正确设置。

## 如何使用 ADO.NET 编写自己的数据访问代码

在过去两章中，你学习了如何使用数据源开发数据库应用程序。执行此操作时，Visual Studio 会生成所需的 ADO.NET 对象。这样，你可以使用最少的代码开发数据库应用程序。

现在，你将学习如何通过代码创建和使用 ADO.NET 对象。这样，你可以通过将 ADO.NET 代码放在数据库类中，将数据访问代码与表示代码分开。这些类通常可重复使用，并可以使你的应用程序更易于阅读和维护。

- **如何使用连接和命令** .........638
  - 如何创建和使用连接 .........638
  - 如何创建和使用命令.............640
- **如何创建和使用参数** ............642
  - 如何在 SQL 语句中使用参数............642
  - 如何创建参数 ........................644
  - 如何使用参数 .....................646
- **如何执行命令** ...........................648
  - 如何创建和使用数据读取器........648
  - 如何执行返回单个值的查询..650
  - 如何执行操作查询 ...................650
- **使用命令的客户维护应用程序**....................................652
  - 用户界面 ..............................652
  - 业务类和数据库类的类图....654
  - CustomerDB 类的代码 ...............656
  - StateDB 类的代码...................662
  - MMABooksDB 类的代码 ...............662
  - 客户维护窗体的代码 .......664
  - 添加/修改客户窗体的代码........670
- **透视** ........................................674

## 如何使用连接和命令

在访问数据库中的数据之前，必须创建连接对象。然后，必须创建一个或多个包含要针对数据库执行的 SQL 语句的命令对象。

### 如何创建和使用连接

图 20-1 显示了如何创建和使用连接来访问 SQL Server 数据库。如你从此图顶部的语法中所见，创建连接时可以指定连接字符串。如果这样做，此字符串会被分配给 ConnectionString 属性。此图中所示代码示例的情况也是如此。如果创建连接时未指定连接字符串，则在创建连接对象后，必须为 ConnectionString 属性分配值。

在使用命令访问数据库之前，需要打开数据库连接。完成数据库操作后，应关闭连接。要打开和关闭连接，请使用此图中所示的 Open 和 Close 方法。

此图还显示了 SQL Server 数据库连接字符串中指定的一些常见值。然后，前两个示例显示了 SQL Server Express LocalDB 数据库和 SQL Server Express 数据库的连接字符串。LocalDB 数据库的连接字符串将 (LocalDB)\\MSSQLLocalDB 用于服务器名称，如你在第 18 章中所见。此外，它还指定了数据库的 .mdf 文件的名称和位置以及要使用的安全类型。在此示例中，数据库存储在项目外部，但也可以将其添加到项目中。

SQL Server Express 数据库的连接字符串指定了数据库所在的服务器名称、数据库名称以及要使用的安全类型。在此处，localhost 关键字指示 SqlExpress 数据库服务器正在与应用程序运行在同一台计算机上。但是，如果你访问的 SQL Server 数据库位于远程服务器上，则需要修改此连接字符串以指向该服务器。

由于每个提供程序的要求不同，你可能需要查阅该提供程序的文档以确定要指定的值。例如，此图中显示的第三个连接字符串用于 Access 数据库，它使用 Jet OLE DB 提供程序。如你所见，此连接字符串包括提供程序的名称以及数据库的名称和位置。

请注意，在 SQL Server 和 Jet OLE DB 连接字符串中，你必须为要包含的每个反斜杠编码两个反斜杠字符 (\\\\ )。如你可能从第 4 章中回忆的那样，在字符串中编码时，反斜杠标识转义序列。因此，你必须编码 \\ 转义序列才能包含单个反斜杠字符。

在继续之前，你应该意识到，生产应用程序的连接字符串通常存储在应用程序外部的配置文件中。这样，任何需要它们的应用程序都可以访问它们，并且它们可以

### SqlConnection 类的两个构造函数

```
new SqlConnection()
new SqlConnection(connectionString)
```

### SqlConnection 类的常用属性和方法

| 属性 | 说明 |
|---|---|
| ConnectionString | 提供访问 SQL Server 数据库的信息。 |

| 方法 | 说明 |
|---|---|
| Open() | 使用指定的连接字符串打开连接。 |
| Close() | 关闭连接。 |

### SQL Server 的 ConnectionString 属性中使用的常见值

| 名称 | 说明 |
|---|---|
| 数据源/服务器 | 要连接到的 SQL Server 实例的名称。 |
| 初始目录/数据库 | 要访问的数据库名称。 |
| AttachDbFilename | 数据库的 .mdf 文件的路径和文件名。 |
| 集成安全性 | 确定连接是否安全。有效值为 True、False 和 SSPI。SSPI 使用 Windows 集成安全性，相当于 True。 |
| 用户 ID | 用于登录到 SQL Server 的用户 ID。 |
| 密码/Pwd | 用于登录到 SQL Server 的密码。 |

### SQL Server 提供程序的两个连接字符串

### SQL Server Express LocalDB 数据库的连接字符串

```
Data Source=(LocalDB)\\MSSQLLocalDB;AttachDbFilename=C:\\Databases\\MMABooks.mdf;Integrated Security=True
```

### SQL Server Express 数据库的连接字符串

```
Data Source=localhost\\SqlExpress;Initial Catalog=MMABooks;Integrated Security=True
```

### Jet OLE DB 提供程序的连接字符串

```
Provider=Microsoft.Jet.OLEDB.4.0;Data Source=C:\\Databases\\MMABooks.mdb
```

### 创建、打开和关闭 SQL 连接的代码

```
string connectionString = "Data Source=localhost\\SqlExpress;" +
"Initial Catalog=MMABooks;Integrated Security=True";
SqlConnection connection = new SqlConnection(connectionString);
connection.Open();
...
connection.Close();
```

### 说明

- 创建连接后可以设置 ConnectionString 属性，也可以在创建时将字符串传递给连接类的构造函数来设置它。
- 为 ConnectionString 属性指定的值取决于要连接的数据库类型。

