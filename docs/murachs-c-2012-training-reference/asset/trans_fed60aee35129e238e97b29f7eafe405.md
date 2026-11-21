

## 创建 SqlDataReader 对象的两种方式

```csharp
sqlCommand.ExecuteReader()
sqlCommand.ExecuteReader(behavior)
```

## 常用 CommandBehavior 枚举成员

| 成员 | 说明 |
| :--- | :--- |
| CloseConnection | 关闭数据读取器时关闭连接。 |
| Default | 等效于未指定任何命令行为。 |
| SingleRow | 仅返回单行。 |

## SqlDataReader 类的常用成员

| 索引器 | 说明 |
| :--- | :--- |
| [columnname] | 获取指定名称的列的值。 |
| [index] | 获取指定位置的列的值。 |
| 属性 | 说明 |
| IsClosed | 获取一个值，该值指示数据读取器是否已关闭。 |
| 方法 | 说明 |
| Close() | 关闭数据读取器。 |
| Read() | 检索下一行，并返回一个布尔值，指示是否还有其他行。 |

## 使用数据读取器读取 State 对象列表的代码

```csharp
connection.Open();
SqlDataReader reader =
selectCommand.ExecuteReader(CommandBehavior.CloseConnection);
List<State> states = new List<State>();
while (reader.Read())
{
    State s = new State();
    s.StateCode = reader["StateCode"].ToString();
    s.StateName = reader["StateName"].ToString();
    states.Add(s);
}
reader.Close();
```

## 说明

- 在执行命令对象的 ExecuteReader 方法之前，必须先打开数据读取器所使用的连接。
- 创建数据读取器时会自动将其打开。在打开期间，同一连接上无法打开其他数据读取器。例外情况是如果你使用的是 Oracle 数据读取器，在这种情况下，其他 Oracle 数据读取器可以同时打开。
- 首次创建数据读取器时，它位于结果集的第一行之前。要检索第一行，必须执行 Read 方法。
- 可以使用 And (&) 运算符组合两个或多个命令行为成员。

## 如何执行返回单个值的查询

图 20-7 中的第一个示例展示了如何执行返回单个值（称为*标量值*）的命令。为此，你使用命令的 ExecuteScalar 方法。在此示例中，命令包含一个 Select 语句，用于检索 Invoices 表中发票总额的总和。这种汇总值通常称为*聚合值*。标量值也可以是单个列的值、计算值，或任何其他可从数据库检索的值。

由于 ExecuteScalar 方法返回 Object 类型，你必须将该对象转换为适当的数据类型才能获取其值。在此示例中，该对象被转换为 decimal 值。

在继续之前，你应该意识到，可以将 ExecuteScalar 方法与检索多个值的 Select 语句一起使用。不过，在这种情况下，ExecuteScalar 方法仅返回第一个值，其余值将被丢弃。

## 如何执行操作查询

如你所知，可以使用 Insert、Update 或 Delete 语句对数据库执行操作。这些语句有时被称为*操作查询*。要执行操作查询，你使用命令的 ExecuteNonQuery 方法，如图 20-7 中的第二个示例所示。

此示例执行包含 Insert 语句的命令，该语句向 Products 表添加一行。请注意，ExecuteNonQuery 方法返回一个整数，指示操作影响的数据库行数。你可以使用此值检查操作是否成功。你将在随后的客户维护应用程序中看到一个示例。

## 创建并执行返回聚合值的命令的代码

```csharp
string selectStatement = "SELECT SUM(InvoiceTotal) FROM Invoices";
SqlCommand selectCommand = new SqlCommand(selectStatement, connection);
connection.Open();
decimal invoiceTotal = (decimal) selectCommand.ExecuteScalar();
connection.Close();
```

## 创建并执行插入行的命令的代码

```csharp
string insertStatement = "INSERT Products "
    + "(ProductCode, Description, UnitPrice) "
    + "VALUES (@ProductCode, @Description, @UnitPrice)";
SqlCommand insertCommand = new SqlCommand(insertStatement, connection);
insertCommand.Parameters.AddWithValue("@ProductCode", product.Code);
insertCommand.Parameters.AddWithValue("@Description", product.Description);
insertCommand.Parameters.AddWithValue("@UnitPrice", product.Price);
try
{
    connection.Open();
    int productCount = insertCommand.ExecuteNonQuery();
}
catch (SqlException ex)
{
    MessageBox.Show(ex.Message);
}
finally
{
    connection.Close();
}
```

## 如何执行返回单个值的查询

- 你使用命令对象的 ExecuteScalar 方法来检索单个值，称为标量值。
- 返回的值可以是数据库中单个列和行的值、计算值、汇总数据库中数据的聚合值，或任何其他可从数据库检索的值。
- 如果 Select 语句返回多个列或行，则 ExecuteScalar 方法仅检索第一个列和行中的值。

## 如何执行操作查询

- 你使用命令对象的 ExecuteNonQuery 方法来执行 Insert、Update 或 Delete 语句，称为操作查询。
- ExecuteNonQuery 方法返回一个整数，指示查询影响的行数。
- 你还可以使用 ExecuteNonQuery 方法来执行影响数据库对象结构的语句。有关详细信息，请参阅数据库管理系统的文档。

## 使用命令的客户维护应用程序

在接下来的主题中，你将看到客户维护应用程序的另一个版本，该版本最初在第 18 章中介绍。与该章中显示的应用程序不同，此版本不使用数据集和表适配器。相反，它使用命令从 Customers 表检索、插入、更新和删除行。尽管此介绍较长，但值得花时间通读，因为它将让你彻底了解如何使用命令构建应用程序。

### 用户界面

图 20-8 展示了客户维护应用程序的用户界面。如你所见，此应用程序包含两个窗体。客户维护窗体允许用户选择现有客户，然后在窗体上显示该客户的信息。然后，用户可以单击“修改”按钮来修改客户信息，或单击“删除”按钮来删除客户。用户还可以单击“添加”按钮来添加新客户。

如果用户单击“添加”或“修改”按钮，将显示“添加/修改客户”窗体。请注意，此窗体的标题会根据正在添加还是修改客户而更改。在此情况下，正在修改客户维护窗体中选定的用户。

在“添加/修改客户”窗体上输入适当值后，用户可以单击“接受”按钮或按 Enter 键来接受新客户或修改后的客户。或者，用户可以单击“取消”按钮或按 Esc 键来取消操作。

如果用户单击“删除”按钮，将显示一个类似于本图所示的对话框来确认删除操作。然后，如果用户确认操作，将删除客户并清空窗体。

此时，你可能会好奇我为何使用两个窗体来实现客户维护应用程序。答案是，在现实世界中，大多数维护应用程序并不那么简单。事实上，在许多情况下，表维护将与其他功能结合。然而，即使表维护由单独的应用程序提供，使用两个窗体实现应用程序也可能更容易，因为它简化了程序逻辑。

