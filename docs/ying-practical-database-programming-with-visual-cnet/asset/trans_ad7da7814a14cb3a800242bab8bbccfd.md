

```
[WebMethod]
public OracleBase GetOracleCourseDetail(string CourseID)
{
    string cmdString = "WebSelectCourseSP.SelectCourse";
    OracleConnection oraConnection = new OracleConnection();
    oraConnection.ConnectionString = OraDBConStr;
    OracleDataReader oraReader;
    OracleParameter paramCourseID = new OracleParameter();
    OracleParameter paramReturnInfo = new OracleParameter();
    OracleParameter oraParmOk = new OracleParameter();
    oraParmOk.Direction = ParameterDirection.Output;
    oraParmOk.OracleDbType = OracleDbType.Int32;
    oraParmOk.Size = 128;
    if (oraConnection == null)
    {
        OraResult.Error = "Database connection is failed";
        ReportError(OraResult);
        return null;
    }
    paramCourseID.ParameterName = "CourseID";
    paramCourseID.OracleType = OracleType.VarChar;
    paramCourseID.Value = CourseID;
    paramCourseID.Direction = ParameterDirection.Input;
    paramCourseID.OracleDbType = OracleType.Cursor;
    paramCourseID.Info.Direction = ParameterDirection.Output;    //this is very important
    OracleCommand oraCommand = new OracleCommand(cmdString, oraConnection);
    oraCommand.CommandType = CommandType.StoredProcedure;
    oraCommand.Parameters.Add(paramCourseID);
    oraCommand.Parameters.Add(paramReturnInfo);
    oraReader = oraCommand.ExecuteReader();
    if ((oraReader.HasRows == true))
    {
        FillCourseDetail(ref OraResult, oraReader);
    }
    else
    {
        OraResult.OracleError = "No matched course found";
        ReportError(OraResult);
    }
    oraReader.Close();
    oraConnection.Close();
    oraConnection.Dispose();
    return OraResult;
}
```

图 9.145 修改后的 Web 方法 GetOracleCourseDetail。

- B. 修改查询字符串的内容，使其等于我们在第 9.10.7 节中开发的包的名称。将此查询字符串从 dbo.WebSelectCourseSP 更改为 WebSelectCourseSP.SelectCourse。前缀 WebSelectCourseSP 是一个包，SelectCourse 是一个存储过程。

- C. 将此方法中所有数据类的前缀从 Sql 更改为 Oracle，将所有数据对象的前缀从 sql 更改为 ora。同时，将返回实例的名称从 SQLResult 更改为 OraResult，将第一个成员数据从 SQLLOK 更改为 OraOK。

- D. 添加两个 OracleParameter 对象 paramCourseID 和 paramCourseInfo。由于 SQL Server 和 Oracle 数据库之间存在一些差异，我们稍后需要使用不同的方式将参数分配给 Command 对象的 Parameters 集合。

- E. 通过赋予适当的值来初始化两个 `OracleParameter` 对象。关键是，对于第二个参数 `paramCourseInfo`，该参数的数据类型是 `Cursor`，Direction 是 `Output`。这两个值对该参数非常重要，必须完全按我们在此处所示的方式进行赋值。否则，在项目运行时会遇到运行异常。

- G. 添加两条语句，将两个 `OracleParameter` 对象添加到 Command 对象中。

- H. 将传递给 `FillCourseDetail()` 方法的两个参数的名称从 `SQLResult` 更改为 `OracleResult`，从 `sqlReader` 更改为 `oraReader`。

- I. 将返回实例的名称从 `SQLResult` 更改为 `OracleResult`，并将第二个成员数据从 `SQLError` 更改为 `OracleError`。

相关用户自定义 `FillErrorDetail()` 方法的修改很简单。唯一的修改是更改两个传递参数 `rSResult` 和 `sReader` 的数据类型。将第一个参数的数据类型从 `SQLBase` 更改为 `OracleBase`，将第二个参数的数据类型从 `SqlDataReader` 更改为 `OracleDataReader`。

## 9.12.7 修改 Web 方法 SQLDeleteSP

如我们在第 7 章第 7.1.1 节中讨论的，要从关系数据库中删除一条记录，需要遵循下面列出的操作步骤：

- 1. 使用子表中的外键删除与父表相关的记录。
- 2. 删除定义为父表主键的记录。

换句话说，要从父表中删除一条记录，必须首先删除所有作为外键与该记录相关且位于不同子表中的记录。在我们的情况中，要使用 `course_id` 作为主键从 Course 表（父表）中删除一条记录，必须首先删除使用 `course_id` 作为外键从 StudentCourse 表（子表）中的那些记录。幸运的是，在我们的示例数据库中，只有一个与我们的父表相关的子表。请参阅第 2 章第 2.5 节和图 2.5，以了解我们示例数据库中不同数据表之间的清晰关系描述。

从这段讨论可以发现，要从我们的示例数据库中删除一条课程记录，应执行两个删除查询：第一个查询用于删除子表（即 StudentCourse 表）中的相关记录，第二个查询用于删除父表（即 Course 表）中的目标记录。当然，我们可以将这两个查询放入存储过程 `WebDeleteCourseSP()` 中，我们将在下一节开发该存储过程来执行此删除操作。但是，请回顾在第 2 章第 2.11.3.5 节中，我们在 Course 和 StudentCourse 表之间设置了一对多约束关系，并使用 `On Delete Cascade` 模式（参阅图 2.65）。这种模式意味着，如果从 Course（父）表中删除了某个 `course_id`，那么 StudentCourse（子）表中所有 `course_id` 与 Course（父）表中某个 `course_id` 相等的记录都将被删除。借助这种 `On Delete Cascade` 模式，我们可以在该存储过程中使用一条语句仅从 Course（父）表中删除一个 `course_id`，数据库引擎还会自动删除 StudentCourse（子）表中所有相关记录。

```
[WebMethod]
public OracleBase OracleDeleteSP(string CourseID)
{
    string cmdString = "WebDeleteCourseSP";
    OracleConnection oraConnection = new OracleConnection();
    oraConnection = new OracleConnection();
    int intDelete = 0;
    OracleResult OracleOk = true;
    oraConnection = OracleConn();
    if (oraConnection == null)
    {
        OracleResult.OracleError = "Database connection is failed";
        ReportError(OracleResult);
        return null;
    }
    OracleCommand oraCommand = new OracleCommand(cmdString, oraConnection);
    oraCommand.CommandType = CommandType.StoredProcedure;
    oraCommand.Parameters.Add("CourseID", OracleType.VarChar).Value = CourseID;
    intDelete = oraCommand.ExecuteNonQuery();
    if (intDelete == 0)
    {
        OracleResult.OracleError = "Data deleting is failed";
        ReportError(OracleResult);
    }
    oraConnection.Close();
    oraConnection.Dispose();
    return OracleResult;
}
```

图 9.146 修改后的 Web 方法 OracleDeleteSP。

将单个输入参数 course_id 作为主键传递给此存储过程。现在打开此 Web 方法，并对该 Web 方法执行图 9.146 中所示的修改。所有修改部分已以粗体突出显示。让我们仔细查看这段修改后的代码，了解其工作原理。

- A. 将此 Web 方法的名称从 SQLDeleteSP 更改为 OracleDeleteSP，并将返回的数据类型从 SQLBase 更改为 OracleBase。

- B. 查询字符串的内容等于我们将在下一节开发的存储过程 WebDeleteCourseSP 的名称。将存储过程的名称从 dbo.WebDeleteCourseSP 更改为 WebDeleteCourseSP。

- C. 将此方法中所有数据类的前缀从 Sql 更改为 Oracle，将所有数据对象的前缀从 sql 更改为 ora。同时，将返回实例的名称从 SQLResult 更改为 OracleResult，将第一个成员数据从 SQLLOK 更改为 OracleOK。

- D. 将用户自定义方法的名称从 SQLConn 更改为 OracleConn。将第二个成员数据从 SQLERROR 更改为 OracleError。

- E. 修改存储过程输入参数的名称，删除参数名称 CourseID 前面的 @ 符号。同时，将此输入参数的数据类型从 SqlDbType.Text 更改为 OracleType.VarChar。

- E. 将返回实例的名称从 SQLResult 更改为 OracleResult。同时，将第二个成员数据从 SQLError 更改为 OracleError，并将所有数据对象的前缀从 sql 更改为 ora。

