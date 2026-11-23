

```
// Close myself
conn.Close();
}
catch (SqlException e)
{
    // Log the exception
```

请注意，此示例调用了 `Close()`，但这并非严格必要，因为 `using` 子句无论如何都会确保执行此操作。但是，你应确保任何此类资源都尽快释放——你可能在块的其余部分有更多代码，并且没有必要不必要地锁定资源。

此外，如果在 `using` 块内引发异常，则 `using` 子句所保护资源上的 `IDisposable.Dispose` 方法将被调用，在本示例中，这确保了数据库连接始终关闭。与在异常子句中确保关闭连接相比，这会产生更易读的代码。你可能还会注意到，异常被定义为 `SqlException` 而非 catch-all 的 `Exception` 类型——始终尽可能捕获尽可能具体的异常，并让所有其他类型的异常显式地向上冒泡执行堆栈。你真的应该只在特定数据类能够处理该错误并采取措施时才捕获此异常。

总而言之，如果你正在编写封装资源的类，无论该资源是什么，始终实现 `IDisposable` 接口来关闭资源。这样，任何使用你的类编写代码的人都可以使用 `using()` 语句并保证资源会被清理。

## 事务

通常，当需要对数据库进行多个更新时，这些更新必须在事务范围内执行。在代码中，常见的做法是将事务对象传递给许多更新数据库的方法；但是，自 .NET Framework 2.0 发布以来，`TransactionScope` 类已可用。该类位于 `System.Transactions` 程序集中。这大大简化了事务代码的编写，因为你可以在事务范围内组合多个事务方法，并且事务会根据需要流向每个方法。

以下代码序列在 SQL Server 连接上启动事务：

```
string source = "server=local;" +
"integrated security=SSPI;" +
"database=Northwind";
using (TransactionScope scope = new TransactionScope(TransactionScopeOption.Required))
{
    using (SqlConnection conn = new SqlConnection(source))
    {
        // Do something in SQL
        // Then mark complete
        scope.Complete();
    }
}
```

在此处，事务通过使用 `scope.Complete()` 方法显式标记为完成。如果没有此调用，事务将回滚，因此不会对数据库进行任何更改。

使用事务范围时，你可以选择性地为该事务中执行的命令选择隔离级别。该级别决定了一个数据库会话中的更改如何被另一个会话查看。并非所有数据库引擎都支持下表中列出的所有四个级别。

| 隔离级别 | 描述 |
|---|---|
| ReadCommitted | SQL Server 的默认值。此级别确保，一个事务写入的数据只有在第一个事务提交后，才能在第二个事务中访问。 |
| ReadUncommitted | 这允许你的事务读取数据库中的数据，即使是另一个事务尚未提交的数据。例如，如果两个用户正在访问同一数据库，并且第一个用户插入了一些数据但未结束事务（通过调用 Commit 或 Rollback），那么将其隔离级别设置为 ReadUncommitted 的第二个用户可以看到该数据。 |
| RepeatableRead | 此级别扩展了 ReadCommitted 级别，确保如果在事务中发出相同的语句，无论对数据库进行了其他潜在更新，始终会返回相同的数据。此级别确实需要在数据上保持额外的锁，这可能会对性能产生不利影响。此级别保证，对于初始查询中的每一行，都不能对该数据进行更改。但是，它允许“幻影”行出现——这些是另一个事务在你的事务运行期间可能插入的全新行。 |
| Serializable | 这是最“独占”的事务级别，实际上将对数据库中数据的访问串行化。使用此隔离级别，幻影行永远不会出现，因此在可串行化事务中发出的 SQL 语句始终会检索相同的数据。可串行化事务的负面性能影响不容小觑——如果你不绝对需要使用此隔离级别，请避免使用它。 |

SQL Server 的默认隔离级别 ReadCommitted 是数据一致性和数据可用性之间的良好折衷，因为与 RepeatableRead 或 Serializable 模式相比，它需要的数据锁更少。但是，存在需要提高隔离级别的情况，因此在 .NET 中，你可以简单地以不同于默认值的级别开始事务。没有固定规则规定选择哪些级别——这来自经验。

> 如果你当前使用的数据库不支持事务，那么更换为支持事务的数据库非常值得。曾经我作为一名受信任的员工，拥有对缺陷数据库的完全访问权限。我输入了我认为是 `delete from bug where id=99999` 的内容，但实际上输入的是 `a` 而不是 `=`。我删除了整个缺陷数据库（除了我想要的那个！）。幸运的是，我们的 IS 团队每晚备份数据库，我们可以恢复它，但使用回滚命令会容易得多。

## 命令

“使用数据库连接”部分简要提及了针对数据库发出命令的概念。命令最简单的形式是包含要发送到数据库的 SQL 语句的文本字符串。命令也可以是存储过程，或者是表名，该表将返回该表的所有列和所有行（换句话说，就是 SELECT * 风格的子句）。

可以通过将 SQL 子句作为参数传递给 Command 类的构造函数来构造命令，如本示例所示：

```
string source = "server=(local);" +
                "integrated security=SSPI;" +
                "database=Northwind;";
string select = "SELECT ContactName, CompanyName FROM Customers";
SqlConnection conn = new SqlConnection(source);
conn.Open();
SqlCommand cmd = new SqlCommand(select, conn);
```

`<provider>:Command` 类具有一个名为 CommandType 的属性，用于定义命令是 SQL 子句、对存储过程的调用，还是完整的表语句（仅从给定表中选择所有列和行）。下表总结了 CommandType 枚举。

| 命令类型 | 示例 |
| :--- | :--- |
| Text (默认) | String select = "SELECT ContactName FROM Customers";SqlCommand cmd = new SqlCommand(select, conn); |
| StoredProcedure | SqlCommand cmd = new SqlCommand("CustOrderHist", conn);cmd.CommandType = CommandType.StoredProcedure;cmd.Parameters.AddWithValue("@CustomerID", "QUICK"); |
| TableDirect | OleDbCommand cmd = new OleDbCommand("Categories", conn);cmd.CommandType = CommandType.TableDirect; |

执行存储过程时，可能需要向该过程传递参数。前面的示例直接设置了 @CustomerID 参数，尽管设置参数值还有其他方法，我们将在本章后面介绍。请注意，自 .NET 2.0 以来，AddWithValue() 方法已包含在命令参数集合中——而 Add(name, value) 成员已被标记为 Obsolete。如果你使用过这种构造用于调用存储过程的参数的原始方法，那么在重新编译代码时会收到编译器警告。我们建议你现在修改代码，因为 Microsoft 很可能在后续的 .NET 版本中删除旧方法。

> > TableDirect 命令类型仅对 OleDb 提供程序有效；如果你尝试将此命令类型与其他提供程序一起使用，它们将引发异常。

## 执行命令

定义命令后，需要执行它。根据你期望从该命令中返回的内容（如果有），有多种方式可以发出语句。`<provider>:Command` 类提供以下执行方法：

- `ExecuteNonQuery()` — 执行命令但不返回任何输出
- `ExecuteReader()` — 执行命令并返回类型化的 IDataReader
- `ExecuteScalar()` — 执行命令并返回任何结果集中第一行第一列的值

除这些方法外，SqlCommand 类还公开了以下方法：

- `ExecuteXmlReader()` — 执行命令并返回 XmlReader 对象，可用于遍历从数据库返回的 XML 片段

## ExecuteNonQuery()

`ExecuteNonQuery()` 方法通常用于 UPDATE、INSERT 或 DELETE 语句，其中唯一返回的值是受影响的记录数。但是，如果你调用带有输出参数的存储过程，此方法可以返回结果：

```
using System;
using System.Data.SqlClient;

public class ExecuteNonQueryExample
{
    public static void Main(string[] args)
    {
        string source = "server=local;" +
            "Integrated security=SSPI;" +
            "database=Northwind";
        string select = "UPDATE Customers " +
            "SET ContactName = 'Bob' +
```

