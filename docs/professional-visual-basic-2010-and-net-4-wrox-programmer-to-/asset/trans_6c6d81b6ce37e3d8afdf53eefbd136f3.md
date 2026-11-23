

http://api.local.yahoo.com/MapsService/V1/geocode?appid=YahooDemo&street=701+First+Street&city=Sunnyvale&state=CA&country=USA

虽然 YahooDemo appid 可用于测试，但有时可能无法使用。每个 appid 的查询限制为 5,000 次请求，因此如果一天内有多个人调用地理编码器，请求将失败。因此，您应该申请自己的 appid 用于测试，并用您自己的 appid 替换前面的 appid，您可以在以下网页获取：

http://api.search.yahoo.com/webservices/register/application

> 请注意，前面的代码使用 StringBuilder 构建查询。为什么不直接连接字符串来创建查询呢？有几个原因，但最重要的是性能原因。因为 Visual Basic 中的字符串是不可变的，连接每次都需要创建新字符串。例如，简单表达式 `s = s & "Hello" & s` 实际上会创建五个字符串，其中两个会立即被丢弃。StringBuilder 类的设计目的是避免这种重复创建和销毁对象，生成的代码比简单的字符串连接性能好得多。

构建查询后，将使用 XmlReader 执行查询。对 Yahoo 地理编码器的调用返回的 XML 如下所示：

```
<?xml version="1.0" ?>
<ResultSet xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
           xmlns="urn:yahoo:maps">
    <Result precision="zip">
        <warning>The exact location could not be found.</warning>
        <Latitude>37.410489</Latitude>
        <Longitude>-122.024854</Longitude>
    </Result>
    <Address>701 FIRST AVE</Address>
    <City>SUNNYVALE</City>
    <State>CA</State>
    <Zip>94089-1019</Zip>
    <Country>US</Country>
</Result>
</ResultSet>
```

虽然可以将所有内容加载到 XmlDocument 中进行处理，但 XmlReader 通常更快。此外，因为真正需要的只是纬度和经度这两个值，使用 XmlReader 使代码能够快速提取这两个值，而无需加载所有其他数据的开销。由于 XmlReader 类实现了 IDisposable，您应通过在 `Try ... Finally` 块中将对象设置为 Nothing，或使用 Using 语句，来确保正确处理和释放该类：

```
Using xlReader = XmlReader.Create(query.ToString())
    While xlReader.Read()
        If xlReader.StartElement("Latitude") Then
            'Longitude directly follows latitude in the result xml
            result.Latitude = Double.Parse(xlReader.ReadElementString())
            result.Longitude = Double.Parse(xlReader.ReadElementString())
        End If
    End While
End Using
```

如第 9 章所示，您使用共享的 Create 方法创建 XmlReader。该方法有多个重载版本。在此示例中，使用 URL 的字符串版本来创建 XmlReader。然后代码循环处理生成的 XML，直到找到纬度元素的起始元素。如您所知，这两个值相邻；代码随后可以访问它们并停止读取。图 12-26 显示了在 SQL Server Management Studio 中测试此新函数。

![](img/855329d412afe94041d9d66af91073f1_525_0.png)

图 12-26

## 使用用户定义的函数

尽管 fnGetLocation 函数是用 Visual Basic 编写的，但您仍然可以从 T-SQL 使用此函数。这意味着对于给定的 SQL Server 对象，您可以使用 Visual Basic 或 T-SQL，具体取决于哪种更适合该场景。以下代码显示了用于插入新商店的过程。此过程是用 T-SQL 编写的，但它会调用用 Visual Basic 编写的函数。或者，您可以创建一个插入触发器，调用该函数来确定商店的位置。

```
CREATE PROCEDURE dbo.procInsertStore
(
    @name nvarchar(50),
    @street nvarchar(512),
    @city nvarchar(50),
    @state char(2),
    @zip varchar(50)
)
AS
/* need to populate location */
DECLARE @loc AS Location;
SET @loc = dbo.fnGetLocation(@street, @city, @state, @zip);
INSERT INTO dbo.Store (Name, Street, City, State, Zip, GeoLocation)
OUTPUT INSERTED.Id
VALUES (@name, @street, @city, @state, @zip, @loc);
RETURN @@IDENTITY
```

存储过程使用该函数和用户定义类型，就像使用用 T-SQL 编写的相同对象一样。在存储商店数据之前，它会调用 Web 服务来确定位置的纬度和经度，然后将数据存储在表中。

现在我们可以向三个表中添加数据了。使用存储过程添加几家商店（参见图 12-27）。实际数据并不那么重要，但拥有相对接近的多家商店以后会很有用。

| id | 名称 | 街道 | 城市 | 州 | 邮编 | 描述 |
|---|---|---|---|---|---|---|
| 1 | 商店 #1 | 337 1st Avenue... | Bellevue | WA | NULL | ... |
| 2 | 商店 #2 | 101 Main St... | Bothell | WA | ... | ... |
| 3 | 商店 #11 | 611 Broadway... | New York | NY | ... | ... |
| 4 | 商店 #23 | 211 6th St... | New York | NY | ... | ... |
| 5 | 商店 #31 | 310 W 9th St... | Chicago | IL | ... | ... |
| | 商店 #4 | 2301 W Cermak... | Chicago | IL | ... | ... |
| | 商店 #5 | NULL | NULL | NULL | NULL | NULL |

图 12-27

同样，向 Products 表中添若干项（参见图 12-28）。同样，数据本身并不重要，只需确保有多种可供选择的物品即可。

| id | 名称 | 价格 |
|---|---|---|
| 1 | Widget | 3.5000 |
| 2 | Doodad | 12.9900 |
| 3 | Thingie | 4.9500 |
| 4 | Whatchamacallit | 52.9800 |
| 5 | MacGuffin | 99.9900 |
| | | NULL |

图 12-28

最后，向 Stock 表中添加数据（参见图 12-29）。对每个商店和产品组合使用单个条目。确保手头有各种数量以供测试。

现在我们有了一些可用的数据，以及一个用于确定任何地址纬度和经度的函数，我们准备好研究如何在 Visual Basic 中创建存储过程，以查找距离客户最近且有可用库存的商店。

## 创建存储过程

与用户定义的类型和函数一样，您使用特性将方法标识为存储过程。对于存储过程，此特性为 Microsoft.SqlServer.Server.SqlProcedureAttribute。此特性基本上是一个标记特性；其他参数对代码行为没有显著影响。

在 Visual Basic 中创建存储过程时，应牢记一些注意事项。首先，也是最重要的，是上下文。您的代码不再作为独立应用程序运行，而是在 SQL Server 内运行。需要长时间处理的任务会占用您所使用的资源，使其他代码无法使用这些资源，这可能导致数据库响应变慢，进而引发更多延迟。因此，请始终注意您使用的资源以及锁定资源的时间。

在 Visual Basic 中创建存储过程时，第二个主要考虑因素是数据连接。编写访问数据的独立 Visual Basic 代码时，需要创建与实现 IDbConnection 的类的连接，通常是 SqlConnection 或 OleDbConnection。使用的连接字符串用于标识数据库、用户 ID 等。但是，在存储过程中，您是在 SQL Server 本身的上下文中运行，因此大部分信息都是多余的，这使得连接到数据源更加容易。

| 商店ID | 产品ID | 数量 |
|---|---|---|
| 1 | 2 | 0 |
| 1 | 3 | 0 |
| 1 | 4 | 0 |
| 1 | 4 | 4 |
| 2 | 1 | 2 |
| 2 | 2 | 2 |
| 2 | 3 | 0 |
| 2 | 4 | 0 |
| 2 | 5 | 1 |
| 3 | 1 | 1 |
| 3 | 2 | 4 |
| 3 | 3 | 2 |
| 3 | 4 | 4 |
| 3 | 5 | 2 |
| 4 | 1 | 0 |
| 4 | 2 | 0 |
| 4 | 3 | 3 |
| 4 | 4 | 0 |
| 4 | 5 | 1 |
| 5 | 1 | 4 |
| 5 | 2 | 0 |
| 5 | 3 | 4 |
| 5 | 4 | 4 |
| 5 | 5 | 0 |

图 12-29

```
Using connection As New SqlConnection("context connection=true")
    ...'work with the data here
End Using
```

连接字符串现在简化为相当于“代码运行的位置”。用户 ID、数据库和其他参数由代码运行的上下文隐含。

连接到数据库后，其余代码基本上与使用其他 ADO.NET 代码时相同。这意味着将访问 SQL Server 的代码迁移为存储过程运行相当容易：更改用于连接数据库的连接字符串，并添加 SqlProcedure 特性。

## 从存储过程返回数据

执行获取数据所需的操作后，您显然需要将其发送回用户。使用常规 ADO.NET 时，您会创建 DataSet 或 SqlDataReader，并使用该类的方法和属性提取数据。但是，存储过程内运行的数据访问代码是在 SQL Server 的上下文中运行的，存储过程必须与其他存储过程的行为方式相同。此外，您的存储过程可能实际上是从 T-SQL 调用的，T-SQL 不了解 DataSet 或 IDataReader 数据类型。因此，您必须稍微更改代码以实现此行为。

使用 ADO.NET 返回数据时，通常有几种选项。第一个选项取决于您需要返回单个值还是一行或多行数据。

### 返回单个值

如果要从存储过程返回单个值，则应将存储过程创建为子过程。返回的数据应为子过程的 ByRef 参数。最后，需要使用 System.Runtime.InteropServices.Out 特性将此参数标记为 out 参数。例如，如果您尝试创建一个返回所选商店中所有可用物品总值的存储过程，则会创建类似于以下过程的内容：

```
Imports System
Imports System.Data
Imports System.Data.SqlClient
Imports System.Data.SqlTypes
Imports Microsoft.SqlServer.Server
Imports System.Runtime.InteropServices
Partial Public Class StoredProcedures
    <Microsoft.SqlServer.Server.SqlProcedure()>
    Public Shared Sub procGetStoreInventoryValue(ByVal storeID As Int32,
        <Out()> ByRef totalValue As SqlMoney)
        Dim query As String =
            "SELECT Products.ProductID, Products.ProductName, Products.QuantityPerUnit," &
            "Products.UnitPrice, Stock.Quantity, Stock.UnitCost) as total* &"
            "FROM Products INNER JOIN Stock ON " &
            "Products.ID = Stock.ProductID & "
            "WHERE Stock.storeID = @storeID"
        Using conn As New SqlConnection("context connection = true")
            Using cmd As New SqlCommand(query, conn)
                cmd.Parameters.Add("@storeID", SqlDbType.Int).Value = storeID
                totalValue = CSng(cmd.ExecuteScalar(), SqlMoney)
            End Using
        End Using
    End Sub
End Class

