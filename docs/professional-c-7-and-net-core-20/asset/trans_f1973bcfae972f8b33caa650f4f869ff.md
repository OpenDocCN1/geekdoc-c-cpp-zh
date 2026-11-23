

```
public static async Task ReadAsync(int productId)
{
    var connection = new SqlConnection(GetConnectionString());

    string sql = "SELECT [Title], [Publisher], [ReleaseDate] " +
        "FROM [Production].[Book] WHERE lower([Title]) = " +
        "LIKE @Title ORDER BY [ReleaseDate]";

    var command = new SqlCommand(sql, connection);
    var titleParameter = new SqlParameter("@Title", SqlDbType.NVarChar, 50);
    titleParameter.Value = title;
    command.Parameters.Add(titleParameter);

    await connection.OpenAsync();

    using (SqlDataReader reader =
        await command.ExecuteReaderAsync(CommandBehavior.CloseConnection))
    {
        while (await reader.ReadAsync())
        {
            int id = reader.GetInt32(0);
            string bookTitle = reader.GetString(1);
            string publisher = reader[2].ToString();
            DateTime? releaseDate = reader.IsDBNull(3) ? null : reader.GetDateTime(3);
            Console.WriteLine($"[{id}, {bookTitle,-40} {publisher,-15} " +
                $"{releaseDate:d}]");
        }
    }
}
```

> NOTE 异步 Main 方法至少需要 C# 7.1。

使用异步方法调用不仅对 Windows 应用程序有利，而且在服务器端也很有用，可以进行多个并发调用。ADO.NET API 的异步方法带有开销，以支持 CancellationToken，以便更早地停止长时间运行的方法。

> NOTE 有关异步方法调用和 CancellationToken 的更多信息，请阅读第 15 章，“异步编程。”

## 使用 ADO.NET 进行事务处理

默认情况下，单个命令在事务中运行。如果需要发出多个命令，并且要么全部发生，要么都不发生，可以显式启动和提交事务。

事务由 ACID 术语描述。ACID 是原子性、一致性、隔离性和持久性的四字母缩写：

- 原子性—表示一个工作单元。使用事务时，完整的工作单元要么全部成功，要么什么都不改变。

- 一致性—事务启动前和事务完成后的状态必须是有效的。在事务期间，状态可能具有临时值。

- 隔离性—并发发生的事务与事务期间更改的状态相隔离。在事务完成之前，事务 A 无法看到事务 B 的临时状态。

- 持久性—事务完成后，必须以持久方式存储。这意味着如果断电或服务器崩溃，重新启动时必须恢复状态。

> NOTE 事务和有效状态可以轻松描述为婚礼仪式。一对新人站在事务协调员面前。事务协调员问夫妻中的第一个：“你想娶你这边的人吗？”如果第一个同意，则问第二个：“你想嫁给这个人吗？”如果第二个同意，就会发生回滚。此事务的有效状态只有两种：都结婚，或者都不结婚。如果两人都同意，事务将提交，两人都处于已婚状态。如果一人否决，事务将中止，两人都保持未婚状态。无效状态是一人已婚，另一人未婚。事务保证结果永远不会处于无效状态。

使用 ADO.NET，可以通过调用 SqlConnection 的 BeginTransaction 方法来启动事务。事务始终与一个连接关联；不能在多个连接上创建 ADO.NET 事务。BeginTransaction 方法返回一个 SqlTransaction，它反过来需要与在同一事务下运行的命令一起使用（代码文件 TransactionSamples/Program.cs）：

```
public static void TransactionSample()
{
    using (var connection = new SqlConnection(GetConnectionString()))
    {
        await connection.OpenAsync();
        SqlTransaction tx = connection.BeginTransaction();
        //...
    }
}
```

该代码示例在 ProCSharp.Books 表中创建一条记录。使用 SQL 子句 INSERT INTO 添加一条记录。Books 表定义了一个自增标识符，该标识符通过第二条 SQL 语句 SELECT SCOPE_IDENTITY() 返回，该语句返回创建的标识符。实例化 SqlCommand 对象后，通过设置 Connection 属性分配连接，并通过设置 Transaction 属性分配事务。使用 ADO.NET 事务时，不能将事务分配给使用不同连接的命令。但是，也可以创建与同一连接相关但与事务无关的命令：

```
public static void InsertionSample()
{
    //...
    try
    {
        string sql = "INSERT INTO [ProCSharp].[Books] " +
            "([Title], [Publisher], [Isbn], [ReleaseDate]) " +
            "VALUES (@title, @publisher, @isbn, @releaseDate) " +
            "SELECT SCOPE_IDENTITY();";

        var command = new SqlCommand
        {
            CommandText = sql,
            Connection = connection,
            Transaction = tx
        };
        //...
    }
}
```

> NOTE 你可能会好奇，为什么 OpenAsync 和 BeginTransaction 方法定义在 try 块之外。这些调用也可能失败。例如，如果 OpenAsync 方法失败，异常不会在本地 catch 块中捕获，而是会在 TransactionSample 方法之外查找匹配的 catch。单独处理此类异常是一种好方法。tx 变量需要在 try 块之外声明——否则将无法在 catch 中使用它。

定义参数并填充值后，通过调用 ExecuteScalarAsync 方法执行命令。这次将 ExecuteScalarAsync 方法与 INSERT INTO 子句一起使用，因为完整的 SQL 语句以返回单个结果结束：创建的标识符由 SELECT SCOPE_IDENTITY() 返回。如果在 WriteLine 方法之后设置断点并检查数据库中的结果，你将看不到数据库中的新记录，尽管已经返回了创建的标识符。原因是事务尚未提交：

```
public static void transactionSample()
{
    ...
    var p1 = new SqlParameter("@Title", SqlDbType.NVarChar, 50);
    var p2 = new SqlParameter("@Publisher", SqlDbType.NVarChar, 50);
    var p3 = new SqlParameter("@Isbn", SqlDbType.NVarChar, 20);
    var p4 = new SqlParameter("@ReleaseDate", SqlDbType.Date);
    command.Parameters.AddRange(new SqlParameter[] { p1, p2, p3, p4 });
    command.Parameters["@Title"].Value = "Professional C# 9 and .NET Core 3.0";
    command.Parameters["@Publisher"].Value = "Wrox Press";
    command.Parameters["@Isbn"].Value = "42-08154771";
    command.Parameters["@ReleaseDate"].Value = new DateTime(2020, 9, 2);
    object id = await command.ExecuteScalarAsync();
    Console.WriteLine($"record added with id: {id}");
    ...
}
```

现在可以在同一事务中创建另一条记录。使用示例代码时，使用的是同一个命令，该命令仍然关联着连接和事务，只是在再次调用 ExecuteScalarAsync 之前更改了值。你也可以创建一个新的 SqlCommand 对象，访问同一数据库中的不同表。通过调用 SqlTransaction 对象的 Commit 方法提交事务。提交后，你可以在数据库中看到新记录：

```
public static void transactionSample()
{
    ...
    command.Parameters["@Title"].Value = "Professional C# 9 and .NET Core 4.0";
    command.Parameters["@Publisher"].Value = "Wrox Press";
    command.Parameters["@Isbn"].Value = "42-08154771";
    command.Parameters["@ReleaseDate"].Value = new DateTime(2022, 11, 2);
    id = await command.ExecuteScalarAsync();
    Console.WriteLine($"record added with id: {id}");
    tx.Commit();
}
catch (Exception ex)
{
    Console.WriteLine($"error {ex.Message}, rolling back");
    tx.Rollback();
}
```

