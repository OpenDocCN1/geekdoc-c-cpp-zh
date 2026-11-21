

## 如何创建和使用连接

## SqlConnection 类的构造函数

```
new SqlConnection(connectionString)
```

## SqlConnection 类的两个方法

| 方法 | 说明 |
|---|---|
| Open() | 打开到数据库的连接。 |
| Close() | 关闭到数据库的连接。 |

## 如何创建和使用命令

## SqlCommand 类的构造函数

```
new SqlCommand(commandText, connection)
```

## SqlCommand 类的部分成员

| 属性 | 说明 |
|---|---|
| Parameters | 命令使用的参数的 SqlParameterCollection 对象。 |

| 方法 | 说明 |
|---|---|
| ExecuteReader() | 执行查询并将结果作为 SqlDataReader 对象返回。 |
| ExecuteNonQuery() | 执行命令并返回表示受影响行数的整数。 |

## SqlParameterCollection 类的方法

| 方法 | 说明 |
|---|---|
| AddWithValue(name, value) | 将带有指定名称和值的参数添加到集合中。 |

## 如何创建和使用数据读取器

## 如何创建 SqlDataReader 对象

```
sqlCommand.ExecuteReader()
```

## SqlDataReader 类的部分成员

| 索引器 | 说明 |
|---|---|
| [name] | 从当前行访问指定名称的列。 |

| 方法 | 说明 |
|---|---|
| Read() | 读取下一行。如果还有更多行，则返回 True。否则，返回 False。 |
| Close() | 关闭数据读取器。 |

## 说明

- 需要 SqlConnection 对象才能建立到 SQL Server 数据库的连接。
- SqlCommand 对象用于在 SQL Server 数据库上执行 SQL 命令。SqlCommand 对象可以包含一个或多个参数。
- SqlDataReader 对象提供对数据库中数据的只读、仅向前访问。

## 如何使用 ObjectDataSource 控件

图 17-3 介绍了使用 ObjectDataSource 控件的基础知识。此图顶部的图像显示了绑定到下拉列表的 ObjectDataSource 控件在 Web 窗体设计器中的外观。然后，第一个代码示例显示了下拉列表及其绑定的对象数据源的 aspx 代码。与任何其他数据源一样，您可以通过从工具箱拖动对象数据源，或从可绑定控件中选择“选择数据源”命令，将对象数据源添加到网页中。

在第一个代码示例中，您可以看到，下拉列表使用 DataSourceID 属性绑定到对象数据源，这与 SQL 数据源的情况相同。您还可以看到，ObjectDataSource 控件的代码除了必需的 ID 和 Runat 属性外，只有两个属性。TypeName 属性提供数据访问类的名称，SelectMethod 属性提供该类中用于检索数据的方法的名称。在此示例中，数据访问类是 ProductDB，选择方法是 GetAllCategories。

在插入、更新和删除数据时，您将使用此处显示的 ObjectDataSource 控件的其他属性。当我稍后在本章中介绍类别维护应用程序时，您将了解更多有关这些方法的信息。

此图中的第二个代码示例显示了 ProductDB 类的 GetAllCategories 方法。该方法使用简单的 ADO.NET 代码从 Categories 表检索类别行，并返回可用于读取类别行的数据读取器。不过，请注意，此方法的返回类型是 IEnumerable。因为 SqlDataReader 类实现了 IEnumerable 接口，所以数据读取器是此方法的有效返回对象。（您将在图 17-9 中了解更多有关选择方法可接受的返回类型的信息。）

## 绑定到 ObjectDataSource 控件的下拉列表

![](img/5851b0288f4f8850a77a096ee3768af3_578_0.png)

## 下拉列表和 ObjectDataSource 控件的代码

```asp
<asp:DropDownList ID="ddlCategories" runat="server"
    AutoPostBack="True" DataSourceID="ObjectDataSource1"
    DataTextField="ShortName" DataValueField="CategoryID">
</asp:DropDownList>
<asp:ObjectDataSource ID="ObjectDataSource1" runat="server"
    TypeName="ProductDB"
    SelectMethod="GetAllCategories">
</asp:ObjectDataSource>
```

## ProductDB 类的 GetAllCategories 方法

```csharp
[DataObjectMethod(DataObjectMethodType.Select)]
public static IEnumerable GetAllCategories()
{
    SqlConnection con = new SqlConnection(GetConnectionString());
    string sel = "SELECT CategoryID, LongName "
        + "FROM Categories ORDER BY LongName";
    SqlCommand cmd = new SqlCommand(sel, con);
    con.Open();
    SqlDataReader dr = cmd.ExecuteReader();
    return dr;
}
```

## ObjectDataSource 控件的基本属性

| 属性 | 说明 |
|---|---|
| TypeName | 数据访问类的名称。 |
| SelectMethod | 检索数据的方法的名称。 |
| UpdateMethod | 更新数据的方法的名称。 |
| DeleteMethod | 删除数据的方法的名称。 |
| InsertMethod | 插入数据的方法的名称。 |
| DataObjectTypeName | 提供用于传递参数值的属性的类的名称。 |
| ConflictDetection | 指定如何检测并发冲突。CompareAllValues 使用乐观并发检查。OverwriteValues（默认值）不执行并发检查。 |

## 说明

- ObjectDataSource 控件指定数据访问类的名称以及用于选择、更新、删除和插入数据的方法。

## 如何配置 ObjectDataSource 控件

图 17-4 显示了如何使用“配置数据源”对话框配置 ObjectDataSource 控件。如您所见，第一个对话框允许您选择要与此对象数据源关联的业务对象。您在此处所做的选择将在 ObjectDataSource 控件的 TypeName 属性中指定。（请注意，Microsoft 在此向导中将数据访问类称为业务对象。不过，在其他上下文中，Microsoft 将数据访问类称为数据对象或数据组件。）

第一个对话框中的下拉列表列出了 App_Code 文件夹中可用的所有类。如果选中“仅显示数据组件”复选框，则只会列出标识为数据组件的那些类。在图 17-11 中，您将了解如何以这种方式标记类。

选择数据访问类并单击“下一步”后，将显示第二个“配置数据源”对话框。在此处，您可以选择要用于为对象数据源检索数据的方法。您选择的方法将在 ObjectDataSource 控件的 SelectMethod 属性中指定。（在此步骤中，向导使用一种称为反射的 .NET 功能来确定所有可用方法，您将稍后了解更多有关反射的信息。）

如果选择需要参数的选择方法，“定义参数”步骤允许您为每个必需参数指定源。然后，Visual Studio 生成定义 ObjectDataSource 控件所需参数的元素。这与 SQL 数据源的工作方式相同。

如您在此图中所见，第二个“配置数据源”对话框还提供选项卡，允许您指定用于更新、插入和删除操作的方法。稍后在本章中，您将看到使用这些方法的应用程序。但目前，我将只专注于如何使用 ObjectDataSource 控件检索数据。

## 如何使用绑定控件

虽然您可以将下拉列表或 GridView 控件等控件绑定到对象数据源，但并不总是可以使用设计器像使用 SQL 数据源那样选择单个字段。这是因为字段是在数据访问类中定义的，而不是直接在数据源中定义的。例如，绑定下拉列表时，您可能需要手动输入要显示的字段名称以及要用作控件值的字段名称。同样，绑定 GridView 控件时，您可能需要手动输入要绑定的每个字段的名称，并且如果控件支持排序，您可能需要为每个排序表达式输入字段名称。此外，您可能需要为控件的 DataKeyNames 属性输入适当的字段名称或名称。

为了避免手动输入这些字段的名称，您可以对选择方法进行编码，使其返回强类型集合。您将在本章后面看到这样的示例。目前，请意识到，因为返回强类型集合的选择方法可以使对象数据源更易于使用，所以您应在合适的地方使用它们。

