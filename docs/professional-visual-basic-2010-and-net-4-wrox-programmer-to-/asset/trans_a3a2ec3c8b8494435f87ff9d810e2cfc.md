

' Create the provider factory from config value.
Dim factory As DbProviderFactory = DbProviderFactories.GetFactory(_
    ConfigurationSettings.AppSettings("providerInvariantName"))

代码片段来自 AdoNetFeaturesTest 项目

你可以通过 DbProviderFactories 对象的 GetFactory 方法获取工厂，并传入你在项目 app.config 文件中存储的提供程序不变名称字符串。app.config 文件中的条目如下：

```
<add key="providerInvariantName" value="System.Data.SqlClient" />
```

在这种情况下，你使用的是 SQL Server 数据提供程序。获取工厂对象后，下一步是使用它来创建连接：

```
' 2. Connection
' Create the connection from the factory.
Dim connection As DbConnection = factory.CreateConnection()
' Get the connection string from config.
connection.ConnectionString =
    ConfigurationSettings.ConnectionStrings("db").ConnectionString
```

代码片段来自 AdoNetFeaturesTest 项目

连接是通过调用 DbProviderFactory 的 CreateConnection 方法创建的。在这种情况下，工厂返回的是 SqlConnection，因为你选择使用 System.Data.SqlClient 提供程序不变量。为了保持代码的通用性，你不会直接针对 System.Data.SqlClient 命名空间中的任何类进行编程。请注意，你声明的连接类是 DbConnection 类，它是 System.Data 命名空间的一部分。

下一步是创建命令对象，以便你可以从 authors 表中检索数据：

```
' 3. Command
' Create the command from the connection.
Dim command As DbCommand = connection.CreateCommand()
' Set the type of the command to stored procedure.
command.CommandType = CommandType.StoredProcedure
' Set the name of the stored procedure to execute.
command.CommandText = "usp_authors_GetAll"
```

代码片段来自 AdoNetFeaturesTest 项目

首先声明一个泛型 DbCommand 类变量，然后使用 DbConnection 的 CreateCommand 方法创建 DbCommand 实例。完成此操作后，将命令类型设置为 StoredProcedure，然后设置存储过程名称。

此示例使用 DbDataAdapter 将作者数据填充到 DataTable 中。以下是创建和初始化 DbDataAdapter 的方法：

```
' 4. Adapter
' Create the adapter from the factory.
Dim adapter As DbDataAdapter = factory.CreateDataAdapter()
' Set the adapter's select command.
adapter.SelectCommand = command
```

代码片段来自 AdoNetFeaturesTest 项目

与创建 DbConnection 实例时一样，你使用工厂来创建 DbDataAdapter。创建后，将 SelectCommand 属性的值设置为先前初始化的 DbCommand 实例。

完成这些步骤后，下一步是创建 DataTable 并使用 DataAdapter 填充它：

```
' 5. DataTable
' Create a new DataTable.
Dim authors As New DataTable("Authors")
' Use the adapter to fill the DataTable.
adapter.Fill(authors)
```

代码片段来自 AdoNetFeaturesTest 项目

最后一步是将表绑定到窗体的网格中：

- 网格
- 使用数据填充网格。
- BindGrid(authors)

你之前在异步示例中已经查看过 BindGrid 辅助方法。在此示例中，你只是再次使用这个通用方法：

```
Private Sub BindGrid(ByVal table As DataTable)
    ' If the DataGridView.DataSource = Nothing
    ' bind the grid to the DataTable.
    Me._authorsGridView.DataSource = table
End Sub
```

代码片段来自 AdoNetFeaturesTest 项目

从本示例中得出的主要观点是，你只需几行简短代码即可轻松编写与数据库无关的代码。ADO.NET 1.x 需要大量代码行来创建此功能；你必须编写自己的抽象工厂类和工厂方法，以便创建通用数据库接口（如 IDbConnection、IDbCommand 等）的实例。

## ADO.NET 中的连接池

连接池可以显著提升应用程序的性能和可扩展性。SQL Client .NET 数据提供程序和 OLE DB .NET 数据提供程序分别使用 Windows 组件服务和 OLE DB 会话池自动池化连接。唯一的要求是，如果你想要池化连接，每次都必须使用完全相同的连接字符串。

ADO.NET 现在通过允许你关闭特定托管提供程序当前保持活动的所有连接，增强了 ADO.NET 1.x 提供的连接池功能。你可以使用共享的 SqlConnection.ClearPool 方法清除特定连接池，或使用共享的 SqlConnection.ClearPools 方法清除应用程序域中的所有连接池。SQL Server 和 Oracle 托管提供程序均实现了此功能。

## 事务和 System.Transactions

虽说可以使用 ADO.NET 进行简单的事务支持，但 Visual Basic 包含一组专门用于处理事务的类：System.Transactions 命名空间。顾名思义，这些类允许你在代码中定义和处理事务。

到此，你可能会好奇为什么需要两种处理事务的方法。

System.Transactions 类（尤其是 Transaction 类本身）将代码与参与事务的资源管理器抽象分开。ADO.NET 中的事务特定于你可能访问的每个数据库。没有统一的事务创建方法，也没有在多个数据库或其他事务支持者之间共享数据库事务的标准方式。Transaction 类解决了这些限制，并可以自行协调多个资源管理器。

System.Transactions 类还提供了创建自己的资源管理器的方法。这些资源管理器随后可以参与事务。起初，你可能会对此望而却步，想知道如何创建一个管理事务性数据存储所有细节的东西。细节不是非常庞大吗？幸运的是，这些类使加入事务并报告结果变得容易。

## 创建事务

System.Transactions 支持两种处理事务的方式：隐式和显式。使用隐式事务时，你定义事务的边界。在此边界内使用的任何资源管理器都成为事务的一部分。也就是说，如果你定义了边界，然后调用 SQL Server 等数据库，对数据库执行的操作都是事务的一部分。如果代码在没有意外的情况下到达边界，则事务将提交。如果在此隐式事务期间发生异常，则事务将回滚。如你所料，显式事务意味着根据需要显式提交或回滚事务。

使用隐式模型可以大大简化事务中涉及的代码。以下代码演示了如何使用隐式事务插入多条记录：

```
Private Sub MultipleInsertImplicit()
    ' Insert a number of records into the sales table
    ' using implicit transactions
    Dim cmdStr As String = "INSERT INTO Sales(stor_id, ord_num, " &
        "ord_date, qty, payterms, title_id) " &
        "VALUES (@storid, @ordnum, @orddate, " &
        "@qty, @payterms, @titleID)"
    Dim cmd As New SqlCommand(cmdStr, connection)
    ' add the parameters to the command. We'll set the values later
    With cmd.Parameters
        .Add("@storid", SqlDbType.Char, 4)
        .Add("@ordnum", SqlDbType.VarChar, 20)
        .Add("@orddate", SqlDbType.DateTime)
        .Add("@qty", SqlDbType.Int)
        .Add("@payterms", SqlDbType.VarChar, 12)
        .Add("@titleid", SqlDbType.VarChar, 6)
    End With
    'start Implicit transaction
    Using ts As New TransactionScope
        Try
            'insert 10 random records
            For i As Integer = 1 To 10
                cmd.Parameters("@storid").Value = PickRandomStore()
                cmd.Parameters("@ordnum").Value = PickRandomOrderNumber()
                cmd.Parameters("@orddate").Value = [DateTime].Now
                cmd.Parameters("@qty").Value = (New Random()).Next(1, 100)
                cmd.Parameters("@payterms").Value = ("NET 30")
                cmd.Parameters("@titleID").Value = (PickRandomTitle())
                cmd.ExecuteNonQuery()
            Next
        Catch ex As Exception
            Console.WriteLine(ex.Message)
        End Try
    End Using
    'if no exceptions occur, transaction will commit here
End Sub
```

