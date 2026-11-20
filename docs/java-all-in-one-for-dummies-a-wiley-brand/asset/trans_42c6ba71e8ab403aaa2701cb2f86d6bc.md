

| 方法 | 描述 |
| :--- | :--- |
| `boolean absolute(int row)` | 将光标移动到此 ResultSet 对象中的给定行号。 |
| `void afterLast()` | 将光标移动到此 ResultSet 对象的末尾，即最后一行之后。 |
| `void beforeFirst()` | 将光标移动到此 ResultSet 对象的开头，即第一行之前。 |
| `boolean first()` | 将光标移动到此 ResultSet 对象的第一行。 |
| `boolean last()` | 将光标移动到此 ResultSet 对象的最后一行。 |
| `boolean next()` | 将光标从当前位置向下移动一行。 |
| `boolean previous()` | 将光标移动到此 ResultSet 对象的前一行。 |
| `boolean relative(int rows)` | 将光标移动相对数量的行，可以是正数或负数。 |

第二个参数指示结果集可更新，您对结果集所做的任何更改都会自动写回数据库。您可以使用表 4-5 中列出的任何方法来更新结果集，从而更新底层数据库。

| 方法 | 描述 |
| :--- | :--- |
| `void cancelRowUpdates()` | 取消对此 ResultSet 对象当前行所做的更新。 |
| `void deleteRow()` | 从此 ResultSet 对象和底层数据库中删除当前行。 |
| `void insertRow()` | 将插入行的内容插入此 ResultSet 对象和数据库中。 |
| `void moveToCurrentRow()` | 将光标移动到记住的光标位置，通常是当前行。 |
| `void moveToInsertRow()` | 将光标移动到插入行。 |
| `void refreshRow()` | 使用数据库中最新的值刷新当前行。 |
| `void updateRow()` | 使用此 ResultSet 对象当前行的新内容更新底层数据库。 |

### 删除行

要从结果集中删除一行，请使用表 4-4 中的导航方法之一移动到要删除的行，然后使用 deleteRow 方法删除该行。以下是删除结果集中第三行的代码：

```
try
{
    rs.absolute(3);
    rs.deleteRow();
}
catch (SQLException e)
{
    System.out.println(e.getMessage());
    System.exit(0);
}
```

### 更新行列的值

要更新行列的值，请导航到要更新的行，然后使用表 4-6 中列出的更新方法之一更改一个或多个列值。最后，调用 updateRow 应用更改。例如：

```
try
{
    rs.absolute(6);
    rs.updateInt("year", 1975);
    rs.updateRow();
}
catch (SQLException e)
{
    System.out.println(e.getMessage());
    System.exit(0);
}
```

这里，结果集中第六行的 year 列被更改为 1975。

表 4-6 ResultSet 接口的更新方法

| 按列名更新 | 按列索引更新 |
| :--- | :--- |
| void updateBigDecimal(String columnName, BigDecimal value) | void updateBigDecimal(int columnIndex, BigDecimal value) |
| void updateBoolean(String columnName, boolean value) | void updateBoolean(int columnIndex, boolean value) |
| void updateDate(String columnName, Date value) | void updateDate(int columnIndex, Date value) |
| void updateDouble(String columnName, double value) | void updateDouble(int columnIndex, double value) |
| void updateFloat(String columnName, float value) | void updateFloat(int columnIndex, float value) |
| void updateInt(String columnName, int value) | void updateInt(int columnIndex, int value) |
| void updateLong(String columnName, long value) | void updateLong(int columnIndex, long value) |
| void updateShort(String columnName, short value) | void updateShort(int columnIndex, short value) |
| void updateString(String columnName, String value) | void updateString(int columnIndex, String value) |

### 插入行

要插入一行，您需要使用结果集中称为 *插入行* 的特殊行。首先，调用 `moveToInsertRow` 方法将光标移动到插入行。然后使用更新方法为插入行中的每个列设置值。接着调用 `insertRow` 方法将插入行复制到结果集中，这反过来会向数据库写入一行新数据。最后，调用 `moveToCurrentRow` 将光标移回结果集中的先前位置。

以下是示例：

```
try
{
    rs.moveToInsertRow();
    rs.updateString("title",
        "Monty Python and the Holy Grail");
    rs.updateInt("year", 1975);
    rs.updateDouble("price", 13.95);
    rs.insertRow();
    rs.moveToCurrentRow();
}
catch (SQLException e)
{
    System.out.println(e.getMessage());
    System.exit(0);
}
```

## 第 5 章：使用 XML

### 本章内容

- 了解 XML
- 使用 DTD 定义结构
- 查看 DOM 和 SAX
- 将文档读入内存
- 导航文档
- 获取属性和元素值

在本章中，您将了解如何使用可扩展标记语言（XML）——自真空管发明以来计算领域最好的事情（至少，根据一些过度热情的预言家的说法是这样）。

本章重点介绍将 XML 文档读入内存并从中提取数据的基础知识。掌握本章内容后，您应该不难自行学习 API 文档，以了解更多有关 XML 编程的信息。

### 定义 XML

大多数计算机行业评论家都同意，XML 将彻底改变您使用计算机的方式。以下是 XML 将革新计算机世界的一些方式：

- 解锁存储在企业大型机计算机保险库中的海量数据仓库
- 使地球上的每个电子设备（从最复杂的超级计算机到台式计算机、手机再到手表）能够相互通信
- 允许所有曾经编写过的计算机程序与所有其他计算机程序交换数据
- 很可能还能治愈癌症并解决预算赤字

打哈欠。

那么，XML 到底是什么？简单来说，XML 是一种以标准化方式存储和交换信息的方法，这种方式便于在不同类型的计算机系统或程序之间创建、检索和传输。

当 XML 存储在文件中时，该文件通常会被赋予 .xml 扩展名。

### 标签

与超文本标记语言（HTML）类似，XML 使用标签来标记数据。以下是一段描述图书的 XML：

```xml
<Book>
    <Title>Java All-In-One For Dummies</Title>
    <Author>Lowe</Author>
</Book>
```

这段 XML 定义了一个名为 Book 的元素，其中包含单本书的信息。Book 元素又包含两个子元素：Title 和 Author。

请注意，每个元素都以列出元素名称的标签开始。此标签称为开始标签。元素以重复元素名称并前加斜杠的标签结束——即结束标签。

开始标签和结束标签之间出现的所有内容都是元素的内容，可以包含文本数据或一个或多个附加元素。在后一种情况下，嵌套在元素中的附加元素称为子元素，包含它们的元素称为父元素。

XML 文档中最高级别的元素称为根元素。格式正确的 XML 文档由单个根元素组成，该元素可以包含嵌套在其中的元素。假设您想创建一个包含两部电影信息的 XML 文档，该 XML 文档可能如下所示：

```xml
<Movies>
    <Movie>
        <Title>It's a Wonderful Life</Title>
        <Year>1946</Year>
        <Price>14.95</Price>
    </Movie>
    <Movie>
        <Title>Young Frankenstein</Title>
        <Year>1974</Year>
        <Price>16.95</Price>
    </Movie>
</Movies>
```

这里，名为 Movies 的根元素包含两个 Movie 元素，每个 Movie 元素又包含 Title、Year 和 Price 元素。

