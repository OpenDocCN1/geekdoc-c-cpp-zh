
在每个表中。可以使用每个表中的多个列构建关系，使用键列的 DataColumn 对象数组。当关系添加到 DataRelationCollection 时，可以选择性地添加 ForeignKeyConstraints，以禁止任何会使关系失效的更改。

## 扩展属性

DataSet（以及 DataTable 和 DataColumn）具有 ExtendedProperties 属性。ExtendedProperties 是一个 PropertyCollection，用户可以在其中放置自定义信息，例如用于生成结果集的 SELECT 语句，或指示数据生成时间的日期/时间戳。由于 ExtendedProperties 包含自定义信息，因此这是存储有关 DataSet（或 DataTable 或 DataColumn）的额外用户定义数据的好位置，例如应刷新数据的时间。ExtendedProperties 集合会与 DataSet（以及 DataTable 和 DataColumn）的架构信息一起持久化。以下代码示例向 DataSet 添加一个过期属性：

```
Private Sub _extendedDataSetButton_Click(ByVal sender As System.Object,
   ByVal e As System.EventArgs) Handles _extendedDataSetButton.Click
   ' Build the SQL and Connection strings
   Dim connectionString As String = "Integrated Security=SSPI;"
   Dim dataAdapter As SqlDataAdapter = GetPubsConnection()
   ' Initialize the SqlDataAdapter with the SQL
   ' and connection strings, and then use the
   ' SqlDataAdapter to fill the DataSet with data.
   Dim dataSet As New DataSet()
   dataAdapter.Fill(dataSet, "Authors")
   Dim newRow As DataRow = dataSet.Tables("Authors").NewRow()
   ' Add an extended property called "expiration."
   ' Set the value to the current date + 1 hour.
   dataSet.ExtendedProperties.Add("expiration",
      DateAdd(DateInterval.Hour, 1, Now))
   MessageBox.Show(dataSet.ExtendedProperties("expiration").ToString,
      "Authors Expiration")
End Sub
```

来自 AdoNetFeaturesTest 项目的代码片段

此代码首先使用作者表填充 DataSet。然后它添加一个名为 expiration 的新扩展属性，并将其值设置为当前日期和时间加一小时。然后您只需将其读回即可。如您所见，向 DataSet 对象添加扩展属性非常简单。同样的模式也适用于 DataTable 和 DataColumn 对象。

## 创建和使用 DataSet 对象

ADO.NET DataSet 是数据的内存驻留表示，它提供一致的关系编程模型，无论其包含的数据源自何处。DataSet 表示一组完整的数据，包括包含、排序和约束数据的表，以及表之间的关系。使用 DataSet 的优势在于，其包含的数据可以来自多个来源，并且将来自多个来源的数据加载到 DataSet 中相对容易。此外，您可以在 DataSet 的 DataTable 之间定义自己的约束。

使用 DataSet 有多种方法，可以独立或组合使用：

- 以编程方式在 DataSet 中创建 DataTable、DataRelation 和约束，并使用数据填充它们。
- 使用 DataAdapter 从现有 RDBMS 填充 DataSet 或 DataTable。
- 使用 XML 加载和持久化 DataSet 或 DataTable。
- 从 XSD 架构文件加载 DataSet。
- 从 DataReader 加载 DataSet 或 DataTable。

以下是 DataSet 对象的典型使用场景：

- 1. 客户端向 Web 服务发出请求。
- 2. 基于此请求，Web 服务使用 DataAdapter 从数据库填充 DataSet，并将 DataSet 返回给客户端。
- 3. 客户端随后查看数据并进行修改。
- 4. 查看和修改数据完成后，客户端将修改后的 DataSet 传回 Web 服务，Web 服务再次使用 DataAdapter 将返回的 DataSet 中的更改与数据库中的原始数据进行协调。
- 5. Web 服务随后可能会返回一个反映数据库中当前值的 DataSet。
- 6. 可选地，客户端随后可以使用 DataSet 类的 Merge 方法将返回的 DataSet 与客户端现有的 DataSet 副本合并；Merge 方法将接受成功的更改，并将失败的更改标记为错误。

ADO.NET DataSet 的设计使得此场景相对容易实现。由于 DataSet 是无状态的，因此可以在服务器和客户端之间安全传递，而不会占用数据库连接等服务器资源。尽管 DataSet 是作为 XML 传输的，但 Web 服务和 ADO.NET 会自动将数据的 XML 表示与 DataSet 相互转换，从而创建一个丰富且简化的编程模型。

此外，由于 DataSet 是作为 XML 流传输的，非 ADO.NET 客户端可以使用 ADO.NET 客户端使用的同一 Web 服务。同样，ADO.NET 客户端可以通过将任何客户端 DataSet 作为 XML 发送到 Web 服务，并将从 Web 服务返回的任何 XML 作为 DataSet 使用，从而轻松与非 ADO.NET Web 服务交互。但是，请注意数据大小；如果 DataSet 包含大量行，将会占用大量带宽。

## 以编程方式创建 DataSet 对象

您可以以编程方式创建 DataSet 对象，以在程序中用作数据结构。如果您有需要传递到另一个对象方法的复杂数据，这将非常有用。例如，在创建新客户时，您无需将 20 个关于新客户的参数传递给方法，只需将包含所有客户信息的以编程方式创建的 DataSet 对象传递给对象方法即可。此外，这有助于维护您的软件，因为不再需要维护所有处理多个参数的函数，它们只需接收一个数据集即可。如果数据结构发生更改，您的函数无需更改。

以下是构建由相关表组成的 ADO.NET DataSet 对象的代码：

```
Private Sub _buildAnADONET_DataSet_Click(ByVal sender As System.Object,
    ByVal e As System.EventArgs) _
    Handles _buildDataSetButton.Click

Dim customerOrders As New Data.DataSet("CustomerOrders")
Dim customers As Data.DataTable = customerOrders.Tables.Add("Customers")
Dim orders As Data.DataTable = customerOrders.Tables.Add("Orders")

Dim row As Data.DataRow

With customers
    .Columns.Add("CustomerID", Type.GetType("System.String"))
    .Columns.Add("FirstName", Type.GetType("System.String"))
    .Columns.Add("LastName", Type.GetType("System.String"))
    .Columns.Add("Phone", Type.GetType("System.String"))
    .Columns.Add("Email", Type.GetType("System.String"))
End With

With orders
    .Columns.Add("CustomerID", Type.GetType("System.Int32"))
    .Columns.Add("OrderID", Type.GetType("System.Int32"))
    .Columns.Add("OrderAmount", Type.GetType("System.Double"))
    .Columns.Add("OrderDate", Type.GetType("System.DateTime"))
End With
customerOrders.Relations.Add("CustomerOrders",
    customerOrders.Tables("Customers").Columns("CustomerID"),
    customerOrders.Tables("Orders").Columns("CustomerID"))
row = customerOrders.NewRow()
row("CustomerID") = 1
row("FirstName") = "Foo"
row("LastName") = "Bar"
row("Phone") = "555-1212"
row("Email") = "foobar@bar.com"
customers.Rows.Add(row)
row = orders.NewRow()
row("OrderID") = 22
row("OrderAmount") = 0
row("OrderDate") = #11/10/1997#
orders.Rows.Add(row)
MessageBox.Show(customerOrders.GetXml, "Customer Orders")
End Sub
```

来自 AdoNetFeaturesTest 项目的代码片段

以下是 DataSet 生成的 XML 的外观：

```
<CustomerOrders>
  <Customers>
    <CustomerID>1</CustomerID>
    <FirstName>Foo</FirstName>
    <LastName>Bar</LastName>
    <Phone>555-1212</Phone>
    <Email>foobar@bar.com</Email>
  </Customers>
  <Orders>
    <CustomerID>1</CustomerID>
    <OrderID>22</OrderID>
    <OrderAmount>0</OrderAmount>
    <OrderDate>1997-11-10T00:00:00.0000</OrderDate>
  </Orders>
</CustomerOrders>
```

首先定义一个名为 CustomerOrders 的 DataSet 对象。然后创建两个表：一个用于客户（customers），一个用于订单（orders）。然后定义表的列。请注意，您调用 DataSet 的 Tables 集合的 Add 方法。然后定义每个表的列，并在 DataSet 中基于 CustomerID 列在 customers 表和 orders 表之间创建关系。最后，为表创建 DataRow 实例，添加数据，然后将行追加到 DataTable 对象的 Rows 集合中。

> 如果创建没有名称的 DataSet 对象，则会为其指定默认名称 NewDataSet。

## ADO.NET DataTable 对象

DataSet 由表、关系和约束的集合组成。在 ADO.NET 中，DataTable 对象用于表示 DataSet 中的表。DataTable 表示一个内存中关系数据表。数据驻留在其所在的 .NET 应用程序中，但可以使用 DataAdapter 从 SQL Server 等数据源填充。
