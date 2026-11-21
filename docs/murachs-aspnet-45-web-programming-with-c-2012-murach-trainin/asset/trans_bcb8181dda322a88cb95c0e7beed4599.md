

## 定义连接的对话框

![](img/5851b0288f4f8850a77a096ee3768af3_426_0.png)

## 描述

- 首次创建连接时，将显示“更改数据源”对话框，以便您选择要使用的数据源和数据提供程序。如果选中“始终使用此选择”选项，则每次创建连接时都会使用您的选择。要更改这些选项，请单击“添加连接”对话框中的“更改”按钮。

- 要为使用 SQL Server Express LocalDB 的数据库文件创建连接，请使用 Microsoft SQL Server 数据库文件数据源。然后，指定文件的名称和路径，并在“添加连接”对话框中输入登录到服务器所需的信息。

- 要为本地或远程 SQL Server 数据库服务器上的数据库创建连接，请使用 Microsoft SQL Server 数据源。然后，指定包含数据库的服务器名称，输入登录到服务器所需的信息，并在“添加连接”对话框中指定要连接到的数据库名称。

- 要确保连接配置正确，可以在“添加连接”对话框中单击“测试连接”按钮。

首次创建连接时，Visual Studio 会自动显示“更改数据源”对话框，以便您选择要使用的数据源和数据提供程序。在大多数情况下，选择数据源时默认选定的数据提供程序就是您想要使用的那个。例如，如果选择 Microsoft SQL Server 或 Microsoft SQL Server 数据库文件数据源，则数据提供程序将默认为 .NET Framework Data Provider for SQL Server。

如果要默认使用所选的数据提供程序，也可以选中“始终使用此选择”选项。然后，如果您需要为不同类型的数据库创建连接，可以单击“添加连接”对话框中的“更改”按钮，以再次显示“更改数据源”对话框。例如，如果要为 Access 数据库创建连接，可以选择 Microsoft Access 数据库文件数据源以使用 OLE DB 数据提供程序。

## 如何将连接字符串保存在 web.config 文件中

虽然可以将连接字符串硬编码到程序中，但将连接字符串存储在应用程序的 web.config 文件中要好得多。这样，如果将数据库移动到另一台服务器或进行其他影响连接字符串的更改，就不需要重新编译应用程序。相反，您可以直接更改 web.config 文件中的连接字符串。

如图 13-4 所示，如果在配置数据源向导的下一步中选中“是”框，ASP.NET 可以自动将连接字符串存储在 web.config 文件中。这样，您就不必手动编辑 web.config 文件或编写代码来检索连接字符串。选中此复选框后，连接字符串将自动使用您提供的名称保存。

此图还显示了保存连接字符串时 web.config 文件中所做的条目。在此示例中，web.config 文件包含一个 connectionStrings 元素，该元素为每个连接字符串包含一个 add 元素。在示例中，连接字符串名为 HalloweenConnectionString，且该连接字符串引用存储在项目 App_Data 文件夹中的名为 Halloween 的 LocalDB 数据库。

最后，此图显示了为数据源生成的 aspx 代码如何按名称引用连接字符串。在此示例中，阴影部分显示了 ConnectionString 属性的值。如您所见，它以单词 ConnectionStrings 开头，后跟冒号和要使用的连接字符串的名称。请注意，此代码由配置数据源向导自动生成，因此您无需自己编写。

## 用于将连接字符串保存在 web.config 文件中的对话框

![](img/5851b0288f4f8850a77a096ee3768af3_428_0.png)

## web.config 文件的 ConnectionStrings 部分

```
<connectionStrings>
    <add name="HalloweenConnectionString"
         connectionString="Data Source=(LocalDB)\\v11.0;
             AttachDbFilename=|DataDirectory|\\Halloween.mdf;
             Integrated Security=True" providerName="System.Data.SqlClient" />
</connectionStrings>
```

## 引用 web.config 文件中连接字符串的 aspx 代码

```
<asp:SqlDataSource ID="SqlDataSource1" runat="server"
    ConnectionString="<%$ ConnectionStrings:HalloweenConnectionString %>"
    SelectCommand="SELECT [CategoryID], [LongName] FROM [Categories]"
    ORDER BY [LongName]">
</asp:SqlDataSource>
```

## 描述

- ASP.NET 应用程序可以将连接字符串存储在 web.config 文件中。

- 如果在 web.config 文件中保存连接字符串，数据源控件的 ConnectionString 属性将包含一段特殊代码，用于从 web.config 文件中检索连接字符串。

- 如果不在 web.config 文件中保存连接字符串，ConnectionString 属性将指定实际的连接字符串。

- 最好始终在 web.config 文件中保存连接字符串。然后，如果数据库的位置发生更改，可以在 web.config 文件中更改连接字符串，而不是在使用该连接的每个数据源中更改。

## 如何配置 Select 语句

图 13-5 显示了在执行向导步骤时如何为数据源配置 Select 语句。最简单的方法是从单个表或视图中选择查询的列。您还可以指定自定义 SQL 语句或存储过程，如本章后面所示。

要从表中选择列，请使用 Name 下拉列表选择表。然后，在 Columns 列表框中选中要检索的每个列。在此图中，我选择了 Products 表并选中了四个列：ProductID、Name、UnitPrice 和 OnHand。

当您在列表框中选中列时，向导会在对话框底部的文本框中创建显示 Select 语句。在此示例中，Select 语句指示数据源将从 Products 表中检索 ProductID、Name、UnitPrice 和 OnHand 列。

Columns 列表框右侧的按钮允许您指定选择数据的其他选项。例如，如果要对检索到的数据进行排序，可以单击 ORDER BY 按钮以显示一个对话框，该对话框允许您选择最多三个排序列。如果要选择满足特定条件的行，可以单击 WHERE 按钮以显示下一个图中描述的对话框。如果要使用高级功能，可以单击 Advanced 按钮以显示图 13-18 中描述的对话框。

完成指定要让数据源检索的数据后，单击 Next。这将带您进入一个包含 Test Query 按钮的对话框。如果单击此按钮，向导将立即检索您指定的数据。然后，您可以查看这些数据以确保查询检索了您预期的数据。如果没有，可以单击 Back 按钮并根据需要调整查询。

## 用于定义 Select 语句的对话框

![](img/5851b0288f4f8850a77a096ee3768af3_430_0.png)

## 描述

- 要配置 Select 语句，您可以选择是使用自定义 SQL 语句，还是指定数据库中表或视图的列。

- 如果选择从表或视图中选择列，可以选择要检索的表或视图及列。可以单击 ORDER BY 按钮来指定记录的排序方式。还可以单击 WHERE 按钮来指定选择条件，如图 13-6 所示。

- 如果选择使用自定义 SQL 语句，下一个对话框允许您输入 SQL 语句，如图 13-8 所示，或单击 Query Builder 按钮来构建查询，如图 13-9 所示。

