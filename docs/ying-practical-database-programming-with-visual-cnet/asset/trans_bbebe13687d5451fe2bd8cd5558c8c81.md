

## 表 3.3 连接类和数据库

| 连接类 | 关联数据库 |
|---|---|
| OdbcConnection | ODBC 数据源 |
| OleDbConnection | OLE DB 数据库 |
| SqlConnection | SQL Server 数据库 |
| OracleConnection | Oracle 数据库 |

定义连接需要相当多的参数，但其中只有五个参数在大多数数据驱动的应用程序中被广泛使用：

- 1. 提供程序
- 2. 数据源
- 3. 数据库
- 4. 用户 ID
- 5. 密码

对于不同的数据库，连接字符串中包含的参数可能略有差异。例如，OLE DB 和 ODBC 数据库都需要在连接字符串中包含所有这五个参数，以连接到 OleDb 或 Odbc 数据源。但对于 SQL Server 数据库连接，您可能需要使用 Server 来替换 Provider 参数；而对于 Oracle 数据库连接，您的连接字符串根本不需要 Provider 和 Database 参数。您可以在第 5.20.2 节中找到这些差异。

连接字符串中的参数名称不区分大小写，但某些参数（如 Password 或 PWD）可能区分大小写。许多连接字符串属性可以单独读取。例如，state 属性是数据驱动应用程序中最有用的属性之一。通过检查此属性，您可以了解数据库与项目之间的当前连接状态，并且这种检查对于您决定程序应走哪条路径是必要的。您还可以通过检查此属性来避免与数据源连接相关的不必要错误。例如，如果数据库尚未连接到您的应用程序，则无法执行任何数据操作。通过检查此属性，您可以清楚了解您的应用程序是否已连接到数据库。

带有常规连接字符串的典型数据连接实例可以用以下代码表示：

```
xxxxConnection Connection
= new xxxxConnection("Provider=MyProvider;" +
"Data Source=MyServer;" +
"Database=MyDatabase;" +
"User ID=MyUserID;" +
"Password=MyPassWord;")
```

其中 xxx 应替换为您实际应用程序中选择的数据提供程序，例如 OleDb、Sql 或 Oracle。您需要使用应用程序中实现的实际参数值来替换应用程序中的那些标称值，例如 MyServer、MyDatabase、MyUserID 和 MyPassWord。

Provider 参数表示您选择的数据库驱动程序。如果您在计算机上安装了本地 SQL 服务器和客户端（例如 SQL Server 2005 Express），则 Provider 应为 localhost。如果您使用的是远程 SQL Server 实例，则需要使用该远程服务器的网络名称。如果您在计算机上使用的是 SQLX 的默认命名实例，则需要使用 .\SQLXPRESS 作为 Provider 参数的值。对于 Oracle 服务器数据库，您不需要使用此参数。

Data Source 参数表示安装并运行 SQL 服务器或 Oracle 服务器的网络计算机的名称。Database 参数标识您的数据库名称。User ID 和 Password 参数用于数据库的安全问题。在大多数情况下，使用默认的 Windows NT 安全身份验证。下面列出了用于不同数据库的一些典型 Connection 实例：

```
**OLE DB Data Provider for Microsoft Access Database:**
OleDbConnection Connection
= new OleDbConnection("Provider=Microsoft.Jet.OLEDB.4.0;" +
"Data Source=C:\database\CSE_DEPT.mdb;" +
"User ID=MyUserID;" +
"Password=MyPassWord;")
```

```
**SQL Server Data Provider for SQL Server Database:**
SqlConnection Connection
= new SqlConnection("Server=localhost;" +
"Data Source=YBATI\SQLXPRESS;" +
"Database=CSE_DEPT;" +
"Integrated Security=SSPI")
```

```
**Oracle Data Provider for Oracle Database:**
OracleConnection Connection
= new OracleConnection("Data Source=XE;" +
"User Id=system;" +
"Password=rebacK")
```

除了连接字符串和 state 等重要属性外，Connection 类还包含一些重要方法，例如 Open() 和 Close() 方法。要在数据源和应用程序之间建立真正的连接，需要使用 Open() 方法；在完成数据操作并想要退出应用程序时，也需要使用 Close() 方法。

### 3.4.2.1 Connection 类的 Open() 方法

要在数据库和应用程序之间建立真正的连接，会调用 Connection 类的 Open() 方法，并使用连接字符串指定的属性设置打开到数据源的连接。关于此连接的一个重要问题是，您必须确保该连接是无错误的连接，换句话说，连接成功，并且您可以使用此连接从应用程序访问所需的数据源而不会出现任何问题。其中一个

```
string strConnectionString = "Provider=Microsoft.ACE.OLEDB.12.0;" +
"Data Source=C:\\Database\\Access\\CSE_DEPT.accdb;";
accConnection = new OleDbConnection(strConnectionString);
try
{
accConnection.Open();
}
catch (OleDbException e)
{
MessageBox.Show("Access Error");
MessageBox.Show("Error Code = " + e.ErrorCode);
MessageBox.Show("Error Message = " + e.Message);
}
catch (InvalidOperationException e)
{
MessageBox.Show("Invalid Message = " + e.Message);
}
if (accConnection.State != ConnectionState.Open)
{
MessageBox.Show("Database connection is Failed");
Application.Exit();
}
}
```

图 3.3 打开连接的示例代码。

Microsoft.ACE.OLEDB.12.0 驱动程序（适用于 Microsoft Access 2007 的驱动程序）被用作数据提供程序，Microsoft Access 2007 数据库文件 CSE_DEPT.accdb 位于本地计算机的 database\Access 文件夹中。在创建新的 OleDbConnection 对象后，Open() 方法（嵌入在 try...catch 块中）会被执行以打开此连接。执行此 Open() 方法后，可能会发生两种典型错误，即 OleDbException 或 InvalidOperationException。如果发生并捕获了这些错误之一，将显示相关消息。

为确保连接无错误，会使用 Connection 类的 State 属性。该属性有两个可能的值：Open 或 Closed。通过检查此属性，我们可以检查连接是否成功。如果连接失败，项目将退出，因为如果没有设置此连接对象且数据库连接不成功，我们将无法执行任何操作。

### 3.4.2.2 Connection 类的 Close() 方法

Close() 方法是 Open() 方法的配套方法，用于在完成对数据源的数据操作后关闭数据库与应用程序之间的连接。在完成对任何数据源的数据访问后，您应该关闭已连接到数据源的任何连接对象，否则在下次运行项目时尝试重新打开该连接时可能会遇到错误。

```
' clean up the objects used
accConnection.Close()
accConnection.Dispose()
```

图 3.4 资源清理的示例代码。

与作为访问和操作数据源关键的 Open() 方法不同，当您尝试关闭已关闭的连接时，Close() 方法不会抛出任何异常。因此，您不需要为该方法使用 try...catch 块来捕获任何错误。

## 3.4.2 Connection 类的 Dispose() 方法

Connection 类的 Dispose() 方法是一个重载方法，用于释放 Connection 对象所使用的资源。您需要在执行 Close() 方法后调用此方法，以执行清理工作并释放 Connection 对象在访问和操作数据源期间所使用的所有资源。虽然由于系统工具（垃圾回收）可以定期检查并清理计算机中未使用对象所使用的所有资源，因此您不必调用此 Dispose() 方法来执行清理工作，但强烈建议您进行此类编码，以使您的程序更专业、更高效。图 3.4 显示了一段示例代码。

既然我们已经讨论完了数据提供程序中定义的第一个组件（即 Connection 对象），现在让我们来看看下一个对象，即 Command 对象。由于 Command 对象和 Parameter 对象之间存在密切关系，我们将在一个章节中讨论这两个对象。

## 3.4.3 Command 和 Parameter 类

Command 对象用于针对数据库执行命令，例如数据查询、操作查询，甚至存储过程。事实上，数据源与应用程序之间的所有数据访问和数据操作都是通过执行带有一组参数的 Command 对象来实现的。

Command 类可以分为不同的类别，这些类别基于不同的数据提供程序。对于常用的数据提供程序（例如 OLE DB、ODBC、SQL Server 和 Oracle），每个都有自己的 Command 类。每个 Command 类都由不同的前缀标识，例如 OleDbCommand、OdbcCommand、SqlCommand 和 OracleCommand。尽管这些不同的 Command 对象属于不同的数据提供程序，但它们具有相似的属性和方法，并且功能等效。

根据 ADO.NET 的架构，当使用 Command 对象执行数据查询或数据操作时，它可以扮演两种不同的角色。请参阅图 3.1 和 3.2。在图 3.1 中，如果使用 TableAdapter 执行数据查询，并且所有数据表都作为数据缓存单元嵌入到 DataSet 中，则 Command 对象被嵌入到 TableAdapter 的不同查询方法中，例如 SelectCommand、InsertCommand、UpdateCommand 和 DeleteCommand，并 is ex

