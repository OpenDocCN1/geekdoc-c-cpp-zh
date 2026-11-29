

```
[WebMethod]
public SQLSelectResult GetSQLSelectSP(string FacultyName)
{
    SqlConnection sqlConnection = new SqlConnection();
    SqlSelectResult SQLSelectResult = new SqlSelectResult();
    SqlDataReader sqlReader;
    DataReader sqlDataReader;
    DataTableReader sqlDataReader;
    string cmdString = "dbo.WebSelectFacultySP";
    SqlResult SQLRequestOK = true;
    SqlConnection = SqlCon();
    if (sqlConnection == null)
    {
        SQLSelectResult.SQLRequestError = "Database connection is failed";
        ReportError(SQLResult);
        return null;
    }
    sqlCommand.Connection = sqlConnection;
    sqlCommand.CommandType = CommandType.StoredProcedure;
    sqlCommand.CommandText = cmdString;
    sqlCommand.Parameters.Add("@FacultyName", SqlDbType.Text).Value = FacultyName;
    sqlReader = sqlCommand.ExecuteReader();
    if (sqlReader.HasRows == true)
    {
        FillFacultyReader(ref sqlReader, sqlReader);
    }
    else
    {
        SQLResult.SQLRequestError = "No matched faculty found";
        ReportError(SQLResult);
    }
    sqlReader.Close();
    sqlConnection.Close();
    sqlCommand.Dispose();
    return SQLSelectResult;
}
```

图 9.22 修改后的 Web 方法—GetSQLSelectSP。

你完成的修改后的 Web 方法 GetSQLSelectSP() 应与图 9.22 中所示的一致。所有修改部分均在图 9.22 的步骤 A、B 和 C 中以粗体突出显示。

现在我们可以运行项目来测试这个新的 Web 方法。在项目运行时，单击第二个 Web 方法 GetSQLSelectSP，然后单击 Invoke 按钮运行它。可以获得与上一个项目相同的运行结果。

你可以看到，在 Web Service 项目中通过调用存储过程来执行数据查询的代码开发是多么容易。接下来，我们想讨论如何使用 DataSet 作为返回对象，以包含从执行 Web Service 项目中获取的所有所需信息。

## 9.3.9 将 DataSet 用作 Web 方法的返回对象

将 DataSet 用作 Web 方法的返回对象的优点是，我们不需要创建任何应用程序类来实例化返回对象。另一个优点是，DataSet 可以包含来自不同表的多条记录，

```
[WebMethod]
public DataSet GetSQLSelectDataSet(string FacultyName)
{
    SqlConnection sqlConnection = new SqlConnection();
    SqlSelectResult.SQLResult = new SqlSelectResult();
    SqlSelectResult.SQLRequestOK = false;
    SqlDataAdapter FacultyAdapter = new SqlDataAdapter();
    DataSet dsFaculty = new DataSet();
    int intResult = 0;
    string cmdString = "SELECT Faculty_id, office, phone, college, title, email FROM Faculty " +
    "WHERE Faculty_name LIKE @facultyName";
    SqlResult.SQLRequestOK = true;
    sqlConnection = SqlConn();
    if (sqlConnection == null)
    {
        SqlSelectResult.SQLRequestError = "Database connection is failed";
        ReportError(SqlResult);
        return null;
    }
    sqlCommand.Connection = sqlConnection;
    sqlCommand.CommandType = CommandType.Text;
    sqlCommand.CommandText = cmdString;
    sqlCommand.Parameters.Add("@facultyName", SqlDbType.Text).Value = FacultyName;
    FacultyAdapter.SelectCommand = sqlCommand;
    intResult = FacultyAdapter.Fill(dsFaculty, "Faculty");
    if (intResult == 0)
    {
        SqlSelectResult.SQLRequestError = "No matched faculty found";
        ReportError(SqlResult);
    }
    sqlConnection.Close();
    sqlCommand.Dispose();
    FacultyAdapter.Dispose();
    return dsFaculty;
}
```

图 9.23 修改后的 Web 方法—GetSQLSelectDataSet。

并且我们不需要在应用程序类中创建多个成员数据来保存这些数据项。最后，当使用 DataSet 时，代码体的大小将大大减少，尤其是对于通过 Web Service 项目查询的大块数据。

为了与我们之前开发的 Web 方法区分开来，我们可以在 Web Service 项目中添加另一个名为 GetSQLSelectDataSet 的新 Web 方法。为此，如果代码页面未打开，请打开它，然后高亮并选择我们第一个 Web 方法 GetSQLSelect 的整个代码体，包括方法标题和代码体。然后将其复制并粘贴到页面底部（必须在 Web 服务类内部）。对这个复制的 Web 方法执行图 9.23 所示的修改，使其成为我们的第三个 Web 方法。修改部分已以粗体突出显示。

让我们更仔细地查看这个修改后的 Web 方法，以了解它的工作原理。

- A. 通过在原始方法名称末尾附加 "DataSet" 来修改 Web 方法的名称。此外，返回对象的名义名称更改为 DataSet，这意味着该 Web 方法将返回一个 DataSet。

- B. 创建了两个新数据对象，FacultyAdapter 和 dsFaculty，这两个对象分别充当 DataAdapter 和 DataSet。还创建了一个局部整数变量 intResult，它将用于保存稍后调用 DataAdapter 的 Fill() 方法以执行数据查询时返回的值。

- C. 将初始化的 Command 对象分配给 DataAdapter 类的 SelectCommand 属性。当调用 Fill() 方法来执行数据查询时，将执行此 Command 对象，具体是为了填充 dsFaculty DataSet 中的 faculty 表。

- D. 执行 DataAdapter 类的 Fill() 方法以填充我们 DataSet 中的 Faculty 表。该方法将返回一个整数值，以指示此调用是否成功，并且此返回值将存储到局部整数变量 intResult 中，以便稍后检查。

- E. 如果返回值为零，则表示从示例数据库的 Faculty 表中未检索到任何行，并且未将任何行填充到我们 DataSet dsFaculty 的 Faculty 表中。因此，此数据查询失败。将向基类中的成员数据发送一条错误消息，并将使用用户定义的 ReportError() 方法报告该错误。

- E. 否则，如果返回值非零，则表示至少有一行已被检索并填充到我们 DataSet 的 Faculty 表中，将执行清理工作以释放此 Web 方法使用的所有对象。通常，此返回值等于从我们数据库的 Faculty 表中成功检索并填充到我们 DataSet 的 Faculty 表中的行数。在我们的应用程序中，此值应等于 1，因为只返回并填充了一条记录。

- G. 最后，填充的 DataSet dsFaculty，即此 DataSet 中填充的 Faculty 表，将返回到 Web Service。

现在我们可以运行项目来测试这个返回的 DataSet 功能。单击“开始调试”按钮运行项目。现在，此 Web Service 有三个可用的 Web 方法，如图 9.24 所示。

从内置 Web 界面窗口中单击第二个方法 GetSQLSelectDataSet，并将教师姓名 Ying Bai 输入到 Value 框中作为我们想要的教师，

![](img/11be9e4dde15044cb2e8250d8afd8922_777_0.png)

图 9.24 三个 Web 方法的内置 Web 界面窗口。

![](img/11be9e4dde15044cb2e8250d8afd8922_778_0.png)

图 9.25 Web 方法—GetSQLSelectDataSet 的运行结果。

然后单击 Invoke 按钮调用此 Web 方法以执行数据查询。将返回以下运行结果，如图 9.25 所示。

由于我们在此应用程序中使用了非类型化的 DataSet，因此创建了一个新的 DataSet，并且与所需教师 Ying Bai 相关的所有六条教师信息均被检索并填充到我们 DataSet 的 Faculty 表中。这些数据也返回到我们的 Web Service 项目，并在内置 Web 界面窗口中显示，如图 9.25 所示。

至此，我们已完成服务器端 Web Service 项目中的所有开发工作。一个包含三个 Web 方法的完整 Web Service 项目 WebServiceSQLSelect 可以在文件夹 DBProjects 中找到（第 9 章位于 ftp://ftp.wiley.com/public/sci_tech_med/practical_database 站点）。

接下来，我们希望开发一些带有精美图形用户界面的专业 Windows 应用程序或 Web 应用程序，以使用或消费我们在前面部分开发的 Web Service 应用程序。这些 Windows 应用程序或 Web 应用程序可以被视为 Web 服务客户端。

## 9.3.10 构建基于 Windows 的 Web 服务客户端以使用 Web 服务

要使用 Web Service，首先需要在我们的 Windows 应用程序或 Web 应用程序中创建一个 Web Service 代理类。然后，我们可以创建 Web Service 代理类的新实例，并执行该 Web Service 类中所需的 Web 方法。创建 Web Service 代理类的过程相当于向我们的 Windows 应用程序或 Web 应用程序添加 Web 引用。

