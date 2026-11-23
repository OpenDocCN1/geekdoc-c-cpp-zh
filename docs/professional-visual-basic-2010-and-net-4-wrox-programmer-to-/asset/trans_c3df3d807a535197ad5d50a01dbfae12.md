

Data Source=(local);Initial Catalog=pubs;Integrated Security=SSPI;
或者，您可以使用更专门针对 SQL Server 的连接字符串格式。此示例将连接到与前一个示例相同的数据库：
Server=(local);Database=pubs;Trusted Connection=true;

## 命令对象

建立连接后，可以使用 Command 对象从数据源（例如 SQL Server）执行命令并返回结果。可以使用 Command 构造函数创建 Command 对象，也可以通过调用 Connection 对象的 CreateCommand 方法来创建。使用 Command 构造函数创建 Command 对象时，需要指定要在数据源上执行的 SQL 语句以及一个 Connection 对象。Command 对象的 SQL 语句可以使用 CommandText 属性进行查询和修改。以下代码演示了执行 SELECT 命令并返回 DataReader 对象的示例：

```
Build the command string.
Dim sql As String = "SELECT * FROM authors"
Dim connectionString As String = "Database=pubs;"
& "Server=(local);Integrated Security=SSPI;"
' Initialize the SqlCommand with the SQL
' command and connection strings.
Dim command As New SqlCommand(sql,
New SqlConnection(connectionString))
' Open the connection.
command.Connection.Open()
' Execute the command, and return
' a SqlDataReader object.
Dim reader As SqlDataReader = _
' CommandBehavior.CloseConnection flag the
' DataAdapter to automatically close the DB connection
' when it is closed.
Dim dataAdapter As SqlDataReader = _
command.ExecuteReader(CommandBehavior.CloseConnection)
```

Command 对象的 CommandText 属性除了执行标准的 SELECT、UPDATE、INSERT 和 DELETE 语句外，还执行所有 SQL 语句。例如，您可以通过从 Command 对象执行相应的 SQL 来创建表、外键、主键等。

Command 对象公开了多个执行方法来执行预期操作。当以数据流形式返回结果时，使用 ExecuteReader 返回 DataReader 对象。ExecuteScalar 用于返回单个值。ExecuteNonQuery 用于执行不返回行的命令，这通常包括带有输出参数和/或返回值的存储过程。（您将在本章后面了解存储过程。）最后，ExecuteXmlReader 返回 XmlReader，可用于读取从数据库返回的 XML 块。（您将在 XML 章节中看到此用法。）

在将 DataAdapter 与 DataSet 一起使用时，Command 对象用于通过 DataAdapter 对象的 SelectCommand、InsertCommand、UpdateCommand 和 DeleteCommand 属性在数据源上返回和修改数据。

> 请注意，必须在调用 Fill 方法之前设置 DataAdapter 对象的 SelectCommand 属性。

必须在调用 Update 方法之前设置 InsertCommand、UpdateCommand 和 DeleteCommand 属性。当您查看 DataAdapter 对象时，将更深入地了解这一点。

## 将存储过程与命令对象一起使用

使用存储过程的动机很简单。假设您有以下代码：

```
SELECT au_lname FROM authors WHERE au_id='172-32-1176';
```

如果使用 SqlCommand 上的 ExecuteReader（或任何执行方法）将其传递给 SQL Server，SQL Server 在运行前必须先编译代码，这与 VB .NET 应用程序在执行前必须先编译的方式非常相似。这种编译会占用 SQL Server 的时间，因此很容易推断，如果您能减少 SQL Server 需要执行的编译量，数据库性能应该会提高。（将编译应用程序的执行速度与解释代码进行比较。）

存储过程正是为此而设：您创建一个过程，将其存储在数据库中，因为该过程会被提前识别和理解，所以可以提前编译并准备好在您的应用程序中使用。

在代码中使用存储过程的另一个好处是，它通常更安全。在不使用存储过程的情况下使用 SQL 时，总会有通过字符串拼接来构建 SQL 语句的诱惑。这样做存在危险——特别是如果其中一些字符串是用户生成的——生成的 SQL 可能无效或恶意；例如，如果您有一个文本框，用户可以在其中输入搜索条件，然后将其拼接到查询中，使用如下代码：

```
Dim sql As String = "SELECT * FROM mytable WHERE field LIKE '" & query & "%'"
```

这看起来无害，但如果用户输入类似下面的内容，您很快就会遇到麻烦：

```
Bob:delete * from systables;
```

使用存储过程可以防止发生此类攻击。

存储过程非常易于使用，但访问它们的代码有时有点冗长。下一节演示了一些可以使访问存储过程更加直接的代码，但为了更清晰地说明，让我们先构建一个简单的应用程序，演示如何创建和调用存储过程。

## 创建存储过程

要创建存储过程，可以使用 Visual Studio .NET 中的工具，或者如果您使用的是 SQL Server 2000，可以使用 SQL Server 的 Enterprise Manager 中的工具；如果使用的是 SQL Server 2005/2008，可以使用 SQL Server Management Studio 中的工具。（从技术上讲，您可以使用第三方工具，或者直接在传统的 SQL 脚本中创建存储过程。）

此示例构建一个存储过程，用于返回给定作者 ID 的所有列。实现此功能的 SQL 如下所示：

```
SELECT
    au_id, au_lname, au_fname, phone,
    address, city, state, zip, contract
FROM
    authors
WHERE
    au_id = whatever author ID you want
```

“无论您想要哪个作者 ID”这一部分很重要。使用存储过程时，通常需要能够向存储过程提供参数并在代码中使用它们。这不是一本关于 SQL Server 的书，因此本示例仅关注相关原理。您可以在网上找到更多关于存储过程的资源（它们已经存在很长时间了，而且绝对不是 .NET 特有的功能）。

SQL Server 中的变量以 @ 符号开头，因此如果您有一个名为 au_id 的变量，则 SQL 将如下所示：

```
SELECT
    au_id, au_lname, au_fname, phone,
    address, city, state, zip, contract
FROM
    authors
WHERE
    au_id = @au_id
```

在 Visual Studio 中，可以使用服务器资源管理器访问存储过程。只需添加新的数据连接（或使用现有数据连接），然后在管理树中深入到存储过程文件夹。已经加载了许多存储过程。bnroyalty 过程是示例 pubs 数据库开发人员提供的存储过程。图 10-2 说明了 Visual Studio 中 pubs 数据库的存储过程。

![](img/855329d412afe94041d9d66af91073f1_444_0.png)

图 10-2

要创建新的存储过程，只需在服务器资源管理器中右键单击存储过程文件夹，然后选择添加新存储过程以调用编辑器窗口。

存储过程可以是单个 SQL 语句，也可以是复杂的语句集。T-SQL 支持分支、循环和其他变量声明，这可能会导致相当复杂的存储过程代码。但是，您的存储过程只是一行 SQL。您需要声明要传入的参数 (@au_id) 和过程名称：usp_authors_GetBy_ID。以下是存储过程的代码：

```
CREATE PROCEDURE usp_authors_GetBy_ID
@au_id varchar(11)
AS
SELECT
au_id, au_lname, au_fname, phone,
address, city, state, zip, contract
FROM
authors
WHERE
au_id = @au_id
```

单击确定将存储过程保存到数据库中。现在您可以从代码访问此存储过程。

## 调用存储过程

调用存储过程只需创建一个 SqlConnection 对象来连接数据库，以及一个 SqlCommand 对象来运行存储过程。

现在您需要决定调用存储过程时要返回什么。在此示例中，您返回 SqlDataReader 对象的一个实例。TestForm.vb 文件包含一个名为 GetAuthorSqlReader 的方法，它接受作者 ID 并返回 SqlDataReader 的一个实例。以下是该方法的代码：

```
Private Function GetAuthorSqlReader(ByVal authorID As String) As SqlDataReader
Dim cn As SqlConnection
Dim command As SqlCommand = New SqlCommand("usp_authors_Get_By_ID",
GetPubsConnection())
' Tell the command we are calling a stored procedure
command.CommandType = CommandType.StoredProcedure
' Add the au_id parameter information to the command
command.Parameters.Add(New SqlParameter("@au_id", authorID))
' The reader requires an open connection
command.Connection.Open()
' Execute the sql and return the reader
Return command.ExecuteReader(CommandBehavior.CloseConnection)
End Function
```

请注意，在 SqlCommand 的构造函数调用中，您已将创建到 pubs 数据库的连接提取到一个单独的帮助器方法中。这将在窗体的其他代码示例中使用。

