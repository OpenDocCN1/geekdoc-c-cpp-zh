

## 如何使用 ADO.NET 编写自己的数据访问代码

在前两章中，你学习了如何使用数据源来开发数据库应用程序。这样做时，Visual Studio 会生成你所需的 ADO.NET 对象。这使你能够用最少的代码开发数据库应用程序。

现在，你将学习如何通过代码创建和使用 ADO.NET 对象。这使你能够通过将 ADO.NET 代码放在数据库类中，将数据访问代码与表示代码分开。这些类通常是可重用的，并可以使你的应用程序更易于阅读和维护。

- 如何使用连接和命令 ............ 622
- 如何创建和使用连接 ............ 622
- 如何创建和使用命令 ............ 624
- 如何创建和使用参数 ............ 626
- 如何在 SQL 语句中使用参数 ............ 626
- 如何创建参数 ............ 628
- 如何使用参数 ............ 630
- 如何执行命令 ............ 632
- 如何创建和使用数据读取器 ............ 632
- 如何执行返回单个值的查询 ............ 634
- 如何执行操作查询 ............ 634
- 使用命令的客户维护应用程序 ............ 636
- 用户界面 ............ 636
- 业务类和数据库类的类图 ............ 638
- CustomerDB 类的代码 ............ 640
- StateDB 类的代码 ............ 646
- MMABooksDB 类的代码 ............ 646
- 客户维护窗体的代码 ............ 648
- 添加/修改客户窗体的代码 ............ 654
- 小结 ............ 658

### 如何使用连接和命令

在访问数据库中的数据之前，你必须创建一个连接对象。然后，你必须创建一个或多个包含要针对数据库执行的 SQL 语句的命令对象。

### 如何创建和使用连接

图 20-1 显示了如何创建和使用连接来访问 SQL Server 数据库。如你从本图顶部的语法中所见，你可以在创建连接时指定连接字符串。如果这样做，该字符串会被赋值给 ConnectionString 属性。本图所示的代码示例正是这种情况。如果你在创建连接时未指定连接字符串，则在创建连接对象后，必须为 ConnectionString 属性赋值。

在使用命令访问数据库之前，你需要打开数据库连接。在使用完数据库后，你应该关闭连接。要打开和关闭连接，请使用本图所示的 Open 和 Close 方法。

本图还显示了你在 SQL Server 数据库连接字符串中指定的一些常见值。接着，前两个示例分别展示了 SQL Server Express LocalDB 数据库和 SQL Server Express 数据库的连接字符串。LocalDB 数据库的连接字符串将 (LocalDB)\v11.0 用作服务器名称，如你在第 18 章中所见。此外，它还指定了数据库 .mdf 文件的名称和位置以及要使用的安全类型。

SQL Server Express 数据库的连接字符串指定了数据库所在的服务器名称、数据库名称以及要使用的安全类型。这里，localhost 关键字表示 SqlExpress 数据库服务器正在与应用程序运行在同一台机器上。但是，如果你访问的 SQL Server 数据库位于远程服务器上，则需要修改此连接字符串以指向该服务器。

由于每个提供程序的要求不同，你可能需要查阅该提供程序的文档以确定要指定的值。例如，本图中显示的第二个连接字符串适用于 Access 数据库，它使用 Jet OLE DB 提供程序。如你所见，此连接字符串包括提供程序的名称以及数据库的名称和位置。

请注意，在 SQL Server 和 Jet OLE DB 连接字符串中，你想要包含的每个反斜杠都必须编码为两个反斜杠字符（\\）。如你可能从第 4 章中回忆的那样，反斜杠在字符串中编码时标识转义序列。因此，你必须编码 \\ 转义序列来包含单个反斜杠字符。

### SqlConnection 类的两个构造函数

```
new SqlConnection()
new SqlConnection(connectionString)
```

### SqlConnection 类的常用属性和方法

| 属性 | 描述 |
|---|---|
| ConnectionString | 提供访问 SQL Server 数据库所需的信息。 |
| 方法 | 描述 |
| Open() | 使用指定的连接字符串打开连接。 |
| Close() | 关闭连接。 |

### SQL Server 中 ConnectionString 属性使用的常见值

| 名称 | 描述 |
|---|---|
| 数据源/服务器 | 你要连接到的 SQL Server 实例的名称。 |
| 初始目录/数据库 | 你要访问的数据库名称。 |
| 附加数据库文件名 | 数据库 .mdf 文件的路径和文件名。 |
| 集成安全性 | 确定连接是否安全。有效值为 True、False 和 SSPI。SSPI 使用 Windows 集成安全性，等效于 True。 |
| 用户 ID | 用于登录到 SQL Server 的用户 ID。 |
| 密码/Pwd | 用于登录到 SQL Server 的密码。 |

### SQL Server 提供程序的两个连接字符串

### SQL Server Express LocalDB 数据库的连接字符串

```
Data Source=(LocalDB)\\v11.0;AttachDbFilename=C:\\Databases\\MMABooks.mdf;
Integrated Security=True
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
string connectionString =
   "Data Source=localhost\\SqlExpress;Initial Catalog=MMABooks;" +
   "Integrated Security=True";
SqlConnection connection = new SqlConnection(connectionString);
connection.Open();
...
connection.Close();
```

### 说明

- 你可以在创建连接后设置 ConnectionString 属性，也可以在创建连接时将字符串传递给连接类的构造函数来设置它。
- 你为 ConnectionString 属性指定的值取决于你要连接的数据库类型。

在继续之前，你应该意识到，生产应用程序的连接字符串通常存储在应用程序外部的配置文件中。这样，任何需要它们的应用程序都可以访问它们，并且可以在不修改和重新编译每个应用程序的情况下对其进行修改。应用程序实际如何检索连接字符串取决于其存储方式。例如，如果它存储在文本文件中，应用程序可以使用文本读取器（如第 21 章所示）；如果它存储在 XML 文件中，应用程序可以使用 XML 读取器（如第 22 章所示）。

### 如何创建和使用命令

在定义到数据库的连接后，你将创建包含要针对数据库执行的 SQL 语句的命令对象。图 20-2 显示了 SqlCommand 类的三个构造函数。第一个不需要参数。使用此构造函数时，你必须在执行命令之前，将 Connection 属性设置为命令要使用的连接，并将 CommandText 属性设置为 SQL 语句的文本。

第二个构造函数接受 SQL 命令文本作为参数。然后，你只需在执行命令前设置 Connection 属性即可。第三个构造函数同时接受连接和命令文本作为参数。图中的代码示例使用了此构造函数。

你可能需要设置的另一个属性是 CommandType 属性。该属性确定如何解释 CommandText 属性的值。你可以为此属性指定的值是本图所示的 CommandType 枚举的成员。默认值是 Text，这会导致 CommandText 属性的值被解释为 SQL 语句。但是，如果 CommandText 属性包含存储过程的名称，则需要将此属性设置为 StoredProcedure。如果 CommandText 属性包含表的名称，则需要将此属性设置为 TableDirect。然后，将从表中检索所有行和列。请注意，此设置仅适用于 OLE DB 数据提供程序。

本图所示的最后一个属性是 Parameters，它允许你处理命令的参数集合。你将在接下来的三个主题中学习如何使用此属性。

要执行命令包含的查询，请使用本图所示命令的 Execute 方法。要执行返回结果集的命令，请使用命令的 ExecuteReader 方法。相比之下，使用 ExecuteScalar 方法执行返回单个值的查询，并使用 ExecuteNonQuery 方法执行操作查询。你将在本章后面学习如何使用所有这三个方法。

