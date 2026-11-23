

```
cmdDB.ExecuteNonQuery();
// Close the connection.
connDB.Close();
}
}
}
```

LoadProductIDs 例程提交一条 SELECT 语句，并使用 DataReader 对象处理该 SELECT 语句检索的所有行。请注意，在创建 DataReader 对象之前，必须初始化 SqlCeCommand 对象的属性。由于读取器在创建时未定位到第一行，因此必须在迭代循环的开始处调用 Read 方法，而不是在循环结束处调用。总的来说，这使得代码更加整洁，并且相较于过去的 ADO 类是一个明确的改进。

LoadOneProduct 例程先使用 Seek 方法，再使用 Read 方法，从数据库中检索单行。还请注意，对 Read 方法的调用必须紧跟在对 Seek 方法的调用之后。如果没有此次对 Read 方法的调用，读取器中将不会包含任何行。虽然如果缺少对 Read 方法的调用，读取器中也不会有行，但不会引发异常。从 ADO.NET 的角度来看，一切正常：你只是得到了一个空读取器。

如前面图 6.12 所示的输出，所有列都来自 Products 表，这是 Seek 方法的内置限制。清单 6.7 展示了 LoadOneProduct 方法的另一个版本。它使用 WHERE 子句而不是 Seek 方法索引来指定所需的产品。如图 6.13 的输出所示，LoadOneProduct 方法的这个替代版本可以从多个表中收集字段，从而为每个产品提供更具信息量的 CategoryName 字段，而不是信息量较少的 CategoryID 字段。但是，如前面所述，此版本的方法执行速度较慢。

## 清单 6.7：LoadOneProduct 方法的另一个版本

```
private void LoadOneProduct( int intProductID)
{
    // Append the desired ProductID to the SELECT statement.
    string strSQL = strGetOneProduct + intProductID;
    // A connection, a command, and a reader
    SqlCeConnection connDB = new SqlCeConnection(strConn);
    SqlCeCommand cmdDB = new SqlCeCommand(strSQL, connDB);
    SqlCeDataReader drdrDB;

    // Open the connection.
    connDB.Open();

    // Submit the SQL statement and receive
    // the SqlCeReader for the one-row
    // results set.
    drdrDB = cmdDB.ExecuteReader();

    // Read the first (only) row.
    // Display it. Close the reader.
    if ( drdrDB.Read() )
    {
        LoadControlsFromRow(drdrDB);
    }
    drdrDB.Close();

    // Close the connection.
    connDB.Close();
}
```

![](img/2f1aa64dd495785f02701c4a6de4cd61_312_0.png)

图 6.13：使用替代 LoadOneProduct 方法的联接输出

如前面所述，ExecuteReader 方法返回的 DataReader 对象尚未定位到第一行。但它已经打开，关闭它是你的责任。与生活在多用户环境中的桌面 DataReader 对象不同，SqlCeDataReader 对象是为移动设备世界编写的。这意味着你可以在同一连接上同时打开多个读取器。考虑到每次每个数据库只允许打开一个 SqlCeConnection 对象，这是一种有些必要的功能。

DataReader 对象的当前行和 DataRow 对象并不是同一回事。DataRow 是一个独立的对象，而 DataReader 的当前行不是。如前面所述，我们通过使用 DataReader 本身的方法和属性来访问 DataReader 对象当前行的内容。

## 6.3.7 更新 SQL Server CE 数据库

现在我们已将数据呈现给用户，接下来将允许用户修改这些数据，并将修改提交到数据库。我们在首次填充数据库时已经展示过此类示例。因此，你即将看到的代码与你之前见过的代码非常相似。

允许用户更改产品名称的应用程序通过响应 textProductName.Validated 事件来实现，如下所示：

```
private void textProductName_Validated(object sender,
    EventArgs e)
{
    // Update this product row in the database.
    UpdateSelectedRow(int.Parse(textProductID.Text), textProductName.Text);
}
```

被调用的例程按清单 6.8 所示更新产品行。

## 清单 6.8：UpdateSelectedRow 方法

```
private void UpdateSelectedRow(int intProductID,
    string strProductName)
{
    // A connection and a command
    SqlCeConnection connDB = new SqlCeConnection(strConn);
    SqlCeCommand cmdDB = new SqlCeCommand();
    // Open the connection.
    connDB.Open();

    // Update the product name for the selected product.
    cmdDB.Connection = connDB;
    cmdDB.CommandText =
        " UPDATE Products " +
        " SET ProductName = '" + strProductName + "'" +
        " WHERE ProductID = '" + intProductID;
    cmdDB.ExecuteNonQuery();

    // Close the connection.
    connDB.Close();
}
```

如果应用程序允许更新多个字段，我们将在每个字段的 Validated 事件处理程序中设置一个“需更新”标志，并响应 ComboBox 控件的 SelectedIndexChanged 事件和窗体的 Close 事件，在需要时在那个时间点执行更新。

如果此应用程序是访问数据库的唯一应用程序，则每次向数据库提交查询时都不需要打开和关闭连接。在这种情况下，我们可以将 Open 和 Close 调用分别移至窗体的 Load 和 Closed 事件中。

你现在已经了解了如何使用 SqlCeConnection、SqlCeCommand 和 SqlCeDataReader 类从 SQL Server CE 数据库检索数据，在窗体上的控件中将数据呈现给用户，接受用户的更改，并将这些更改提交回数据库。而这，反过来，完成了我们对双层应用程序中 SQL Server CE 的介绍。

## 6.3.8 SqlCeDataAdapter 类

是时候探讨三层方法了，这种方法要求你在 SQL Server CE 数据库和数据集之间移动数据。如果不使用和理解 SqlCeDataAdapter 类，你无法做到这一点，它是数据库与数据集之间移动数据的主要手段。

### 6.3.8.1 使用 SqlCeDataAdapter 对象检索数据

正如 SqlCeCommand 类具有一个用于保存要使用的 SqlCeConnection 对象的属性一样，SqlCeDataAdapter 类具有一个 SelectCommand 属性，用于保存用于检索数据的 SqlCeCommand 对象。SqlCeDataAdapter 类还持有另外三个命令属性，均为可选，分别用于插入数据库记录（InsertCommand）、更新数据库记录（UpdateCommand）和删除数据库记录（DeleteCommand）。

它还具有 Fill 方法，用于连接到数据库、执行 SELECT 命令、在必要时创建数据表，并将选定的行放入数据表。因此，以下代码在先前创建的名为 dsetDB 的数据集中创建一个名为 Categories 的数据表，连接到 ourProduceCo 数据库，提交 SELECT 语句，并将返回的行放入 Categories 表中：

```
SqlCeDataAdapter daptDB =
new SqlCeDataAdapter(
"SELECT * FROM Categories",
"Data Source=My Documents\OurProduceCo.sdf");
daptDB.Fill(dsetDB, "Categories");
```

查看代码时，似乎只创建了一个对象，即 SqlCeDataAdapter 对象，因为只有一个 new 函数调用。实际上，创建了四个对象；其中一个随后被释放，其余三个被保留。此处显示的重载构造函数根据我们提供的参数创建了一个连接对象和一个命令对象，同时还创建了数据适配器对象。对该命令对象的引用现在存储在适配器的 SelectCommand 属性中，对连接对象的引用现在存储在命令对象的 Connection 属性中。第四个对象，即数据读取器对象，被创建，用于检索行，然后被关闭和释放。

Fill 方法的第二个参数是要赋予数据集中新数据表的名称。该名称与底层数据库中的任何表名完全无关。它可能与数据库表名相同，但基于名称的选择不假定任何固有关系。

Fill 方法会将连接对象保留在方法发现该对象时的状态。如果在调用方法时连接是打开的，则连接保持打开状态。如果在调用方法时连接是关闭的，则 Fill 方法打开连接、检索行、将它们放入数据表，然后关闭连接。

如果同名的数据表不存在，Fill 方法会创建一个新数据表。如果数据表已存在，则使用主键值来确定每个传入行是应创建新行还是更新现有行。

此时，提出以下问题是合理的：“为什么需要一个单独的对象来在数据库和数据集之间移动数据？数据表为什么不能直接‘拉取’行，类似于 ADO Recordset 对象使用其 Open 方法将数据拉入自身的方式呢？”

数据表无法自行加载，因为它与提供程序无关。也就是说，DataSet 和 DataTable 类不了解 SQL Server、Pocket Access 或 SQL Server CE。它们不知道如何执行诸如将底层数据类型转换为 .NET 数据类型或从底层数据源获取架构定义等任务。我们需要一个

