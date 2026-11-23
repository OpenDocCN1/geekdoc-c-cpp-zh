

这里是 GetPubsConnection 辅助方法的代码：

```vb.net
Private Function GetPubsConnection() As SqlConnection
    ' Build a SqlConnection based on the config value.
    Return New
        SqlConnection(ConfigurationSettings._
        ConnectionStrings("db").connectionString)
End Function
```

AdoNetFeaturesTest 项目的代码片段

这段代码最重要的作用是从应用程序的配置文件 app.config 中获取数据库的连接字符串。app.config 文件中的条目如下所示（请根据 pubs 在你计算机上的位置进行更新）：

```xml
<connectionStrings>
    <add name="db" value="server=(local)\sqlexpress;
    database=pubs;trusted_connection=true;" />
</connectionStrings>
```

虽然这个辅助方法功能不多，但将这段代码放在单独的方法中还是很不错的。这样，如果获取数据库连接的代码需要更改，只需在一处进行修改。

与讨论过的通过常规 SQL 语句访问数据库相比，访问存储过程更为冗长（但并不更困难）。其方法如下：

- 1. 创建一个 SqlCommand 对象。
- 2. 通过设置 CommandType 属性将其配置为访问存储过程。
- 3. 添加与存储过程本身完全匹配的参数。
- 4. 使用 SqlCommand 对象的某个 ExecuteX 方法执行存储过程。

为这个应用程序构建精美的 UI 并无实际必要，因为我们即将添加一个名为 getAuthorByIdButton 的按钮，它会调用 GetAuthorBySqlRecord 辅助方法并显示所选作者的姓名。以下是该按钮的 Click 事件处理程序：

```vb.net
Private Sub getAuthorByButton_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles _getAuthorByIdButton.Click
    Dim reader As SqlDataReader = Me.GetAuthorSqlReader("409-56-7008")
    If reader.Read() Then
        MessageBox.Show(reader("au_fname").ToString() & " " _
            & reader("au_lname").ToString())
    End If
    reader.Close()
End Sub
```

AdoNetFeaturesTest 项目的代码片段

这里硬编码了作者 ID 409-56-7008。现在运行代码，你应该能看到图 10-3 所示的结果。

![](img/855329d412afe94041d9d66af91073f1_445_0.png)

图 10-3

## DataReader 对象

你可以使用 DataReader 从数据库中检索只读、仅向前的数据流。使用 DataReader 可以提高应用程序性能并降低系统开销，因为内存中一次只缓冲一行数据。使用 DataReader 对象，你在 ADO.NET 中可以尽可能接近原始数据；不必经历填充 DataSet 对象的开销，如果 DataSet 包含大量数据，这有时可能代价高昂。使用 DataReader 对象的缺点是它需要打开的数据库连接，并会增加网络活动。

创建 Command 对象实例后，通过调用 Command 对象的 ExecuteReader 方法来创建 DataReader。以下是创建 DataReader 并遍历它以将其值打印到屏幕上的示例。

```vb.net
Private Sub TraverseDataReader()
    ' Build the SQL and connection strings.
    Dim sql As String = "SELECT FirstName,"
    sql &= "LastName FROM Sales.Orders"
    Dim connString As String = "DataSource=pubs;"
    sql &= "(local);Integrated Security=SSPI;database=pubs;trusted_connection=true;"
    ' Initialize the SqlCommand with the SQL query and connection strings.
    Dim command As SqlCommand = New SqlCommand(sql, _
        New SqlConnection(connString))
    ' Open the connection.
    command.Connection.Open()
    ' Execute the query, return a SqlDataReader object.
    Dim reader As SqlDataReader = command.ExecuteReader()
    ' DataReaderBehavior.CloseFlags flag the
    ' reader to automatically close the DB connection
    ' when it is closed.
    Dim reader As SqlDataReader = _
    command.ExecuteReader(CommandBehavior.CloseConnection)
    ' Loop through the records and print the values.
    Do While reader.Read()
        Console.WriteLine(reader.GetString(1) & " " & reader.GetString(2))
    Loop
    ' Close the DataReader (and its connection).
    reader.Close()
End Sub
```

AdoNetFeaturesTest 项目的代码片段

这段代码片段使用 SqlCommand 对象通过 ExecuteReader 方法执行查询。该方法返回一个填充了数据的 SqlDataReader 对象，你可以遍历它并打印出作者姓名。这段代码与遍历 DataTable 的行之间的主要区别在于，在遍历 DataReader 对象中的数据时，必须保持连接；这是因为 DataReader 每次只读取一小段数据流以节省内存空间。

> 此时，一个显而易见的设计问题是是使用 DataReader 还是 DataSet。答案取决于性能以及你将如何使用数据。如果你需要高性能且只需访问一次正在检索的数据，那么 DataReader 是首选。如果你需要多次访问相同的数据，或者需要在内存中建模复杂关系，或者需要在未连接数据库时使用数据，那么 DataSet 是首选。与往常一样，在决定使用哪种方案之前，请彻底测试每个选项。

DataReader 对象的 Read 方法用于从查询结果中获取一行。返回的行中的每个列都可以通过将列名或序数引用传递给 DataReader 来访问；或者，为了获得最佳性能，DataReader 提供了一系列方法，使你能够以本机数据类型访问列值（GetDateTime、GetDouble、GetGuid、GetInt32 等等）。在已知基础数据类型时，使用类型化的访问器方法可以减少检索列值时所需的类型转换量（从 Object 类型转换）。

DataReader 需要一个非缓冲的数据流，使过程逻辑能够高效地顺序处理来自数据源的结果。在检索大量数据时，DataReader 是一个不错的选择；内存中一次只加载一行数据。使用完 DataReader 对象后，你应始终调用 Close 方法，并关闭 DataReader 对象的数据库连接；否则，连接将保持打开状态，直到垃圾回收器回收该对象。或者，使用 Using 语句在 Using 子句结束时自动关闭数据库连接。

请注意如何在 `SqlDataReader.ExecuteReader` 方法上使用 `CommandBehavior.CloseConnection` 枚举值。这会告诉 `SqlCommand` 对象在调用 `SqlDataReader.Close` 方法时自动关闭数据库连接。

> 如果你的命令包含输出参数或返回值，它们将在 DataReader 关闭之前不可用。

## 异步执行命令

在 ADO.NET 中，额外的支持使 Command 对象能够异步执行其命令，这在许多应用程序（尤其是 Windows Forms 应用程序）中可以带来巨大的感知性能提升。这非常有用，尤其是当你需要执行长时间运行的 SQL 语句时。本节将探讨此功能如何使你能够添加异步处理以增强应用程序的响应能力。

`SqlCommand` 对象提供三种不同的异步调用选项：`BeginExecuteReader`、`BeginExecuteNonQuery` 和 `BeginExecuteXmlReader`。这些方法中的每一个都有一个相应的“结束”方法——即 `EndExecuteReader`、`EndExecuteNonQuery` 和 `EndExecuteXmlReader`。既然你已经熟悉 DataReader 对象，让我们来看一个使用 `BeginExecuteReader` 方法执行长时间运行查询的示例。

在 AdoNetFeaturesTest 项目中，我向窗体添加了一个按钮及其关联的 Click 事件处理程序，用于启动获取 DataReader 实例的异步调用：

```vb.net
Private Sub _testAsyncCallButton_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles _testAsyncCallButton.Click
    ' Build a connection for the async call to the database
    Dim connection As SqlConnection = GetPubsConnection()
    connection.ConnectionString &= " Asynchronous Processing=true;"
    ' Build a command to call the stored procedure
    Dim cmd As New SqlCommand("usp_Long_Running_Procedure", connection)
    ' Set the command type to stored procedure
    cmd.CommandType = CommandType.StoredProcedure
    ' The reader requires an open connection
    connection.Open()
    ' Make the asynchronous call to the database
    cmd.BeginExecuteReader(AddressOf Me.AsyncCallback, _
        cmd, CommandBehavior.CloseConnection)
End Sub
```

AdoNetFeaturesTest 项目的代码片段

首先，你会重用辅助方法 `GetPubsConnection` 来获取 pubs 数据库的连接。接下来，这一点非常重要，你需要将语句“Asynchronous Processing=true”追加到 Connection 对象的连接字符串中。必须设置此项，ADO.NET 才能向 SQL Server 进行异步调用。

设置好连接后，你会构建一个 `SqlCommand` 对象并将其初始化，以便能够执行 `usp_Long_Running_Procedure` 存储过程。该过程通过使用 SQL Server `WAITFOR DELAY` 语句在执行 `usp_Authors_Get_All` 存储过程之前制造 20 秒的延迟，来模拟长时间运行的查询。你可能已经猜到，`usp_Authors_Get_All` 存储过程只是从 authors 表中选择所有作者。添加延迟只是为了演示

