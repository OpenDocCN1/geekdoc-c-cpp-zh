

要将数据检索到 DataSet 中，有必要执行一个命令来选择该数据。所提到的命令可能是 SQL SELECT 语句、对存储过程的调用，或者，对于 OLE DB 提供程序，TableDirect 命令。前面的示例使用 SqlDataAdapter 上可用的构造函数之一，该构造函数将传递的 SQL SELECT 语句转换为 SqlCommand，并在对适配器调用 Fill 方法时发出此 SELECT 语句。

本章前面的存储过程示例定义了 INSERT、UPDATE 和 DELETE 过程，但未涵盖 SELECT 过程。下一节将弥补这一知识差距，该节还介绍了如何从 SqlDataAdapter 类调用存储过程以填充 DataSet 类中的数据。

## 在数据适配器中使用存储过程

本示例的第一步是定义存储过程。用于 SELECT 数据的存储过程如下：

```
CREATE PROCEDURE RegionSelect AS
SET NOCOUNT OFF
SELECT * FROM Region
GO
```

该存储过程由代码中的 InitialiseDatabase 方法在数据库中创建。

接下来，您需要定义执行此存储过程的 SqlCommand。同样，代码非常简单，大部分之前已介绍过：

```
private static SqlCommand GenerateSelectCommand(SqlConnection conn)
{
    SqlCommand aCommand = new SqlCommand("RegionSelect", conn);
    aCommand.CommandType = CommandType.StoredProcedure;
    aCommand.UpdatedRowSource = UpdateRowSource.None;
    return aCommand;
}
```

此方法生成在执行时调用 RegionSelect 过程的 SqlCommand。剩下的就是将此命令连接到 SqlDataAdapter 类并调用 Fill 方法：

```
DataSet ds = new DataSet();
// Create a data adapter to fill the DataSet
SqlDataAdapter da = new SqlDataAdapter();
// Set the data adapter's select command
da.SelectCommand = GenerateSelectCommand(conn);
da.Fill(ds, "Region");
```

在这里，创建了 SqlDataAdapter 类，并将生成的 SqlCommand 分配给数据适配器的 SelectCommand 属性。随后，调用 Fill，它执行存储过程并将返回的所有行插入到 Region DataTable 中（在此示例中，该表由运行时生成）。

数据适配器不仅仅是通过发出命令来选择数据，如“持久保存 DataSet 更改”节中不久将讨论的那样。

## 从 XML 填充 DataSet

除了为给定的 DataSet、关联表等生成架构之外，DataSet 类还可以读写原生 XML 数据，例如磁盘上的文件、流或文本读取器。

要将 XML 加载到 DataSet 类中，只需调用 ReadXml 方法之一从磁盘文件读取数据，如本示例所示：

```
DataSet ds = new DataSet();
ds.ReadXml(@"..\\MyData.xml");
```

ReadXml 方法尝试从输入 XML 加载任何内联架构信息。如果找到架构，该方法将使用此架构来验证从该文件加载的任何数据。如果未找到内联架构，DataSet 将在加载数据时扩展其内部结构。这与前面示例中 Fill 的行为类似，后者检索数据并根据所选数据构建 DataTable。

## 持久保存 DataSet 更改

在 DataSet 中编辑数据后，通常需要持久保存这些更改。最常见的示例是从数据库选择数据，将其显示给用户，并将这些更新返回到数据库。

在连接性较弱的应用程序中，更改可能会被持久保存到 XML 文件，传输到中间层应用程序服务器，然后进行处理以更新多个数据源。

您可以对这两个示例中的任何一个使用 DataSet 类；这很容易实现。

## 使用数据适配器进行更新

除了 SqlDataAdapter 最可能包含的 SelectCommand 之外，您还可以定义 InsertCommand、UpdateCommand 和 DeleteCommand。正如名称所暗示的那样，这些对象是适用于您的提供程序的命令对象的实例，例如 SqlCommand 和 OleDbCommand。

凭借这种灵活性，您可以通过明智地为常用命令（例如 SELECT 和 INSERT）使用存储过程，并为不常用的命令（例如 DELETE）使用纯 SQL 代码来调整应用程序。通常，建议为所有数据库交互提供存储过程，因为它们更快且更易于调整。

本示例使用“调用存储过程”节中的存储过程代码来插入、更新和删除 Region 记录，以及使用之前在“在数据适配器中使用存储过程”节中编写的 RegionSelect 过程，从而生成一个示例，该示例使用每个命令来检索和更新 DataSet 类中的数据。此任务的代码主体在以下部分中显示。

## 插入新行

您可以通过两种方式之一向 DataTable 添加新行。第一种方式是调用 NewRow 方法，该方法返回一个空白行，然后您填充该行并将其添加到 Rows 集合中，如下所示：

```
DataRow r = da.Tables["Region"].NewRow();
r["RegionID"] = 999;
r["RegionDescription"] = "North West";
da.Tables["Region"].Rows.Add(r);
```

添加新行的第二种方法是将数据数组传递给 Rows.Add 方法，如以下代码所示：

```
DataRow r = da.Tables["Region"].Rows.Add(
    new object { 999, "North West" });
```

DataTable 中的每个新行的 RowState 都将设置为 Added。该示例在对数据库进行每次更改之前输出记录，因此在向 DataTable 添加行后（使用任一方法），行将类似于以下内容。请注意，右侧列显示行的状态：

新状态

| ID | Name | State |
|---|---|---|
| 1 | Eastern | 正在插入数据库 未更改 |
| 2 | Western | 未更改 |
| 3 | Northern | 未更改 |
| 4 | Southern | 未更改 |
| 999 | North West | 已添加 |

要从 DataAdapter 更新数据库，请调用其中一个 Update 方法，如下所示：

```
da.Update(ds, "Region");
```

对于 DataTable 中的新行，这将执行存储过程（在此示例中为 RegionInsert）。然后该示例输出数据的状态，以便您可以看到已对数据库进行了更改：

新行已更新，新 RegionID 由数据库分配

| ID | Name | State |
|---|---|---|
| 1 | Eastern | 未更改 |
| 2 | Western | 未更改 |
| 3 | Northern | 未更改 |
| 4 | Southern | 未更改 |
| 5 | North West | 未更改 |

请注意 DataTable 中的最后一行。RegionID 此前已设置为 999，但在执行 RegionInsert 存储过程后，该值已更改为 5。这是故意为之——数据库通常会为您生成主键，DataTable 中的更新数据出现是因为源命令中定义的 SqlCommand 将 UpdatedRowSource 属性设置为 UpdateRowSource

```
SqlCommand aCommand = new SqlCommand("RegionInsert", conn);
aCommand.CommandType = CommandType.StoredProcedure;
aCommand.Parameters.Add(new SqlParameter("@RegionDescription",
    SqlDbType.NChar,
    "RegionDescription"));
aCommand.Parameters.Add(new SqlParameter("@RegionID",
    SqlDbType.Int,
    0,
    ParameterDirection.Output,
    false,
    0,
    0,
    "RegionID", // Defines the SOURCE column
    DataRowVersion.Default,
    null));
aCommand.UpdatedRowSource = UpdateRowSource.OutputParameters;
```

这意味着每当数据适配器发出此命令时，输出参数应映射到行的源，在此示例中，该源是 DataTable 中的一行。该标志指定应更新哪些数据——在此示例中，存储过程有一个映射到 DataRow 的输出参数。它适用的列是 RegionID；这在命令定义中定义。

以下表格描述了 UpdateRowSource 的值：

| UPDATEROWSOURCE 值 | 说明 |
| :--- | :--- |
| Both | 这表示存储过程已返回输出参数和完整的数据库记录。这两个数据源都用于更新源行。 |
| FirstReturnedRecord | 这表示命令返回单个记录，并且该记录的内容应合并到原始源 DataRow 中。当给定表具有多个默认（或计算）列时，这很有用，因为在 INSERT 语句后，这些列需要与客户端上的 DataRow 同步。示例可能是 "INSERT (columns) INTO (table) WITH (primary_key)* 然后 "SELECT (columns) FROM (table) WHERE (primary_key)"。返回的记录随后将合并到原始行中。 |
| None | 命令返回的所有数据都将被丢弃。 |
| OutputParameters | 命令的任何输出参数都将映射到 DataRow 中的相应列。 |

