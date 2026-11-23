

当此存储过程执行时，你可以在 Windows 窗体应用程序中执行其他任务。以下是 usp_Long_Running_Procedure 存储过程的 SQL 代码：

```
CREATE PROCEDURE usp_Long_Running_Procedure
AS
SET NOCOUNT ON
WAITFOR DELAY '00:00:20'
EXEC usp_Authors_Get_All

Code snippet from Examples.sql
```

按钮的 Click 事件处理程序中最后一行代码是对 BeginExecuteReader 的调用。在此调用中，你传入的第一个内容是一个委托方法（Me.AsyncCallback），用于 System.AsyncCallback 委托类型。.NET Framework 正是通过这种方式在方法异步运行完成后回调你。随后，你传入已初始化的 SqlCommand 对象以便执行，以及用于 DataReader 的 CommandBehavior 值。在此示例中，你传入 CommandBehavior.CloseConnection 值，以便在 DataReader 关闭后关闭到数据库的连接。你将在下一节中详细了解 DataReader。

既然你已发起异步调用，并为异步调用定义了回调，让我们来看看实际被回调的方法，即 AsyncCallback 方法：

```
Private Sub AsyncCallback(ByVal ar As IAsyncResult)
    ' Get the command that was passed as the AsyncState of the IAsyncResult.
    Dim command As SqlCommand = CType(ar.AsyncState, SqlCommand)
    ' Get the reader from the AsyncResult.
    Dim reader As SqlDataReader = command.EndExecuteReader(ar)
    Console.WriteLine("Reader = {0}", reader)
    Dim table As DataTable = Me.GetTableFromReader(reader, "Authors")
    ' Call the BindGrid method on the Windows main thread.
    ' passing in the table.
    Me.Invoke(New BindGridDelegate(AddressOf Me.BindGrid),
    New Object() {table})
End Sub

Code snippet from AdoNetFeaturesTest project
```

代码的第一行只是从传入的 IAsyncResult 的 AsyncState 属性中检索 SqlCommand 对象。请记住，在先前调用 BeginExecuteReader 时，你传入了 SqlCommand 对象。你需要它，以便在下一行调用 EndExecuteReader 方法。该方法会为你提供 SqlDataReader。在下一行，你将 SqlDataReader 转换为 DataTable（在讨论 DataSet 时将稍后介绍）。

此方法的最后一行可能是最重要的一行。如果你尝试直接获取 DataTable 并将其绑定到网格，将无法工作，因为当前你正在非主 Windows 线程上执行。名为 BindGrid 的辅助方法可以执行数据绑定，但它只能在 Windows 主线程的上下文中调用。要将数据带回主 Windows 线程，必须通过 Form 对象的 Invoke 方法进行封送处理。Invoke 接受两个参数：要调用的方法的委托，以及（可选）该方法的任何参数。在此示例中，你为 BindGrid 方法定义了一个名为 BindGridDelegate 的委托。以下是委托声明：

```
Private Delegate Sub BindGridDelegate(ByVal table As DataTable)
```

请注意，签名与此处所示的 BindGrid 方法完全相同：

```
Private Sub BindGrid(ByVal table As DataTable)
    ' Clear the grid.
    Me._authorsGridView.DataSource = Nothing
    ' Bind the grid to the DataTable.
    Me._authorsGridView.DataSource = table
End Sub
```

以下是对窗体 Invoke 方法调用的另一种查看方式：

```
Me.Invoke(New BindGridDelegate(AddressOf Me.BindGrid), _
New Object() {table})
```

你传入 BindGridDelegate 委托的一个新实例，并用指向 BindGrid 方法的指针对其进行初始化。因此，正在执行查询的 .NET 工作线程现在可以安全地与主 Windows 线程合并。

## DataAdapter 对象

.NET Framework 中包含的每个 .NET 数据提供程序都有一个 DataAdapter 对象。DataAdapter 用于从数据源检索数据，并填充 DataSet 中的 DataTable 对象和约束。DataAdapter 还将对 DataSet 所做的更改解析回数据源。DataAdapter 使用 .NET 数据提供程序的 Connection 对象连接到数据源，并使用 Command 对象从 DataSet 对象检索数据以及解析对数据源的更改。

这与 DataReader 不同，DataReader 使用 Connection 对象直接访问数据，而无需使用 DataAdapter。DataAdapter 本质上将 DataSet 对象与数据的实际源解耦，而 DataReader 则以只读方式紧密绑定到数据。

DataAdapter 的 SelectCommand 属性是一个用于从数据源检索数据的 Command 对象。设置 DataAdapter SelectCommand 属性的一种简便方法是，在 DataAdapter 的构造函数中传入一个 Command 对象。DataAdapter 的 InsertCommand、UpdateCommand 和 DeleteCommand 属性是 Command 对象，用于根据对 DataSet 中数据所做的修改来管理对数据源中数据的更新。DataAdapter 的 Fill 方法用于使用 DataAdapter 的 SelectCommand 的结果填充 DataSet。它还会添加或刷新 DataSet 表中的行，以匹配数据源中的行。以下代码示例演示如何使用 pubs 数据库中 authors 表的信息填充 DataSet 对象：

```
Private Sub TraverseDataSet()
    ' Build the SQL and Connection strings.
    Dim sql As String = "SELECT * FROM authors"
    Dim connectionString As String = "database=pubs;"
    & "user id=(local);integrated security=true;"
    & "initial catalog=pubs"
    ' Create and open the connection, and then the SQL
    ' SqlDataAdapter to fill the DataSet with data.
    Dim adapter As New SqlDataAdapter(sql, connectionString)
    Dim authors As New DataSet
    adapter.Fill(authors)
    ' Iterate through the DataSet's table.
    For Each row As DataRow In authors.Tables(0).Rows
        Console.WriteLine("{0} {1}", row("au_fname"), row("au_lname"))
    Next
    ' Print the DataSet's XML.
    Console.WriteLine(authors.GetXml())
    Console.ReadLine()
End Sub
```

请注意，你如何使用 SqlDataAdapter 的构造函数来传入并设置 SelectCommand，以及传入连接字符串，而不使用已具有初始化 Connection 属性的 SqlCommand 对象。然后，你只需调用 SqlDataAdapter 对象的 Fill 方法并传入一个已初始化的 DataSet 对象。如果 DataSet 对象未初始化，则 Fill 方法会引发异常（System.ArgumentNullException）。

自 ADO.NET 2.0 以来，DataAdapter 更新数据库的方式已进行了重大性能改进。在 ADO.NET 1.x 中，DataAdapter 的 Update 方法会遍历 DataSet 中每个 DataTable 对象的每一行，并随后为每个正在更新的行进行一次数据库访问。在 ADO.NET 2.0 中，DataAdapter 添加了批量更新支持。这意味着在调用 Update 方法时，DataAdapter 会将 DataSet 中的所有更新批量处理，只需一次数据库访问。

现在让我们来看一个更高级的示例。在此示例中，你使用 DataAdapter 将 DataTable 中的数据插入、更新和删除回 pubs 数据库：

```vb
Private Sub btnUpdateButton_Click(ByVal sender As System.Object, _
   ByVal e As System.EventArgs) Handles _btnUpdateButton.Click
   ' Build insert, update, and delete commands.
   BuildInsertCommand()
   ' Build the parameter values.
   Dim parmNames() As String = {"@au_id", "@au_lname", _
      "@au_fname", "@phone", "@address", "@city", "@state", "@zip", "@contract"}
```

代码片段来自 AdoNetFeaturesTest 项目

前面的代码首先初始化一个字符串数组，用于向 BuildSqlCommand 辅助方法传递参数名称：

```vb
' Insert command.
Dim insertCommand As SqlCommand = _
   BuildSqlCommand("usp_authors_Insert", _
   insertDataTableName)
```

接下来，你将要执行的存储过程名称和存储过程的参数传递给 BuildSqlCommand 辅助方法。该方法返回一个已初始化的 SqlCommand 类实例。以下是 BuildSqlCommand 辅助方法：

```vb
Private Function BuildSqlCommand(ByVal storedProcedureName As String, _
   ByVal parameterNames() As String) As SqlCommand
   ' Build a SqlCommand.
   Dim command As New SqlCommand(storedProcedureName, GetPubsConnection())
   ' Set the command type to stored procedure.
   command.CommandType = CommandType.StoredProcedure
   ' Build the parameters for the StoredProcedure
   ' command.
   ' See if any parameter names were passed in.
   If Not parameterNames Is Nothing Then
      ' Iterate through the parameters.
      Dim parameter As SqlParameter = Nothing
      For Each parameterName As String In parameterNames
         ' Create a new SqlParameter.
         parameter = New SqlParameter(parameterName)
         ' Map the new parameter to a column name in the DataTable/DataSet.
         parameter.SourceColumn = parameterName.Substring(1)
         ' Add the parameter to the command.
         command.Parameters.Add(parameter)
      Next
   End If
   Return command
End Function
```

代码片段来自 AdoNetFeaturesTest 项目

此方法首先初始化一个 SqlCommand 类并传入存储过程名称；然后它使用 GetPubsConnection 辅助方法向 SqlCommand 传入一个 SqlConnection 对象。下一步是将 SqlCommand 的命令类型设置为存储过程。这一点很重要，因为 ADO.NET 使用此设置来优化在数据库服务器上调用存储过程的方式。然后，你检查是否传递了任何参数名称（通过 parameterNames 字符串数组）；如果是，则进行迭代

