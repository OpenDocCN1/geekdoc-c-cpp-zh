

- M. 最后，我们的基类 SetSQLResult 的实例被返回到调用过程，以指示此 Web 方法的运行结果。

此时，我们已完成此 Web 方法的代码开发和修改。现在可以运行此 Web Service 项目，通过此 Web Service 测试向示例数据库插入新课程信息。但是，在构建和运行此项目之前，我们必须注释掉在先前章节开发的项目 WebServiceSQLSelect 中创建的所有其他 Web 方法，因为我们已修改了一些用户定义的类（例如 SQLSelectBase），这些类仍在本项目的那些 Web 方法中使用。需要注释掉的 Web 方法如下：

- GetSQLSelectSP()
- GetSQLSelectDataSet()

注释掉这些 Web 方法后，现在可以构建并运行此项目以测试数据插入操作。单击“开始调试”按钮运行项目。内置 Web 界面如图 9.44 所示。

单击 Web 方法 SetSQLInsertSP 将其选中，以打开另一个内置 Web 界面来显示输入参数窗口，如图 9.45 所示。

向此 Web 方法输入以下参数：

- FacultyName Ying Bai
- CourseID CSE-556
- Course Advanced Fuzzy Systems
- Schedule M-W-F: 1:00-1:55 PM
- Classroom TC-315
- Credit 3
- Enroll 28

![](img/11be9e4dde15044cb2e8250d8afd8922_804_0.png)

图 9.44 运行内置 Web 界面。

![](img/11be9e4dde15044cb2e8250d8afd8922_805_0.png)

图 9.45 输入参数界面。

单击“调用”按钮运行此 Web 方法以调用存储过程并执行此数据插入。运行结果在内置 Web 界面中显示，如图 9.46 所示。

根据返回的成员数据 SQLInsertOK = true，表明我们的数据插入成功。为确认这一点，首先单击此 Web 界面右上角的“关闭”按钮以终止我们的 Web Service，然后可以使用 SQL Server Management Studio 打开示例数据库 CSE_DEPT 来检查此新插入的课程。

从运行结果可以看出，属性 <Credit> 和 <Enrollment> 的值均为零。这是合理的，因为我们未从 Course 表查询任何数据，也未向它们分配任何返回的课程信息，且任何创建的整型变量的默认值均为零。十个字符串变量属于用于存储 course_id 的字符串数组 CourseID[]。由于本应用程序不需要返回它们，因此为每个变量分配了默认值 true。

接下来，让我们开发第二个 Web 方法 GetSQLInsert()，以检索所选教职员工教授的所有课程，即所有 course_id，以确认我们的数据插入操作。

![](img/11be9e4dde15044cb2e8250d8afd8922_806_0.png)

图 9.46 第一个 Web 方法的运行结果。

## 9.4.3.2 开发第二个 Web 方法 GetSQLInsert

此 Web 方法的功能是根据输入的教职员工姓名，从 Course 表中检索所有 course_id（包括原有课程和新插入的课程）。此 Web 方法将由客户端项目稍后调用或使用，以获取并在客户端项目的列表框控件中显示所有 course_id。

请回顾，在第 5 章第 5.19.2 节中，我们开发了一个联接表查询，以从 Course 表执行数据查询并根据教职员工姓名获取所有 course_id。这样做的原因是 Course 表中没有可用的教职员工姓名列，且每个课程或 course_id 都与 Course 表中的某个 faculty_id 相关联。为了获取与所选教职员工姓名关联的 faculty_id，必须先转到 Faculty 表执行查询以获取它。在这种情况下，联接查询是完成此功能的理想方法。

本节将使用相同的策略来执行此数据查询。打开代码隐藏页面 WebServiceSQLInsert.cs 的代码窗口，并将图 9.47 所示的代码输入到该页面中，以创建我们的新 Web 方法 GetSQLInsert()。

让我们仔细查看此 Web 方法中的代码，以了解其工作原理。

- A. 此 Web 方法的返回数据类型是我们修改后的基类 SQLInsertBase，所有课程信息均存储在该类的不同成员数据中。此 Web 方法的输入参数是所选教职员工姓名。

- B. 此处定义了联接表查询字符串，查询字符串的语法使用的是 ANSI92 标准（这是一个最新标准）。ANSI 89 是一个过时的语法标准，仍可用于此查询字符串定义。但是，

```
[WebMethod]
public SQLInsertBase GetSQLInsert(string Faculty_Name)
{
    string cmdString = "SELECT Course.course_id FROM Course JOIN Faculty " +
    "ON (Course.faculty_id LIKE Faculty.faculty_id) AND (Faculty.faculty_name LIKE @name)";
    SqlConnection sqlConnection = new SqlConnection();
    SqlInsertBase GetSQLResult = new SqlInsertBase();
    SqlCommand cmdSql = new SqlCommand();
    SqlDataReader sqlReader;

    GetSQLResult.SQLInsertOK = true;
    GetSQLResult.SQLInsertError = null;

    try
    {
        GetSQLResult.SQLInsertResult =
        ReportError(GetSQLResult);
        return null;
    }
    cmdSql.Connection = sqlConnection;
    cmdSql.CommandType = CommandType.Text;
    cmdSql.CommandText = cmdString;
    cmdSql.Parameters.Add("@name", SqlDbType.Text).Value = Faculty_Name;
    sqlReader = cmdSql.ExecuteReader();

    if (sqlReader.HasRows == true)
    {
        FillCourseReader(ref GetSQLResult, sqlReader);
    }
    else
    {
        GetSQLResult.SQLInsertError = "No matched course found";
        ReportError(GetSQLResult);
    }

    sqlReader.Close();
    sqlConnection.Close();
    cmdSql.Dispose();
    return GetSQLResult;
}
```

### 图 9.47 我们第二个 Web 方法 GetSQLInsert 的代码。

推荐使用最新标准。有关此主题的更详细讨论，请参阅第 5.19.2.5 节。此查询的输入动态参数的名义名称为 @name。

- C. 此处声明了所有使用的数据对象，例如 Connection、Command 和 DataReader 对象。还会创建一个从我们的基类 SQLInsertBase 实例化的返回对象 GetSQLResult，它将被返回到调用过程以发送回查询的课程信息。

- D. 最初，我们将 Web 方法的运行状态设置为 OK。

- E. 调用用户定义的方法 SQLConn() 以连接到我们的示例数据库。如果此连接发生错误，将向返回对象中的成员数据分配一条警告消息，并执行用户定义的方法 ReportError() 来报告此错误。

- F. Command 对象已使用适当属性（例如 Connection 对象、命令类型和命令文本）进行初始化。

- G. 使用 Add() 方法将实际输入参数类型 FacultyName 分配给动态参数 @name。

```
protected void FillCourseReader(ref SQLInsertBase GetSQLResult, SqlDataReader sqlReader)
{
    int pos = 0;
    while (sqlReader.Read())
    {
        GetSQLResult.CourseID[pos] = Convert.ToString(sqlReader.GetSqlString(0)); //the 1st column is course_id
        pos++;
    }
}
```

### 图 9.48 FillCourseReader 方法的代码。

- H. 调用 ExecuteReader() 方法以触发 DataReader 并执行数据查询。此方法是只读方法，返回的读取结果被分配给 DataReader 对象 sqlReader。
- I. 通过检查 DataReader 的 HasRows 属性，我们可以确定此读取是否成功。如果读取成功（HasRows = true），则会调用用户定义的 FillCourseReader() 方法（其详细代码将在图 9.48 中讨论），以将返回的 course_id 分配给返回对象 GetSQLResult 中的每个关联成员数据。
- J. 否则，如果读取失败，将向返回对象中的成员数据 SQLInsertError 分配一条警告消息，并通过调用用户定义的 ReportError() 方法报告此错误。
- K. 执行清理工作以释放此 Web 方法中使用的所有数据对象。
- L. 包含所有查询 course_id 的返回对象被返回到调用过程。

我们用户定义的 FillCourseReader() 方法的详细代码如图 9.48 所示。

这段代码的功能简单直接，没有技巧。使用 while 循环从 Course 表中不断选取每个列索引为零的 course_id，将其转换为字符串，并将其分配给我们基类 SQLInsertBase 中定义的 CourseID 字符串数组。

现在，让我们通过运行此项目来测试此 Web 方法。构建此项目并单击“开始调试”按钮运行我们的项目。内置 Web 界面如图 9.49 所示。

单击第一个 Web 方法 GetSQLInsert，并在下一个内置 Web 界面的 FacultyName 框中输入教职员工姓名 Ying Bai，如图 9.50 所示。

单击“调用”按钮执行此 Web 方法，此方法的运行结果如图 9.51 所示。可以看到，所选教职员工 Ying Bai 教授的所有课程（即所有 course_id，包括我们新插入的课程 CSE-556）均以 XML 格式列出。

我们的第二个 Web 方法也成功了。单击此页面右上角的“关闭”按钮以终止我们的 Web Service 项目。另外，转到“文件” > “全部保存”以保存我们开发的所有方法。

