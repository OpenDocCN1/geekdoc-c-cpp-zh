
由于此存储过程并未真正执行任何数据处理或数学计算，因此最好使用 T-SQL 来创建它。

该过程非常基本：它使用当前连接执行一段 SQL，并返回该 SQL 的值。与之前一样，`SqlConnection` 和 `SqlCommand` 值是使用新的 `using` 语句创建的。这确保了在代码块完成时，它们会被释放，从而释放所使用的内存。

就像在其他代码中使用 `ByRef` 参数一样，在过程中对变量所做的任何更改都会反映在方法之外。`Out` 属性将此扩展，以将参数标识为需要从应用程序封送出的值。它用于更改 `ByRef` 变量的行为。通常，`ByRef` 变量是一个输入/输出值。在调用时，您至少必须使其可用。通过用 `Out` 属性标记它，您将其标记为不具有此要求。

## 返回多个值

如果您想返回一行或多行数据，事情会变得稍微复杂一些。从某种意义上说，您的代码需要复制在 SQL Server 中执行存储过程时通常会发生的数据传输。数据必须以某种方式传输到 TDS（表数据流）。如何创建此 TDS？幸运的是，SQL Server 通过 `SqlPipe` 类为您提供了一种方法。`SqlContext` 类通过其 `Pipe` 属性提供对 `SqlPipe` 类的访问。如表 12-7 所示，`SqlPipe` 类具有多种可用于将数据返回给调用存储过程的代码的方法：

### 表 12-7：用于返回数据的 SqlPipe 类方法

| 方法 | 描述 |
| :--- | :--- |
| ExecuteAndSend | 接受一个 `SqlCommand`，执行它并返回结果。这是可用于返回数据的最高效方法，因为它不需要生成任何内存结构。 |
| Send(SqlDataReader) | 接受一个 `SqlDataReader` 并将结果数据流式传输到客户端。此方法比前一种方法稍慢，但在返回前需要对数据进行任何处理时推荐使用。 |
| Send(SqlDataRecord) | 将单行数据返回到客户端。如果您正在生成数据且只需发送回单行，则此方法很有用。 |
| Send(String) | 将消息返回到客户端。然而，这与标量字符串值不同。相反，它旨在向客户端发送信息性消息。发送回的信息可以使用 SqlConnection 的 InfoMessage 事件检索。 |
| SendResultsStart | 用于标记多行数据块的开始。此方法接受一个 `SqlDataRecord`，用于标识后续 SendResultsRow 调用中将发送的列。在返回到客户端之前必须构建多行数据时，此方法最有用。 |
| SendResultsRow | 用于将 `SqlDataRecord` 发送回客户端。您必须已经使用匹配的 SqlDataRecord 调用了 SendResultsStart，否则将发生异常。 |
| SendResultsEnd | 标记多行数据块传输的结束。这只能在先调用 SendResultsStart，并可能调用一次或多次 SendResultsRow 之后调用。如果未调用此方法，则任何其他尝试使用 SqlPipe 的操作都会导致异常。 |

如果您只想执行一段 SQL 并返回结果数据，请使用 `ExecuteAndSend` 方法。（实际上，在这种情况下，您可能应该使用 T-SQL，但可能存在在 Visual Basic 中这样做的合理情况。）此方法避免了创建任何内存结构以中间形式保存数据所涉及的开销。相反，它就像过程用 T-SQL 编写时一样流式传输数据。

返回数据的下一个最常用方法是接受 SqlDataReader 的 Send 方法版本。使用此方法，您的代码可以返回由 SqlDataReader 指向的数据块。此方法以及接受 SqlDataRecord 的 Send 方法版本，通常在返回前需要对数据进行一些处理时使用。它们确实需要创建一些内存结构，因此它们返回数据的速度不如 ExecuteAndSend 方法快。

接受 SqlDataRecord 对象的 Send 方法版本可用于构建和返回单行数据（或在使用 SendResultsRow 时）的便捷方法。

SqlDataRecord 类是 Microsoft.SqlServer.Server 命名空间中新增的类，表示单行数据。为什么需要新的数据类型？为什么不直接使用 DataSet？创建者需要一个能够转换为 SQL Server 使用的表数据流格式的对象，而 DataSet 需要为此添加该功能。

返回 SqlDataRecord 有两种方式。如果只需要返回单行数据，则使用 Send(SqlDataRecord) 方法。如果将返回多条记录，则使用 SendResultsStart、SendResultsRow 和 SendResultsEnd 方法（见下文）。在每种情况下，您都负责创建并填充 SqlDataRecord 中每个列的值。

SqlDataRecord 中的列使用 SqlMetaData 类定义。每个列都需要定义一个单独的 SqlMetaData 对象实例，SqlDataRecord 的构造函数接受这些对象的参数数组。每个 SqlMetaData 对象定义列的数据类型、大小和最大长度（如果适用）。以下代码创建一个带有四列的 SqlDataRecord：

```vb
Dim rec As SqlDataRecord
rec = New SqlDataRecord(
    New SqlMetaData("col1", SqlDbType.Int),
    New SqlMetaData("col2", SqlDbType.VarChar, 25),
    New SqlMetaData("col3", SqlDbType.Float),
    New SqlMetaData("col4", SqlDbType.Text, 512))
```

您可以通过两种方式从每个列中检索数据。可以使用 GetValue 方法，它将 SqlDataRecord 中第 n 列存储的值作为对象返回，也可以使用众多 GetXXX 方法之一将数据作为特定数据类型返回，其中 XXX 是所需的类型。例如，要将前面示例中第二列存储的值作为字符串返回，请使用 GetString(1)。同样，还有 SetValue 和 SetXXX 方法用于设置每个列的值。

创建 SqlDataRecord 并填充其值后，可以通过将其传递给 SqlPipe 的 Send 方法将其返回到客户端，如以下代码所示：

```vb
rec.SetInt32(0, 42)
rec.SetString(1, "Some string")
rec.SetFloat(2, 3.14)
rec.SetString(3, "Some longer string")
SqlContext.Pipe.Send(rec)
```

接受字符串的 Send 方法版本与其他两个变体略有不同。与其返回数据，Send(String) 版本的意图是将信息返回给调用应用程序；它相当于 T-SQL print 语句。您可以通过向 SqlConnection 的 InfoMessage 事件添加处理程序来接收此数据。

SqlPipe 用于返回多行数据的最后三种方法一起使用。SendResultsStart 标记一组行的开始，SendResultsRow 用于发送每一行，SendResultsEnd 标记一组行的结束。

除了标记数据块的开始外，SendResultsStart 还用于定义返回数据的结构。这是通过使用 SqlDataRecord 实例来完成的。调用 SendResultsStart 后，您可以使用的 SqlPipe 唯一有效方法是 SendResultsRow 和 SendResultsEnd。调用任何其他方法都会导致异常。每次调用 SendResultsRow 发送回的记录应与 SendResultsStart 方法中定义的结构匹配。事实上，为了节省服务器资源，最好为所有这些调用使用相同的 SqlDataRecord 实例。如果为每一行创建一个新的 SqlDataRecord，则会浪费内存，因为这些对象中的每一个都将被标记为垃圾回收。因此，使用这三种方法的基本过程将类似于以下内容（cols 变量指向准备好的 SqlMetaData 对象集合）：

```vb
Dim rec As New SqlDataRecord(Cols)
SqlContext.Pipe.SendResultsStart(rec)
For I As Integer = 1 To 10
    Dim rec2 As Integer = I
    rec.SetInt32(0, I)
    rec.SetString(1, "Row #" & I.ToString())
    rec.SetSqlFloat(2, I * Math.PI)
    rec.SetSqlString(3, "Information about row #" & I.ToString())
    SqlContext.Pipe.SendResultsRow(rec)
Next
SqlContext.Pipe.SendResultsEnd()
```

以下代码显示了完整的类，包括用于确定最近有可用库存商店的存储过程：

```vb
Imports System
Imports System.Data
Imports System.Data.SqlClient
Imports System.Data.SqlTypes
Imports Microsoft.SqlServer.Server
Imports System.Collections.Generic
Imports System.Data.SqlTypes.Generic
Partial Public Class StoreProcedures
<Microsoft.SqlServer.Server.SqlProcedure()>
Public Shared Sub procGetClosestStoreWithStock(ByVal street As SqlString,
ByVal city As SqlString,
ByVal state As SqlString,
ByVal zip As SqlString,
ByVal productID As SqlInt32,
ByVal quantity As SqlInt32)
Dim conn As SqlConnection = New SqlConnection("context connection=true")
Dim cmd As SqlCommand = New SqlCommand("SELECT Id, Name, Street, City, " &
"State, Zip, GeoLocation & " &
"FROM Stores INNER JOIN Stock on Stores.id = Stock.StoreId " &
"WHERE ProductId = @productId & " &
"AND Stock.Quantity >= @quantity & " &
"ORDER BY Stock.Quantity DESC")
Dim dr As SqlDataReader
Dim result As SqlDataReader = Nothing
Dim minDistance As Double = Double.MaxValue
loc = UserDefinedFunctions.FindGeoLocation(street, city, state, zip)
Using connection As New SqlConnection("context connection=true")
connection.Open()
'pipe is used to return data to the user
Dim pipe As SqlPipe = SqlContext.Pipe
'get stores with stock
Using cmd As New SqlCommand(query, connection)
With cmd.Parameters
.Add("@productID", SqlDbType.Int).Value = productID
.Add("@quantity", SqlDbType.Int).Value = quantity
End With
dr = cmd.ExecuteReader()
'find the closest store
Dim distance As Double
Dim smallestDistance = Double.MaxValue
Dim storeLoc As Location
Dim rowData(6) As Object
```
