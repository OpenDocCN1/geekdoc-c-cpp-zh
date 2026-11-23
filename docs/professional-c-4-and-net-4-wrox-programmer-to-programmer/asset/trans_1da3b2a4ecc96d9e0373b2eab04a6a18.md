

以下代码生成一个 DataTable，它对应于图 30-6 所示的架构（但不涵盖列的可空性）：

```
public static void ManufactureProductDataTable(DataSet ds)
{
    DataTable products = new DataTable("Products");
    products.Columns.Add(new DataColumn("ProductID", typeof(int)));
    products.Columns.Add(new DataColumn("ProductName", typeof(string)));
    products.Columns.Add(new DataColumn("SupplierID", typeof(int)));
    products.Columns.Add(new DataColumn("CategoryID", typeof(int)));
    products.Columns.Add(new DataColumn("QuantityPerUnit", typeof(string)));
    products.Columns.Add(new DataColumn("UnitPrice", typeof(money)));
    products.Columns.Add(new DataColumn("UnitsInStock", typeof(short)));
    products.Columns.Add(new DataColumn("UnitsOnOrder", typeof(short)));
    products.Columns.Add(new DataColumn("ReorderLevel", typeof(short)));
    products.Columns.Add(new DataColumn("Discontinued", typeof(bool)));
    ds.Tables.Add(products);
}
```

你可以修改 DataRow 示例中的代码，以使用此新生成的表定义，如下所示：

```
string source = "server=(local);" +
    "integrated security=sspi;" +
    "database=Northwind;";
string select = "SELECT * FROM Products;";
SqlConnection conn = new SqlConnection(source);
SqlDataAdapter da = new SqlDataAdapter(select, conn);
DataSet ds = new DataSet();
ManufactureProductDataTable(ds);
da.Fill(ds, "Products");
foreach(DataRow row in ds.Tables["Products"].Rows)
Console.WriteLine("{0} from {1}", row[0], row[1]);
```

ManufactureProductDataTable() 方法创建一个新的 DataTable，逐个添加每个列，最后将其追加到 DataSet 中的表列表。DataSet 有一个索引器，它接受表名并将该 DataTable 返回给调用者。

前面的示例仍然不是真正的类型安全，因为正在对列使用索引器来检索数据。更好的做法是创建一个（或一组）从 DataSet、DataTable 和 DataRow 派生的类，为表、行和列定义类型安全的访问器。你可以自己生成此代码，这并不特别乏味，最终你会得到真正类型安全的数据访问类。

如果你不喜欢自己生成这些类型安全的类，帮助就在手边。.NET Framework 包含对本节开头列出的第三种方法的支持：使用 XML 架构来定义 DataSet 类、DataTable 类以及我们在此处描述的其他类。（有关此方法的更多详细信息，请参见本章后面的“XML 架构：使用 XSD 生成代码”部分。）

## 数据关系

编写应用程序时，通常需要获取并缓存各种信息表。DataSet 类是此信息的容器。使用常规 OLE DB 时，有必要提供一种奇怪的 SQL 方言来强制执行层次数据关系，而提供程序本身也并非没有其自身的微妙怪癖。

然而，DataSet 类从一开始就设计为可以轻松建立数据表之间的关系。本节中的代码展示了如何手动生成数据并用数据填充两个表。因此，即使你无法访问 SQL Server 或 Northwind 数据库，也可以运行此示例：

```
DataSet ds = new DataSet("Relationships");
ds.Tables.Add(CreateBuildingTable());
ds.Tables.Add(CreateRoomTable());
ds.Relations.Add("RoomBuilding",
    ds.Tables["Building"].Columns["BuildingID"],
    ds.Tables["Room"].Columns["BuildingID"]);
```

代码下载 DataRelationships.cs

本示例中使用的表如图 30-7 所示。它们包含主键和名称字段，Room 表将 BuildingID 作为外键。

![](img/70ec1e507fa16a933b9a183760a019c9_902_0.png)

### 图 30-7

这些表被刻意保持简单。以下代码展示了如何遍历 Building 表中的行并遍历关系以列出 Room 表中的所有子行：

```
foreach(DataRow theBuilding in ds.Tables["Building"].Rows)
{
    DataRow[] children = theBuilding.GetChildRows("Rooms");
    int roomCount = children.Length;
    Console.WriteLine("Building (0) contains (1) room(s)",
        theBuilding["Name"], roomCount);
    foreach(DataRow theRoom in children)
    {
        Console.WriteLine("Room: (0)", theRoom["Name"]);
    }
    // Loop through the Room table's children
    foreach(DataRow theRoom in theBuilding.GetChildRows("Rooms"))
    {
        Console.WriteLine("Room: (0)", theRoom["Name"]);
    }
}
```

DataSet 类与旧式层次 Recordset 对象之间的关键区别在于关系的呈现方式。在层次 recordset 对象中，关系被呈现为行中的伪列。该列本身是一个可以遍历的 Recordset 对象。然而，在 ADO.NET 中，关系仅通过调用 GetChildRows() 方法来遍历：

DataRow[] children = theBuilding.GetChildRows("Rooms");

此方法有多种形式，但前面的简单示例仅使用关系名称来遍历父行和子行。它返回一个行数组，可以如前面示例所示使用索引按需更新。

数据关系更有趣的地方在于它们可以双向遍历。你不仅可以从父表转到子行，还可以通过使用 DataTable 类上的 ParentRelations 属性，从子表查找父行（或多个父行）。该属性返回一个 DataRelationCollection，可以使用 [] 数组语法对其进行索引（例如，ParentRelations["Rooms"]），或者作为替代方案，可以调用 GetParentRows() 方法，如下所示：

```
foreach(DataRow theRoom in ds.Tables["Room"].Rows)
{
    DataRow[] parents = theRoom.GetParentRows("Rooms");
    foreach(DataRow theBuilding in parents)
    {
        Console.WriteLine("Building (0) contained in building (1)",
            theRoom["Name"], theBuilding["Name"]);
    }
}
```

有两种带有各种重载的方法可用于检索父行（或多个父行）：GetParentRows()（返回零个或多个行的数组）和 GetParentRow()（给定关系时检索单个父行）。

## 数据约束

DataTable 的用途不仅限于更改客户端上创建的列的数据类型。ADO.NET 允许你在列（或多个列）上创建一组约束，然后用于在数据中强制执行规则。

下表列出了运行时当前支持的约束类型，这些约束作为 System.Data 命名空间中的类体现。

| 约束 | 说明 |
| :--- | :--- |
| ForeignKeyConstraint | 强制执行 DataSet 中两个 DataTable 之间的链接。 |
| UniqueConstraint | 确保给定列中的条目是唯一的。 |

### 设置主键

与关系数据库中的表常见情况一样，你可以提供一个主键，该主键可以基于 DataTable 中的一个或多个列。

以下代码为 Products 表创建主键，该表的架构之前是手动构建的。请注意，表上的主键只是一种约束形式。当将主键添加到 DataTable 时，运行时还会在键列上生成唯一约束。这是因为实际上不存在名为 PrimaryKey 的约束类型——主键只是对一个或多个列的唯一约束。

```
public static void ManufacturePrimaryKey(DataTable dt)
{
    DataColumn[] pk = new DataColumn[1];
    pk[0] = dt.Columns["ProductID"];
    dt.PrimaryKey = pk;
}
```

代码下载 ManufacturedDataSet.cs

因为主键可以包含多个列，所以它被类型化为 DataColumn 数组。

表的主键可以通过将列数组分配给属性来简单地设置为这些列。

要检查表的约束，可以遍历 ConstraintCollection。对于前面代码生成的自动约束，约束的名称是 Constraint1。这不是一个非常有用的名称，因此为避免此问题，最好始终先在代码中创建约束，然后定义构成主键的列。

以下代码在创建主键之前命名约束：

```
DataColumn[] pk = new DataColumn[1];
pk[0] = dt.Columns["ProductID"];
dt.Constraints.Add(new UniqueConstraint("PK_Products", pk[0]));
dt.PrimaryKey = pk;
```

唯一约束可以应用于任意数量的列。

### 设置外键

除了唯一约束外，DataTable 类还可以包含外键约束。这些约束主要用于强制执行主/详细关系，但也可用于在列之间复制

