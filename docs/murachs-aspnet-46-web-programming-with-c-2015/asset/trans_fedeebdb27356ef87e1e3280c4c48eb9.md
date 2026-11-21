

## 如何创建和使用 ADO.NET 类

要编写用于对象数据源和三层架构的数据访问类，可以使用 ADO.NET（Active Data Objects）。图 17-2 介绍了本章应用程序中使用的 ADO.NET 类和成员。虽然还有其他类和成员，但这些是你最常用的。

在访问数据库中的数据之前，必须创建一个定义与数据库连接的连接对象。在该对象的构造函数中，可以包含提供连接数据库所需信息的连接字符串。这意味着它包括数据库名称和数据库服务器等信息。它还可以包含用户 ID 和密码等身份验证信息。

本图所示的该类的两个方法可让你打开和关闭连接。通常，应仅在检索或更新数据时保持连接打开。本章后面你将看到一些无需显式调用 Close 方法即可关闭连接的方法。

若要针对 SQL Server 数据库执行 SQL 语句，请创建包含该语句的 SqlCommand 对象。请注意，此处所示对象的构造函数接受一个包含要执行的 SQL 语句的字符串，以及将用于连接到数据库的 SqlConnection 对象。

若要执行命令对象，可以使用本图所示的两个 Execute 方法。例如，若要执行 SELECT 语句，请使用 ExecuteReader 方法。然后，结果将作为 SqlDataReader 对象返回。

在编写 ExecuteReader 方法时，可以包含一个参数，该参数是 CommandBehavior 枚举的成员。一个经常使用的成员是 CloseConnection。该成员会导致在关闭数据读取器时关闭连接。

若要执行 INSERT、UPDATE 或 DELETE 语句，请使用 ExecuteNonQuery 方法。该方法返回一个整数值，指示命令影响的行数。例如，如果命令删除单行，ExecuteNonQuery 方法返回 1。

如果正在执行的 SQL 语句包含一个或多个参数，可以使用 SqlCommand 对象的 Parameters 属性来处理该对象的参数。该属性返回一个 SqlParameterCollection 对象。然后，可以使用 SqlParameterCollection 类的 AddWithValue 方法将参数添加到集合中。

若要处理由命令对象的 ExecuteReader 方法返回的数据读取器，可以使用 SqlDataReader 类的成员。首先，可以使用 Read 方法读取下一行数据。然后，可以使用此处所示的索引器按名称访问当前行中的单个列。最后，使用完数据读取器后，可以使用 Close 方法将其关闭。

## 如何创建和使用连接

SqlConnection 类的构造函数

```
new SqlConnection(connectionString)
```

### SqlConnection 类的两个方法

| 方法 | 说明 |
|---|---|
| Open() | 打开到数据库的连接。 |
| Close() | 关闭到数据库的连接。 |

## 如何创建和使用命令

SqlCommand 类的构造函数

```
new SqlCommand(commandText, connection)
```

### SqlCommand 类的部分成员

| 属性 | 说明 |
|---|---|
| Parameters | 命令使用的参数的 SqlParameterCollection 对象。 |

| 方法 | 说明 |
|---|---|
| ExecuteReader([behavior]) | 执行查询并将结果作为 SqlDataReader 对象返回。behavior 参数必须是 CommandBehavior 枚举的成员。 |
| ExecuteNonQuery() | 执行命令并以整数形式返回受影响的行数。 |

### SqlParameterCollection 类的一个方法

| 方法 | 说明 |
|---|---|
| AddWithValue(name, value) | 将命名参数及其值添加到集合中。 |

## 如何创建和使用数据读取器

### 如何创建 SqlDataReader 对象

```
sqlCommand.ExecuteReader([CommandBehavior.member])
```

### SqlDataReader 类的部分成员

| 索引器 | 说明 |
|---|---|
| [name] | 访问当前行中指定名称的列。 |

| 方法 | 说明 |
|---|---|
| Read() | 读取下一行。如果还有更多行，则返回 True；否则，返回 False。 |
| Close() | 关闭数据读取器。 |

### 说明

- 要建立与 SQL Server 数据库的连接，需要 SqlConnection 对象。
- SqlCommand 对象用于针对 SQL Server 数据库执行 SQL 命令。SqlCommand 对象可以包含一个或多个参数。
- SqlDataReader 对象提供对数据库中数据的只读、前向访问。

## 如何使用 ObjectDataSource 控件

图 17-3 介绍了使用 ObjectDataSource 控件的基础知识。本图顶部的图像显示了绑定到下拉列表的 ObjectDataSource 控件在 Web 窗体设计器中的外观。然后，第一个代码示例显示了下拉列表及其绑定的对象数据源的 aspx 代码。与任何其他数据源一样，可以通过从工具箱拖动对象数据源，或从可绑定控件中选择“选择数据源”命令，将对象数据源添加到网页中。

在此示例中，可以看到下拉列表使用 DataSourceID 属性绑定到对象数据源，这与 SQL 数据源的情况相同。还可以看到，ObjectDataSource 控件的代码除了必需的 ID 和 Runat 属性外，只有两个属性。TypeName 属性提供数据访问类的名称，SelectMethod 属性提供该类中用于检索数据的方法的名称。在此示例中，数据访问类是 ProductDB，选择方法是 GetAllCategories。

插入、更新和删除数据时，将使用此处所示的 ObjectDataSource 控件的其他属性。本章后面在介绍类别维护应用程序时，你将了解更多有关这些方法的信息。

本图中的第二个代码示例显示了 ProductDB 类的 GetAllCategories 方法。该方法使用简单的 ADO.NET 代码从 Categories 表中检索类别行，并返回可用于读取类别行的数据读取器。不过，请注意，此方法的返回类型是 IEnumerable。因为 SqlDataReader 类实现了 IEnumerable 接口，所以数据读取器是此方法的有效返回对象。（你将在图 17-9 中了解有关选择方法可接受的返回类型的更多信息。）

此方法前面还有一个 C# 特性，用于将其标识为数据访问类的选择方法。你将在图 17-11 中了解可用于数据访问类的所有特性。

### 绑定到 ObjectDataSource 控件的下拉列表

![](img/5cb033197cf93d63092d2de16fc45438_624_0.png)

### 下拉列表和 ObjectDataSource 控件的代码

```
<asp:DropDownList ID="ddlCategories" runat="server"
    AutoPostBack="True" DataSourceID="ObjectDataSource1"
    DataTextField="LongName" DataValueField="CategoryID">
</asp:DropDownList>
<asp:ObjectDataSource ID="ObjectDataSource1" runat="server"
    TypeName="ProductDB"
    SelectMethod="GetAllCategories">
</asp:ObjectDataSource>
```

### ProductDB 类的 GetAllCategories 方法

```
[DataObjectMethod(DataObjectMethodType.Select)]
public static IEnumerable GetAllCategories()
{
    SqlConnection con = new SqlConnection(GetConnectionString());
    string sql = "SELECT CategoryID, LongName "
        + "FROM Categories ORDER BY LongName";
    SqlCommand cmd = new SqlCommand(sql, con);
    con.Open();
    SqlDataReader dr = cmd.ExecuteReader(CommandBehavior.CloseConnection);
    return dr;
}
```

### ObjectDataSource 控件的基本属性

| 属性 | 说明 |
| :--- | :--- |
| TypeName | 数据访问类的名称。 |
| SelectMethod | 检索数据的方法的名称。 |
| UpdateMethod | 更新数据的方法的名称。 |
| DeleteMethod | 删除数据的方法的名称。 |
| InsertMethod | 插入数据的方法的名称。 |
| DataObjectTypeName | 提供用于传递参数值的属性的类的名称。 |
| ConflictDetection | 指定如何检测并发冲突。CompareAllValues 使用乐观并发检查。OverwriteValues（默认值）不执行并发检查。 |

### 说明

- ObjectDataSource 控件指定数据访问类的名称以及用于选择、更新、删除和插入数据的方法。

