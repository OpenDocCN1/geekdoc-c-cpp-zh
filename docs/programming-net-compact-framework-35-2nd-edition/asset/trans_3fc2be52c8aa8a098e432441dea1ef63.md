

然后可以通过提取用户输入的键值，并在设置默认视图的 Filter 属性时指定该值，将控件定位到请求的行：

```
dtabProducts.DefaultView.RowFilter =
"ProductID = " + textGet.Text;
```

因为 ProductID 是主键，这将视图限制为最多一行。

在这种情况下，使用数据视图将行分配给文本框不会导致该选项与滚动条配合使用时出现的数据集更新问题。当用户在旧行中输入新字段值后开始输入新键值时，焦点确实会转移，验证事件会被调用，底层数据表会被更新。

相反，根据当前行分配行（基于位置而非值）不适合让用户通过搜索键指定行。DataTable、DataView 或 DataRow 类中没有单个属性或方法能将主键值转换为行号。如果需要这种转换，需要编写自己的例程来提供。

## 6.2.2.4 将控件分配给行

正如我们刚才看到的，这个主题与指定要显示的行的问题紧密相关，我们已经讨论过了。我们用以下几点总结。

- 如果用户通过从与单项控件绑定到同一数据对象的多项控件中选择来指定所需行，则不执行任何操作。
- 如果用户通过输入索引值来指定所需行，请将单项控件绑定到数据表，从窗体获取数据表的绑定上下文，并将 Position 属性设置为索引值。
- 如果用户通过输入搜索值来指定所需行，请将单项控件绑定到数据表的默认视图，并使用 Filter 属性仅接受包含搜索值的行。

## 6.2.2.5 更新绑定的数据表

我们之前说过，数据绑定是双向的：控件中所做的更改会传播回数据集。但是，绑定控件在重新定位到新行之前不会更新底层行。通常，你希望这种行为，因为在输入和更新各个字段时，行可能与自身不同步，最好等待用户移动到新行时发生的自动更新。

用户始终有可能完成对某行的编辑而不移动到新行。如果用户定位到某行，通过绑定控件更改其内容，然后关闭窗体，用户所做的更改不会被持久化——它会丢失。这是因为在更改后，应用程序从未重新定位到新行，因此数据表未被修改。

这就是为什么窗体通常有特定的“更新”和“取消”按钮，以及为什么我们不仅处理这些按钮的 Click 事件，还处理窗体的 Closing 和 Deactivate 事件。要以编程方式完成或取消更新（即，强制或阻止数据从单项控件传输到数据表），请分别使用 CurrencyManager 对象的 EndCurrentEdit 或 CancelCurrentEdit 方法。这是本章前面用于指定数据对象当前行的同一 CurrencyManager 对象。例如，以下代码响应窗体的 Closing 事件，完成当前行的编辑，从而导致控件中的数据传播到该行：

```
using System.ComponentModel;
:
private void FormUpdate_Closing(object sender,
    CancelEventArgs e)
{
    // Force the current modification to complete.
    this.BindingContext[dtabCategories].EndCurrentEdit();
}
```

CurrencyManager 对象既有用于强制更新发生的 EndCurrentEdit 方法，也有用于阻止更新发生的 CancelCurrentEdit 方法，以及用于指定当前行的 Position 属性。

因此，使用数据绑定更新数据集数据时需要考虑的关键点是如何让用户将控件定位到特定行，以及如何防止对该行的丢失或非预期更新。

至此，我们关于在数据集和表示层之间移动数据的讨论结束。在本章剩余部分，我们将探讨在数据集和持久存储之间移动数据。

## 6.2.3 以 XML 形式读取和写入数据集

数据库不是数据集数据的唯一来源或目标。XML 文件也可以作为数据的存储介质。与需要单独的提供程序特定类来执行传输的数据库访问不同，XML 文件 I/O 由 DataSet 类本身完成。毕竟，XML 文件是标准格式的信息文本文件；因此，对它的访问由 Stream 类的派生类以标准方式提供。

DataSet 类有四种方法用于执行 XML 文件 I/O：

- 1. WriteXml：将数据集的内容作为 XML 写入文件
- 2. WriteXmlSchema：将数据集的结构作为 XML 架构写入文件
- 3. ReadXml：将 XML 文件的内容读入数据集
- 4. ReadXmlSchema：读取 XML 架构文件的内容并从中构建数据集结构

XML 架构与数据集中的 Constraint 和 DataRelation 对象以及 DataTable 对象相互转换。与结构扁平的关系数据不同，XML 是层次结构。DataRelation 类是表达数据集中层次结构的机制。例如，我们在清单 6.2 中之前使用过的以下代码，创建了一个指定 Categories 和 Products 表之间父子关系的 DataRelation 对象：

```
// Add relation to the DataSet.
dsetDB.Relations.Add(
    "FKProdCat",
    dsetDB.Tables["Categories"].Columns["CategoryID"],
    dsetDB.Tables["Products"].Columns["CategoryID"],
    true);
```

自我们首次构建数据集以来，此关系一直存在于我们的数据集中。如果现在执行 WriteXml 方法，如以下代码片段所示，然后查看文件内容，可以看到生成的 XML（参见图 6.6）：

```
// The XML file
private string strXMLFile =
    @"My Documents\ourProduceCo.xml";
:
private void mItemWriteXml_Click(object sender,
    EventArgs e)
{
    dsetDB.WriteXml(strXMLFile);
}
```

![](img/bf92d391bea708e23aaa0fb3cdafba5b_292_0.png)

图 6.6：执行 WriteXml 方法生成的 XML

图 6.6 中显示的 XML 不仅包含数据，还反映了表之间的关系；第一个 category 元素是文件中的第一个条目，它包含其所有产品的 product 元素，然后是下一个 category 元素，并在其中包含其所有 product 元素，以此类推。以这种方式显示嵌套关系的需求，正是 DataRelation 类具有 Nested 属性的原因。

在前面显示的代码中，当我们将 FKProdCat 数据关系添加到数据集时，我们将其 Nested 属性值设置为 false。为了确保你的 XML 和 XML 架构反映数据集的层次性质，请将数据关系的 Nested 属性设置为 true，如下所示：

```
// Make each relationship a nested relationship
foreach( DataRelation drelForXML in dsetDB.Relations )
{
    drelForXML.Nested = true;
}
```

或者，对于单个数据关系，请使用以下代码：

```
// Make the FKProdCat relationship nested.
dsetDB.Relations["FKProdCat"].Nested = true;
```

也可以通过在各自的数据表上定义匹配的主键和外键来获取嵌套 XML，但嵌套关系通常更易于处理，因为有关关系的所有信息都包含在单个 DataRelation 对象中，而不是分布在两个约束对象中。

因此，.NET Compact Framework 数据集为你提供了一种方便的方式来在关系数据和 XML 格式之间进行转换。反过来，这为你提供了一种将应用程序捕获的数据集数据保存到文件的方法，而无需承担使用数据库的开销。

## 6.3 Microsoft SQL Server CE

移动设备有多种数据库可用，但我们在本章中使用的是 SQL Server Windows CE Edition，这是 Microsoft 桌面数据库 SQL Server 的精简版（为简洁起见，我们将 CE 版称为“SQL Server CE”）。它是 .NET Compact Framework 编程的首选移动数据库，因为它在 .NET Compact Framework 运行时环境和 .NET Compact Framework 开发环境中都得到完全支持。

大多数为 SQL Server CE 编写的应用程序有两个主要的数据库任务：

- 1. 在断开连接时操作数据
- 2. 当设备连接到桌面机器时将数据传输到 SQL Server

第一个数据库任务涉及使用我们在本章前面讨论过的通用 ADO.NET 类，以及我们稍后将讨论的提供程序特定类。对于曾经使用过的程序员

