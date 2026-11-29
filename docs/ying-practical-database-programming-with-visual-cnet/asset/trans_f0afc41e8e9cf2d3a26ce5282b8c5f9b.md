

```
[WebMethod]
public DataSet GetOracleSelectDataSet(string FacultyName)
{
    OracleConnection oraConnection = new OracleConnection();
    OracleSelectResult oraResult = new OracleSelectResult();
    OracleDataAdapter oraAdapter = new OracleDataAdapter();
    DataSet dsFaculty = new DataSet();
    int intResult = 0;
    string strmString = "SELECT faculty_id, office, phone, college, title, email FROM Faculty " +
    "WHERE faculty_name = :facultyName";
    oraResult.OracleConnection = oraConnection;
    oraResult.OracleCommand = oraCommand;
    if (oraConnection == null)
    {
        oraResult.OracleRequestError = "Database connection is failed";
        ReportError(oraResult);
        return null;
    }
    oraCommand.Connection = oraConnection;
    oraCommand.CommandType = CommandType.Text;
    oraCommand.CommandText = strmString;
    oraCommand.Parameters.Add("FacultyName", OracleType.VarChar).Value = FacultyName;
    oraAdapter.SelectCommand = oraCommand;
    intResult = oraAdapter.Fill(dsFaculty, "Faculty");
    if (intResult == 0)
    {
        oraResult.OracleRequestError = "No matched faculty found";
        ReportError(oraResult);
    }
    oraCommand.Close();
    oraCommand.Dispose();
    oraAdapter.Dispose();
    return dsFaculty;
}
```

### 图 9.114 修改后的 Web 方法 GetOracleSelectDataSet.

让我们更仔细地查看这个修改后的 Web 方法，了解其工作原理。

- A. 将此 Web 方法重命名为 GetOracleSelectDataSet.
- B. 将所有数据类的前缀从 Sql 改为 Oracle，将所有数据对象的前缀从 sql 改为 ora。同时将返回的实例名从 SQLResult 改为 OracleResult；将派生类名从 SQLSelectResult 改为 OracleSelectResult.
- C. 修改查询字符串，将动态参数 facultyName 前的 LIKE @ 符号替换为 := 符号，该符号是 Oracle 数据库中使用的赋值运算符.
- D. 将返回的实例名从 SQLResult 改为 OracleResult，并将成员数据从 SQLRequestOK 改为 OracleRequestOK.
- E. 将 SQLConn 的方法名改为 OracleConn.
- F. 将所有数据对象的前缀从 sql 改为 ora.
- G. 修改动态参数的标称名称，删除标称名称 facultyName 前的 @ 符号。同时将其数据类型从 SqlDbType.Text 改为 OracleType.VarChar.
- H. 将返回的实例名从 SQLResult 改为 OracleResult，并将所有数据对象的前缀从 sql 改为 ora.

此时，我们已完成对新 Web Service 项目的所有修改。是时候运行我们的项目来测试数据查询功能了。单击“开始调试”按钮运行我们的 Web Service 项目。单击消息框中的“是”以允许项目以调试模式运行。Web Service 项目的运行状态如图 9.115 所示。

首先，让我们测试 Web 方法 GetOracleSelect() 的功能，以获取所选教职员工的详细信息。单击此方法以打开图 9.116 所示的参数输入页面，并在“值”框中输入所选教职员工姓名 Ying Bai。然后单击“调用”按钮执行此方法。

此 Web 方法的运行结果如图 9.117 所示。所选教职员工的详细信息以 XML 标记格式显示在此内置 Web 界面页面上，如图 9.117 所示。

现在让我们测试下一个 Web 方法 GetOracleSelectSP()。为此，单击此页面右上角的“关闭”按钮关闭当前运行结果页面，并单击“后退”按钮返回初始页面。然后单击 Web 方法 GetOracleSelectSP 以打开其参数输入页面。将所选教职员工姓名（例如 Satish Bhalla）输入到“值”框中，并单击“调用”按钮执行此 Web 方法。

此 Web 方法将调用 Oracle 包 WebSelectFaculty，该包包含我们在上一节中开发的存储过程 SelectFaculty()，用于访问示例 Oracle 数据库以检索所选教职员工的详细信息。运行结果如图 9.118 所示。所选教职员工 Satish Bhalla 的详细信息以 XML 标记形式显示在此内置 Web 界面中。

![](img/11be9e4dde15044cb2e8250d8afd8922_878_0.png)

### 图 9.115 Web 服务项目的运行状态.

![](img/11be9e4dde15044cb2e8250d8afd8922_879_0.png)

### 图 9.116 参数输入页面.

```
<?xml version="1.0" encoding="utf-8" ?>
<College xmlns="http://tempuri.org/WebServiceOracleSelect.xsd">
  <Faculty>
    <FacultyID>B798B00</FacultyID>
    <FacultyName>Ying Bai</FacultyName>
    <FacultyPhone>750-778-1148</FacultyPhone>
    <FacultyEmail>ybai@college.edu</FacultyEmail>
  </Faculty>
  <Faculty>
    <FacultyID>MTC-211</FacultyID>
    <FacultyName>Associate Professor</FacultyName>
    <FacultyPhone>750-778-1148</FacultyPhone>
    <FacultyEmail>jsmith@college.edu</FacultyEmail>
  </Faculty>
</College>
<WebServiceOracleSelectResult>
```

### 图 9.117 Web 方法 GetOracleSelect 的运行结果.

最后让我们测试 Web 方法 GetOracleSelectDataSet()。关闭当前运行结果页面，单击“后退”按钮返回初始页面。单击 Web 方法 GetOracleSelectDataSet 以打开其参数输入内置 Web 界面。输入所选教职员工姓名 Ying Bai，单击“调用”按钮运行此方法。此 Web 方法的运行结果如图 9.119 所示。

![](img/11be9e4dde15044cb2e8250d8afd8922_880_0.png)

![](img/11be9e4dde15044cb2e8250d8afd8922_880_1.png)

如图 9.119 所示，所选教职员工 Ying Bai 包含在 DataSet 中的详细信息已被检索并以 XML 标记格式显示在此内置 Web 界面中。我们的 Web 服务项目非常成功。单击两个内置 Web 界面上的“关闭”按钮以终止我们的 Web Service 项目。完整的 Web Service 项目 WebServiceOracleSelect 可在随附 FTP 站点的文件夹 DBProjects\Chapter 9 中找到（参见第 1 章）。

## 9.9 构建 Web 服务客户端以使用 Web 服务 WEBSERVICEORACLESELECT

要使用此 Web Service 项目，可以开发基于 Windows 或基于 Web 的 Web Service 客户端项目。事实上，构建客户端项目以使用 Web Service 访问 SQL Server 数据库或访问 Oracle 数据库之间没有显著区别。例如，您可以使用我们在上一节中开发的任何客户端项目，例如 WinClientSQLSelect 或 WebClientSQLSelect，对 Web Service 项目 WebServiceOracleSelect 进行小幅修改以使用它。主要修改是用新的 Web 引用类替换 Web 引用，该类是我们新开发的 Web Service WebServiceOracleSelect。请按照以下修改步骤完成这些更改。

- 1. 从基于 Windows 或基于 Web 的客户端项目中删除旧的 Web 引用。您需要先删除 Web 引用对象，然后才能从当前项目中删除 Web_Reference 文件夹。
- 2. 使用“添加 Web 引用”对话框添加新的 Web 引用，运行所需的 Web Service 项目，从运行中的 Web Service 项目复制 URL，并将其粘贴到客户端项目中“添加 Web 引用”对话框的 URL 框中。
- 3. 更改客户端项目中所有数据组件的 Web 引用名称。
- 4. 更改 Web 引用中基类和派生类的名称。
- 5. 更改 Web 引用中所有 Web 方法的名称。

两个完成的客户端项目 WinClientOracleSelect（基于 Windows）和 WebClientOracleSelect（基于 Web）可在随附 FTP 站点的文件夹 DBProjects\Chapter 9 中找到（参见第 1 章）。接下来，让我们开发一个 Web Service 项目，用于向 Oracle 数据库插入数据。

## 9.10 构建 ASP.NET Web Service 项目以向 Oracle 数据库插入数据

基本上，构建 ASP.NET Web Service 以向 SQL Server 数据库插入数据的过程与构建 ASP.NET Web Service 以向 Oracle 数据库插入数据的过程非常相似。主要区别如下：

- 1. Web 配置文件 web.config 中定义的连接字符串
- 2. 每个 Web Service 页面顶部列出的命名空间目录
- 3. 每个 Web Service 页面使用的存储过程
- 4. 每个 Web Service 页面使用的数据查询字符串协议
- 5. Parameters 集合对象的动态参数标称名称

这五个不同点存在于构建向两种数据库插入数据的 Web Service 的过程中。

基于我们在第 9.8 节中进行的讨论和分析，以及 SQL Server 和 Oracle 数据库之间的相似性，我们可以通过修改某些现有 Web Service 来开发向 Oracle 数据库插入数据的 Web Service 项目。

