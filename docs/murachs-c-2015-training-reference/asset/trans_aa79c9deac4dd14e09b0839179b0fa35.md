

## 常见的 ADO.NET 异常类

| 类 | 说明 |
| :--- | :--- |
| DBConcurrencyException | 当插入、更新或删除操作影响的行数为零时引发的异常。此异常通常由并发冲突引起。 |
| DataException | 发生 ADO.NET 错误时引发的常规异常。 |
| ConstraintException | 当操作违反约束时引发的异常。这是 DataException 类的子类。 |
| NoNullAllowedException | 当添加或更新操作尝试将 null 值保存到不允许 null 值的列中时引发的异常。这是 DataException 类的子类。 |

## ADO.NET 类的常见成员

| 属性 | 说明 |
| :--- | :--- |
| Message | 描述异常的消息。 |
| 方法 | 说明 |
| GetType() | 获取当前异常的类型。 |

## 处理 ADO.NET 错误的代码

```
try
{
    this.customersBindingSource.EndEdit();
    this.tableAdapterManager.UpdateAll(this.mMABooksDataSet);
}
catch (DBConcurrencyException)
{
    MessageBox.Show("A concurrency error occurred. " +
    "Some rows were not updated.", "Concurrency Exception");
    this.customersTableAdapter.Fill(this.mMABooksDataSet.Customers);
}
catch (DataException ex)
{
    MessageBox.Show(ex.Message, ex.GetType().ToString());
    customersBindingSource.CancelEdit();
}
catch (SqlException ex)
{
    MessageBox.Show("Database error # " + ex.Number +
    ": " + ex.Message, ex.GetType().ToString());
}
```

## 描述

- ADO.NET 异常是发生在任何 ADO.NET 对象上的异常。所有这些异常都是 System.Data 命名空间的成员。
- 在大多数情况下，如果要在发生这些异常时执行特殊处理，则会捕获特定类型的异常。然后，可以使用 DataException 类捕获由其子类表示的其他 ADO.NET 异常。

## 如何处理 DataGridView 控件的数据错误

由于 DataGridView 控件是为与数据源协同工作而设计的，因此它可以在数据保存到数据集之前检测某些类型的数据输入错误。例如，如果用户未为数据源要求的列输入值，或者用户尝试添加带有已存在的主键的新行，则 DataGridView 控件将引发 DataError 事件。然后，可以如图 18-15 所示为此事件编写事件处理程序。

此事件处理程序接收的第二个参数具有可用于显示错误信息的属性。您最常使用的是 Exception 属性，它提供对因错误而引发的异常对象的访问。与任何其他异常对象一样，该对象具有 Message 属性，用于提供错误的描述。您还可以使用第二个参数的 RowIndex 和 ColumnIndex 属性来标识导致数据错误的行和列。

## DataGridView 控件的事件

| 事件 | 说明 |
| :--- | :--- |
| DataError | 当 DataGridView 控件检测到数据错误（例如格式不正确的值或在不允许 null 值的位置出现 null 值）时引发。 |

## DataGridViewDataErrorEventArgs 类的三个属性

| 属性 | 说明 |
| :--- | :--- |
| Exception | 因错误而引发的异常。可以使用此对象的 Message 属性获取有关异常的更多信息。 |
| RowIndex | 发生错误的行的索引。 |
| ColumnIndex | 发生错误的列的索引。 |

## 处理 DataGridView 控件数据错误的代码

```
private void productsDataGridView_DataError(
    object sender, DataGridViewDataErrorEventArgs e)
{
    int row = e.RowIndex + 1;
    string errorMessage = "A data error occurred.\\n" +
        "Row: " + row + "\\n" +
        "Error: " + e.Exception.Message;
    MessageBox.Show(errorMessage, "Data Error");
}
```

## 描述

- 可以为 DataGridView 控件的 DataError 事件编写事件处理程序，以处理使用 DataGridView 控件时发生的任何数据错误。
- 可以使用事件处理程序第二个参数的 Exception、RowIndex 和 ColumnIndex 属性来显示有意义的错误消息。

## 如何使用数据集设计器

数据集设计器允许您使用图形界面处理数据集架构。在接下来的主题中，您将学习使用数据集设计器的一些基本技能。

### 如何查看数据集的架构

要了解有关数据集的更多信息，可以在数据集设计器中显示其架构。例如，在图 18-16 中，您可以看到客户维护应用程序使用的 MMABooks 数据集的架构。对于此简单应用程序，此数据集仅包含 Customers 表，因为这是应用程序使用的唯一表。此表中的键图标指示 CustomerID 列是表的主键。

对于每个表，数据集架构还包括一个表适配器，该适配器列出可与表一起使用的查询。每个表适配器至少包括一个名为 Fill 的主查询，该查询确定从“数据源”窗口拖动表时使用的列。此查询还用于为表生成 Insert、Update 和 Delete 语句。此外，表适配器还包括为表定义的任何其他查询。您将在下一章中了解有关定义其他查询的更多信息。

如果在数据集设计器中单击表适配器，将看到“属性”窗口中其属性包括表适配器定义的 ADO.NET 对象。这包括 Connection 对象，以及 SelectCommand、InsertCommand、UpdateCommand 和 DeleteCommand 对象。如果展开这些命令对象中的任何一个，可以查看定义其执行的 SQL 语句的 CommandText 属性。例如，在此图中，您可以看到用于 Customers 表的表适配器的 Fill 查询所使用的 SelectCommand 对象的 Select 语句的开头。如果单击此属性的省略号按钮，可以使用查询生成器处理查询，如下图所示。

请注意，数据集设计器还使设置数据集中表的列属性变得容易。为此，只需选择列并使用“属性”窗口。例如，可以使用此技术设置数据集中列的 DefaultValue 属性，这是您经常需要执行的操作。

## 数据集设计器中显示的架构

![](img/71238040e6ebdb807ff663de9d2d2b61_616_0.png)

### 描述

- 若要查看数据源的数据集架构，请在“解决方案资源管理器”中双击数据集的架构文件 (.xsd)，或选择架构文件，然后使用“视图”→“设计器”命令。架构将在 *数据集设计器* 中显示。
- 若要查看“属性”窗口中表适配器的属性，请在数据集设计器中选择表适配器。这些属性包括用于连接到数据库的 Connection 对象，以及用于处理数据库中数据的 SelectCommand、InsertCommand、UpdateCommand 和 DeleteCommand 对象。
- 若要查看查询的属性，请在数据集设计器中选择查询。
- 对于每个表适配器，名为 Fill 的查询是 *主查询*。此查询确定从“数据源”窗口将表拖动到窗体时使用的列。表的 Insert、Update 和 Delete 语句也基于此查询。
- 若要处理 CommandText 属性中的 SQL 语句，可以单击选择该属性时出现的省略号按钮。这将在查询生成器中显示该语句，您将在下一图中了解查询生成器。
- 若要查看和设置表中列的属性，请选择列。这是设置列的 DefaultValue 属性的简便方法。

