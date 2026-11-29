

```
Connection = new OleDbConnection("Provider=MSDAORA;" +
"Data Source=MySID;" +
"User ID=MyUserID;" +
"Password=MyPassWord;");
```

您需要使用应用程序中实现的真实参数值，替换此连接对象中的那些标称值，例如 MySID、MyUserID 和 MyPassWord。

要使用 OracleClient 为 Oracle 数据库构建连接字符串，您应该了解大多数参数都包含在 tnsnames.ora 文件中，且 Oracle 连接字符串与 Oracle 名称解析密不可分。假设我们在 tnsnames.ora 文件中定义了如下所示的数据库别名 OraDb：

```
OraDb =
(DESCRIPTION=
(ADDRESS_LIST=
(ADDRESS=(PROTOCOL=TCP)(HOST=OTNSRVR)(PORT=1521))
(CONNECT_DATA=
(SERVER=DEDICATED)
(SERVICE_NAME=ORCL)
)
)
```

要使用上述 tnsnames.ora 文件中定义的 OraDb 别名，您可以创建一个非常简单的连接字符串。使用 OracleClient 构建并将由 Oracle 数据库使用的示例连接字符串如下：

```
OraDb = new OracleConnection("Data Source=OraDb;" +
"User ID=MyUserID;" +
"Password=MyPassWord;");
```

在上一节中，我们讨论了使用 OLEDB 数据提供程序开发数据驱动型应用程序。在以下各节中，我们将向用户展示如何使用不同的数据提供程序开发连接到 SQL Server 或 Oracle 数据库的专业数据驱动型应用程序。首先，我们讨论 SQL Server 数据库的数据查询，然后是 Oracle 数据库。

在本节中，我们使用 SQL Server 2005 Express 数据库，并使用 SQL Server 数据提供程序将其与示例项目连接。本示例项目中使用的 SQL Server 数据库文件是 CSE_DEPT.mdf，该文件是在第 2 章中开发的。您可以从随附 FTP 站点上的 Database\SQLServer 文件夹中获取它（参见第 1 章）。使用 SQL Server 2005 SP2 Express 版的优势包括但不限于：

- SQL Server 2005 Express 与 SQL Server 2005 数据库完全兼容，并具有后者的全部功能。
- SQL Server 2005 Express 可从 Microsoft 站点免费轻松下载。
- SQL Server Management Studio Express 2005 也可免费下载并安装到本地计算机。您可以使用此工具轻松便捷地构建数据库。
- SQL Client 可免费下载并安装到本地计算机。您可以在本地计算机上同时安装 SQL Server 和 Client，以便轻松开发连接到 SQL Server 数据库的专业数据驱动型应用程序。

## 5.19.2 使用通用运行时对象查询数据

现在我们需要创建一个名为 SQLSelectRTObject 的 Visual C# 2008 项目，包含五个窗体：LogIn、Selection、Faculty、Course 和 Student。由于本项目与上一节开发的项目 AccessSelectRTObject 非常相似，因此您无需为本项目重新开发所有代码。您需要创建一个名为 SQLSelectRTObject 的新项目，并使用 Project|Add Existing Item 菜单将上一项目中的所有四个窗体（LogIn 除外）添加到本项目中。之所以在此窗体添加操作中未包含 LogIn 窗体，是因为我们希望修改新项目中的默认 Form1，将其作为我们的 LogIn 窗体。否则，如果您删除默认 Form1 并将 LogIn 窗体添加到新项目中，过程将会比较困难和复杂，因为默认 Form1 作为启动窗体，系统已为其创建了一些相关默认代码。如果您执行了该删除操作，则需要对这些代码进行一些修改。连接到不同数据库的这两个项目之间的重要差异如下：

- 每个窗体对象的命名空间
- 依赖于数据提供程序的对象，包括连接字符串

为节省时间，本节仅强调本项目与上一项目之间存在的不同代码。现在让我们创建一个新的基于 Windows 的 Visual C# 2008 项目，并将其命名为 SQLSelectRTObject。

从解决方案资源管理器窗口打开默认的 Form1 窗口，并对此窗体执行以下操作：

1. 将窗体文件对象的名称从 Form1.cs 更改为 LogInForm.cs。
2. 在消息框中单击“是”，以允许 Visual C# 重命名此窗体对象的所有引用。
3. 将窗口对象的名称从 Form1 更改为 LogInForm。

现在我们需要通过从项目 AccessSelectRTObject 的 LogInForm 复制所有控件并将其粘贴到新项目 SQLSelectRTObject 的 LogInForm 中来修改 LoginForm。具体操作如下：打开上一节开发的项目 AccessSelectRTObject 中的登录窗体，转到 Edit|Copy All 以选择该窗体上的所有控件，然后转到 Edit|Copy 将它们全部复制。现在返回到新项目 SQLSelectRTObject 中的 LoginForm 窗口。转到 Edit|Paste 将所有复制的控件粘贴到此窗口。

接下来，我们需要将其他四个窗体添加到新项目中。具体操作如下：单击 Project 菜单项，然后单击 Add Existing Item；浏览到 AccessSelectRTObject 项目文件夹。按住键盘上的 Ctrl 键，逐个单击其他四个窗体：SelectionForm.cs、FacultyForm.cs、CourseForm.cs 和 StudentForm.cs。单击 Add 按钮将这些窗体添加到当前项目中。

接下来，我们需要按如下所示更改以下窗体文件对象的名称：

- 将 Faculty.cs 更改为 Faculty Form.cs。
- 将 Course.cs 更改为 Course Form.cs。
- 将 Student.cs 更改为 Student Form.cs。

之所以需要进行此修改，是因为这些窗体文件对象的名称与数据库中的数据表名称存在重复。例如，我们有一个名为 Login 的登录窗体文件对象，但我们在 CSE_DEPT 数据库中也有一个名为 Login 的数据表。这些重复在稍后为 LINQ to SQL 方法创建实体类时会导致一些编译错误，因为扩展类可能与窗体文件对象具有相同的名称。为避免这些错误，我们需要进行这些修改。

除了更改窗体文件对象的名称外，您还需要修改这四个添加窗体的命名空间。原因是，由于我们只是将这些窗体添加到新项目中而未触及任何代码部分，因此每个添加窗体的代码窗口中的命名空间仍然是旧的 AccessSelectRTObject。为了使用每个窗体上的代码，我们必须将这些命名空间更改为当前项目或命名空间 SQLSelectRTObject。

例如，要更改 Faculty 窗体代码的命名空间，请执行以下操作：

1. 打开 Faculty 窗体对象的代码窗口。
2. 将位于系统命名空间声明部分下方第一行代码的命名空间（项目名称）从 AccessSelectRTObject 更改为 SQLSelectRTObject。
3. 双击该项打开 Faculty 窗体设计文件 Faculty Form.Designer.cs（它是 Faculty Form.cs 的子文件夹）。
4. 将此窗口第一行代码中的命名空间从 AccessSelectRTObject 更改为 SQLSelectRTObject。

分别对其他三个窗体（Selection Form、Course Form 和 Student Form）执行相同操作，以完成命名空间修改。如果您未修改这些添加窗体上的命名空间，可能会遇到一些编译错误 [unsuitable override method Dispose()]。

## 5.19.2.1 使用通用运行时对象为 Login 窗体查询数据

通过单击解决方案资源管理器窗口中的“查看代码”按钮打开 LoginForm 代码窗口，以开始我们的编码。我们需要做的第一件事是添加 SqlClient 命名空间，因为它包含与 SQL Server 数据提供程序相关的所有数据组件，我们需要它来访问本项目中的 SQL Server 数据库。在此代码窗口顶部的命名空间声明部分中，键入以下代码行：

```
using System.Data.SqlClient;
```

开发本节代码的简便方法是修改我们在上一节为项目 AccessSelectRTObject 中的 LoginForm 创建的代码。打开该项目和 LoginForm 的代码窗口，复制所有代码，然后粘贴

