
```
Console.WriteLine("Default = {0}", row[dc.DataRowVersion.Default]);
Console.WriteLine("Original = {0}", row[dc.DataRowVersion.Original]);
}
}
```

整行具有一个名为 RowState 的状态标志，可用于在将行持久化回数据库时确定需要对行执行什么操作。RowState 属性用于跟踪对 DataTable 所做的所有更改，例如添加新行、删除现有行以及更改表中的列。当数据与数据库协调时，行状态标志用于确定应发生哪些 SQL 操作。下表概述了 DataRowState 枚举定义的标志：

| DATAROWSTATE 值 | 说明 |
|---|---|
| Added | 指示该行已新添加到 DataTable 的 Rows 集合中。客户端上创建的所有行都设置为该值，并在与数据库协调时最终会发出 SQL INSERT 语句。 |
| Deleted | 指示该行已通过 DataRow.Delete 方法标记为从 DataTable 中删除。该行仍存在于 DataTable 中，但通常不会在屏幕上可见（除非已明确设置 DataView）。DataTable 中标记为删除的行在协调时会从数据库中删除。 |
| Detached | 指示行在创建后立即处于此状态，也可以通过调用 DataRow.Remove 返回到此状态。分离的行不被视为任何数据表的一部分，因此，对于处于此状态的行不会发出任何 SQL。 |
| Modified | 指示如果任何列的值已更改，则该行将被修改。 |
| Unchanged | 指示自上次调用 AcceptChanges 以来，该行未发生更改。 |

行的状态也取决于对行调用了哪些方法。AcceptChanges 方法通常在成功更新数据源后调用——即在将更改持久化到数据库之后。

修改 DataRow 中数据的最常见方法是使用索引器；但是，如果需要进行多项更改，也应考虑使用 BeginEdit 和 EndEdit 方法。

当对 DataRow 中的列进行更改时，会在该行的 DataTable 上引发 ColumnChanging 事件。这样你就可以重写 DataColumnChangeEventArgs 类的 ProposedValue 属性并按需更改它。这是对列值进行数据验证的一种方法。如果在更改前调用 BeginEdit，则不会引发 ColumnChanging 事件，这样你可以进行多项更改，然后调用 EndEdit 来持久化这些更改。如果要恢复到原始值，请调用 CancelEdit。

DataRow 可以以某种方式与其他数据行关联。这使得可以在行之间创建可导航的链接，这在主/从场景中很常见。DataRow 包含一个 GetChildRows 方法，该方法将返回与当前行位于同一 DataSet 中的另一个表中的关联行数组。这些内容将在本章后面的“数据关系”部分中讨论。

## 架构生成

可以通过三种方式创建 DataTable 的架构：

- 让运行时为你完成。
- 编写代码创建表。
- 使用 XML 架构生成器。

以下各节将描述这三种替代方案。

## 运行时架构生成

前面所示的 DataRow 示例提供了以下用于从数据库选择数据并填充 DataSet 类的代码：

```
SqlDataAdapter da = new SqlDataAdapter(select, conn);
DataSet ds = new DataSet();
da.Fill(ds, "Customers");
```

这很易于使用，但有一些缺点。例如，你只能使用默认列名，这可能对你有效；但在某些情况下，你可能希望将物理数据库列（例如 PKID）重命名为更用户友好的名称。为解决此问题，你可以在 SQL 子句中为列设置别名，例如 SELECT PID AS PersonID FROM PersonTable；不过，最好不要在 SQL 中重命名列，因为列只需要在屏幕上有一个“好看”的名称。

自动 DataTable/DataColumn 生成的另一个潜在问题是，你无法控制运行时为你的数据选择的列类型。它在为你确定正确的数据类型方面做得相当不错，但和往常一样，存在你需要更多控制的场景。例如，你可能为给定列定义了枚举类型，以简化针对你的类编写的用户代码。如果接受运行时生成的默认列类型，该列很可能是一个具有 32 位范围的整数，而不是带有预定义选项的枚举。

| 列名 | 数据类型 | 允许为空 |
|---|---|---|
| ProductID | int | |
| ProductName | nvarchar(40) | ☑ |
| SupplierID | int | |
| CategoryID | int | ☑ |
| QuantityPerUnit | nvarchar(20) | ☑ |
| UnitPrice | money | ☑ |
| UnitsInStock | smallint | ☑ |
| UnitsOnOrder | smallint | ☑ |
| ReorderLevel | smallint | ☑ |
| Discontinued | bit | |

图 32-6

## 手动编写架构

生成创建 DataTable（包含关联 DataColumn）的代码相当容易。本节中的示例访问 Northwind 数据库中的 Products 表（如图 32-6 所示）。

以下代码创建与图 32-6 所示架构对应的 DataTable（但不涵盖列的可空性）：

```
public static void ManufactureProductDataTable(DataSet ds)
{
    DataTable products = new DataTable("Products");
    products.Columns.Add(new DataColumn("ProductID", typeof(int)));
    products.Columns.Add(new DataColumn("ProductName", typeof(string)));
    products.Columns.Add(new DataColumn("SupplierID", typeof(int)));
    products.Columns.Add(new DataColumn("CategoryID", typeof(int)));
    products.Columns.Add(new DataColumn("QuantityPerUnit", typeof(string)));
    products.Columns.Add(new DataColumn("UnitPrice", typeof(decimal)));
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
    "Integrated Security=sspi," +
    "database=Northwind";
string select = "SELECT * FROM Products";
SqlConnection conn = new SqlConnection(source);
SqlDataAdapter da = new SqlDataAdapter(select, conn);
DataSet ds = new DataSet();
ManufactureProductDataTable(ds);
da.Fill(ds, "Products");
foreach (DataRow row in ds.Tables["Products"].Rows)
    Console.WriteLine("{0} from {1}", row[0], row[1]);
```

ManufactureProductDataTable 方法创建一个新 DataTable，逐个添加每个列，并将表追加到 DataSet 中的表列表。DataSet 具有一个索引器，它接受表名并将该 DataTable 返回给调用者。

前面的示例仍然不是类型安全的，因为正在对列使用索引器来检索数据。更好的做法是创建一个（或一组）从 DataSet、DataTable 和 DataRow 派生的类，为表、行和列定义类型安全的访问器。你可以自己生成此代码；这并不特别繁琐，最终你将获得类型安全的数据访问类。

如果你不喜欢自己生成这些类型安全的类，那么有现成的帮助。.NET Framework 包含对本节开头列出的第三种方法的支持：使用 XML 架构来定义 DataSet 类、DataTable 类以及我们在此处描述的其他类。（有关此方法的更多详细信息，请参阅本章后面的“XML 架构：使用 XSD 生成代码”部分。）

## 数据关系

编写应用程序时，通常需要获取并缓存各种信息表。DataSet 类是此信息的容器。使用常规 OLE DB 时，有必要提供一种奇怪的 SQL 方言来强制实施层次数据关系，而提供程序本身也并非没有其自身的微妙怪癖。

然而，DataSet 类从设计之初就是为了轻松建立数据表之间的关系。本节中的代码展示了如何手动生成数据并用数据填充两个表。因此，即使你无法访问 SQL Server 或 Northwind 数据库，也可以运行此示例：

```
DataSet ds = new DataSet("Relationships");
ds.Tables.Add(CreateBuildingTable());
ds.Tables.Add(CreateRoomTable());
ds.Relations.Add("Rooms",
    ds.Tables["Building"].Columns["BuildingID"],
    ds.Tables["Rooms"].Columns["BuildingID"]);
```

本示例中使用的表如图 32-7 所示。它们包含主键和名称字段，其中 Room 表将 BuildingID 作为外键。

![](img/9fdff676649c44eb6299d9627f96c2c3_1003_0.png)

图 32-7

这些表被刻意保持简单。以下代码展示了如何遍历建筑表中的行并遍历关系以列出 Room 表中的所有子行：

```
foreach (DataRow theBuilding in ds.Tables["Building"].Rows)
{
    DataRow[] children = theBuilding.GetChildRows("Rooms");
    int roomCount = children.Length;
    Console.WriteLine("Building {0} contains {1} room{2}",
```
