

![](img/11be9e4dde15044cb2e8250d8afd8922_905_0.png)

图 9.140 完成的参数列表。

```sql
SELECT faculty_id INTO FacultyID FROM Faculty
WHERE faculty_name = FacultyName;
UPDATE Course SET course=inCourse, credit=inCredit, classroom=inClassroom,
schedule=inSchedule, enrollment=inEnrollment, faculty_id=FacultyID
WHERE course_id=inCourseID;
```

图 9.141 存储过程主体。

附加在过程标题之后，以指示中间查询结果 faculty_id 将由稍后声明的局部变量 facultyID 保存。

此过程包含两个查询。第一个查询用于根据输入参数 FacultyName 从 Faculty 表中获取 faculty_id，第二个查询用于根据 Course 表中的六个输入参数更新课程记录。每个 PL-SQL 语句后必须加上分号。

一个重要的问题是，您需要创建一个局部变量 FacultyID，并将其附加在 IS 命令之后，如图 9.142 中第 9 行所示，该代码行已用阴影突出显示。单击 Edit 按钮以添加该局部变量及其数据类型 VARCHAR2(10)。此局部变量用于保存第一个查询执行返回的 faculty_id。

在 UPDATE 命令中排列输入参数或参数时，另一个重要问题是，这些参数或参数的顺序必须与关联数据表中的列顺序完全一致。例如，在 Course 表中，数据列的顺序为 course_id、course、credit、classroom、schedule、enrollment 和 faculty_id。因此，输入参数的顺序

![](img/11be9e4dde15044cb2e8250d8afd8922_906_0.png)

图 9.142 完成的存储过程。

放置在 UPDATE 参数列表中的参数必须与上述显示的数据列顺序完全一致。

为确保该过程正常工作，我们需要先对其进行编译。单击 Compile 按钮来编译并检查我们的过程。如果我们的过程是一个无错误的存储过程，应显示成功编译消息。单击 Close 按钮关闭 Oracle Database 10g Express Edition。

## 9.12.5 修改 Web 方法 GetSQLCourse 和相关方法

此 Web 方法的功能是根据输入的教师名称，从 Course 表中检索所有 course_id（包括原有的和新插入的 course_id）。此 Web 方法将由客户端项目稍后调用或使用，以获取并在客户端项目的列表框控件中显示所有 course_id。

回顾在第 5 章第 5.19.2.5 节中，我们开发了一个联合表查询，以根据教师名称从 Course 表中执行数据查询并获取所有 course_id。这样做的原因是 Course 表中没有可用的教师名称列，并且每个课程或 course_id 都与 Course 表中的某个 faculty_id 相关联。为了获取与所选教师名称关联的 faculty_id，必须先转到 Faculty 表执行查询以获取它。在这种情况下，连接查询是完成此功能的理想方法。

打开此 Web 方法，并按照图 9.143 所示对此方法执行以下修改。所有修改部分均已以粗体突出显示。

```
[WebMethod]
Public OracleBase GetOracleCourse(String FacultyName) As String
    String mStrng = "SELECT Course.course_id FROM Course, Faculty " +
    "WHERE (Course.faculty_id = Faculty.faculty_id) AND (Faculty.faculty_name = :fname)";
    OracleConnection oraConnection = new OracleConnection();
    OracleBase oraResult = new OracleBase();
    OracleCommand oraCommand = new OracleCommand();
    OracleDataReader oraReader;
    OracleError oraError = true;
    oraConnection.Open();
    if (oraConnection == null)
    {
        oraResult.OracleError = "Database connection is failed";
        ReportError(oraResult);
        return null;
    }
    oraCommand.Connection = oraConnection;
    oraCommand.CommandType = CommandType.Text;
    oraCommand.CommandText = mStrng;
    oraCommand.Parameters.Add(":fname", OracleType.VarChar).Value = FacultyName;
    if (oraReader.HasRows == true)
    {
        FillCourseReader(ref oraResult, oraReader);
    }
    else
    {
        oraResult.OracleError = "No matched course found";
        ReportError(oraResult);
    }
    oraConnection.Close();
    oraCommand.Dispose();
    return oraResult;
}
```

图 9.143 修改后的 Web 方法 GetOracleCourse。

让我们仔细看看这些修改，了解它们的工作原理。

- A. 将此 Web 方法的名称从 GetSQLCourse 更改为 GetOracleCourse。同时将返回实例的名称从 SQLBase 更改为 OracleBase。
- B. 修改查询字符串以使其符合 ANSI SQL 标准。回顾在第 5 章第 5.19.2.5 节中，我们为 SQL Server 数据库使用 ANSI 92 标准开发了一个联合表查询字符串。由于 ANSI 89 标准仍在 Oracle 数据库中使用，我们需要使用该标准修改此联合表查询字符串。
- C. 将此方法中使用的所有数据类的前缀从 Sql 更改为 Oracle，将所有数据对象的前缀从 sql 更改为 ora。同时将返回实例的名称从 SQLResult 更改为 OraResult。将第一个成员数据从 SQL0K 更改为 OraOK。
- D. 将用户定义方法的名称从 SQLConn 更改为 OraConn。将第二个成员数据从 SQLError 更改为 OracleError。
- E. 将所有数据对象的前缀从 sql 更改为 ora。将第二个成员数据从 SQLError 更改为 OracleError。
- F. 修改传递给存储过程的输入参数的标称名称，删除标称名称 fname 前的 @ 符号。同时将此输入参数的数据类型从 SqlDbType.Text 更改为 OracleType.VarChar。

```
protected void FillCourseReader(ref OracleBase oraResult, OracleDataReader oraReader)
{
    int pos = 0;
    while (oraReader.Read())
    {
        oraResult.Course[pos] = Convert.ToString(oraReader.GetOracleString(0)); //the 1st column is course_id
        pos++;
    }
}
```

图 9.144 修改后的方法 FillCourseReader。

- G. 将传递给方法 FillCourseReader() 的两个参数的名称从 SQLResult 更改为 OracleResult，从 sqlReader 更改为 oraReader。
- H. 将返回实例的名称从 SQLResult 更改为 OracleResult，将第二个成员数据从 SQLError 更改为 OracleError，并将所有数据对象的前缀从 sql 更改为 ora。

相关用户定义方法 FillCourseReader() 的修改相对简单。对此方法执行以下修改：

- A. 修改两个传递参数的数据类型，将第一个参数的数据类型从 SQLBase 更改为 OracleBase，将第二个参数的数据类型从 SqlDataReader 更改为 OracleDataReader。
- B. 将方法从 GetSQLString(0) 更改为 GetOracleString(0)。

您修改后的用户定义 FillCourseReader() 方法应与图 9.144 所示一致。所有修改后的用户定义方法均已以粗体突出显示。接下来让我们修改另一个 Web 方法 GetSQLCourseDetail()。

## 9.12.6 修改 Web 方法 GetSQLCourseDetail 和相关方法

此 Web 方法的功能是检索所选 course_id 的详细信息（该 course_id 作为输入参数传递给此方法），并将检索到的信息存储到将返回给调用过程的实例中。

对此方法需要执行以下三项修改：

- 1. 修改此 Web 方法的代码。
- 2. 修改相关用户定义方法 FillCourseDetail()。
- 3. 修改查询字符串的内容，使其等于我们在第 9.10.7 节中开发的 Oracle 包 WebSelectCourseSP 的名称。

打开此 Web 方法，并按照图 9.145 所示对此 Web 方法执行修改。

让我们仔细看看这些修改，了解它们的工作原理。

- A. 将此 Web 方法的名称从 GetSQLCourseDetail 更改为 GetOracleCourseDetail。同时将返回基类的名称从 SQLBase 更改为 OracleBase。

