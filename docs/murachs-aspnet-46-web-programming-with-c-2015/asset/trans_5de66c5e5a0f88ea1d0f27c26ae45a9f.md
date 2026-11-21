

## 如何创建连接

如果你在图 13-2 所示的“配置数据源”对话框中单击“新建连接”按钮，将显示图 13-3 所示的“添加连接”对话框。此对话框可帮助你识别要访问的数据库并提供访问所需的信息。不过，具体操作取决于你使用的是 SQL Server Express LocalDB（只能在自己的 PC 上运行）；运行在自己 PC 上的 SQL Server Express 数据库服务器；还是运行在远程服务器上的数据库服务器。

如果你使用的是 SQL Server Express LocalDB，可以从“更改数据源”对话框中选择“Microsoft SQL Server 数据库文件”数据源。然后，只需在“添加连接”对话框中标识数据库文件即可。例如，在本图中，连接针对的是 Halloween 数据库文件。请注意，此处显示的文件未包含在项目中。这表明你可以使用 LocalDB 处理项目外部的数据库文件。

对于登录信息，应选择“使用 Windows 身份验证”选项。然后，SQL Server Express LocalDB 将使用你登录 Windows 时使用的登录名和密码作为数据库服务器的名称和密码。因此，你不需要在此对话框中提供单独的用户名和密码。在提供完连接信息后，可以单击“测试连接”按钮以确保连接正常。

你也可以使用 SQL Server 2014 Express 的完整版，而非 SQL Server 2014 Express LocalDB。SQL Server Express 是 SQL Server 2014 的精简版，提供与完整版相同的所有服务。如果你在自己的 PC 上使用 SQL Server Express，可以使用“Microsoft SQL Server”数据源。然后，在“添加连接”对话框中，需要指定服务器名称。在这种情况下，可以使用 localhost 关键字指定数据库服务器与应用程序运行在同一台 PC 上。此关键字后应跟反斜杠和数据库名称：SqlExpress。或者，也可以从下拉列表中选择服务器名称，列表将包含类似 ANNE-PC\SQLEXPRESS 的计算机名称。不过，如果要将应用程序从一台计算机移植到另一台计算机，最好使用 localhost。

输入服务器名称后，可以输入或选择要连接的数据库名称。也可以输入所需的登录信息。不过，与使用 SQL Server Express LocalDB 时一样，通常对 SQL Server Express 使用 Windows 身份验证。

如果需要连接到通过网络可用的数据库服务器上运行的 SQL Server 数据库，可以像对待 SQL Server Express 一样使用“Microsoft SQL Server”数据源。这适用于 SQL Server 2005、2008、2012 和 2014 数据库。然后，需要从网络管理员或数据库管理员处获取连接信息。此信息将包括数据库服务器名称、登录信息和数据库名称。一旦建立与数据库的连接，即可将该连接用于所有使用该数据库的其他应用程序。

## 定义连接的对话框

![](img/5cb033197cf93d63092d2de16fc45438_468_0.png)

## 描述

- 第一次创建连接时，将显示“更改数据源”对话框，以便你选择要使用的数据源和数据提供程序。如果选中“始终使用此选择”选项，则每次创建连接时都会使用你的选择。要更改这些选项，请在“添加连接”对话框中单击“更改”按钮。
- 要为使用 SQL Server Express LocalDB 的数据库文件创建连接，请使用“Microsoft SQL Server 数据库文件”数据源。然后，指定文件的名称和路径，并在“添加连接”对话框中输入登录到服务器所需的信息。
- 要为本地或远程 SQL Server 数据库服务器上的数据库创建连接，请使用“Microsoft SQL Server”数据源。然后，指定包含数据库的服务器名称，输入登录到服务器所需的信息，并在“添加连接”对话框中指定要连接的数据库名称。
- 要确保连接配置正确，可以在“添加连接”对话框中单击“测试连接”按钮。

第一次创建连接时，Visual Studio 会自动显示“更改数据源”对话框，以便你选择要使用的数据源和数据提供程序。在大多数情况下，选择数据源时默认选定的数据提供程序就是你想要使用的那个。例如，如果选择“Microsoft SQL Server”或“Microsoft SQL Server 数据库文件”数据源，数据提供程序将默认为“.NET Framework Data Provider for SQL Server”。

如果希望默认使用所选的数据提供程序，也可以选中“始终使用此选择”选项。然后，如果需要为其他类型的数据库创建连接，可以在“添加连接”对话框中单击“更改”按钮，再次显示“更改数据源”对话框。例如，如果要为 Access 数据库创建连接，可以选择“Microsoft Access 数据库文件”数据源以使用 OLE DB 数据提供程序。

## 如何将连接字符串保存在 Web.config 文件中

虽然可以将连接字符串硬编码到程序中，但将连接字符串存储在应用程序的 Web.config 文件中要好得多。这样，如果将数据库移动到另一台服务器或进行其他影响连接字符串的更改，就不必更改连接字符串的每个实例，然后重新编译应用程序。相反，只需在 Web.config 文件中更改连接字符串即可。

如图 13-4 所示，如果在“配置数据源”向导的下一步中选中“是”框，ASP.NET 可以自动将连接字符串存储在 Web.config 文件中。这样，你就不必手动编辑 Web.config 文件或编写代码来检索连接字符串。选中此复选框后，连接字符串将自动使用你提供的名称保存。

此图还显示了保存连接字符串时在 Web.config 文件中创建的条目。在此示例中，Web.config 文件包含一个 connectionStrings 元素，该元素为每个连接字符串包含一个 add 元素。在示例中，连接字符串名为 HalloweenConnectionString，且该连接字符串引用存储在项目 App_Data 文件夹中的名为 Halloween 的 LocalDB 数据库。

最后，此图显示了为数据源生成的 aspx 代码如何按名称引用连接字符串。在此示例中，阴影部分显示了 ConnectionString 属性的值。如你所见，它以单词 ConnectionStrings 开头，后跟冒号和要使用的连接字符串名称。请注意，此代码由“配置数据源”向导自动生成，因此你无需自己编写。

## 用于在 Web.config 文件中保存连接字符串的对话框

![](img/5cb033197cf93d63092d2de16fc45438_470_0.png)

## Web.config 文件中的 ConnectionStrings 节

```xml
<connectionStrings>
    <add name="HalloweenConnection"
        connectionString="Data Source=(LocalDB)\\MSSQLLocalDB;
        AttachDbFilename=|DataDirectory|\\Halloween.mdf;
        Integrated Security=True" providerName="System.Data.SqlClient" />
</connectionStrings>
```

## 引用 Web.config 文件中连接字符串的 aspx 代码

```asp
<asp:SqlDataSource ID="SqlDataSource1" runat="server"
    ConnectionString="<%$ ConnectionStrings:HalloweenConnection %>"
    SelectCommand="SELECT [CategoryID], [LongName] FROM [Categories]
    ORDER BY [LongName]" >
</asp:SqlDataSource>
```

## 描述

- ASP.NET 应用程序可以将连接字符串存储在 Web.config 文件中。
- 如果在 Web.config 文件中保存连接字符串，数据源控件的 ConnectionString 属性将包含一段特殊代码，用于从 Web.config 文件中检索连接字符串。
- 如果不在 Web.config 文件中保存连接字符串，ConnectionString 属性将指定实际的连接字符串。
- 最好始终在 Web.config 文件中保存连接字符串。然后，如果数据库位置发生更改，可以在 Web.config 文件中更改连接字符串，而无需在使用该连接的每个数据源中更改。

