

```csharp
[WebMethod]
public SqlBase GetSQLCourseDetail(string CourseID)
{
    string cmdString = "dbo.WebSelectCourseSP";
    SqlConnection sqlConnection = new SqlConnection();
    SqlDataReader sqlReader;
    SQLResult.SQLOk = true;
    sqlConnection = SQLConn();
    if (sqlConnection == null)
    {
        SQLResult.SQLError = "Database connection is failed";
        ReportError(SQLResult);
        return null;
    }
    sqlCommand = new SqlCommand(cmdString, sqlConnection);
    sqlCommand.CommandType = CommandType.StoredProcedure;
    sqlCommand.Parameters.Add("@CourseID", SqlDbType.Text).Value = CourseID;
    sqlReader = sqlCommand.ExecuteReader();
    if (sqlReader.HasRows)
    {
        FillCourseDetail(ref SQLResult, sqlReader);
    }
    else
    {
        SQLResult.SQLError = "No matched course found";
        ReportError(SQLResult);
    }
    sqlConnection.Close();
    sqlCommand.Dispose();
    return SQLResult;
}
```

图 9.74 Web 方法 GetSQLCourseDetail 的修改代码。

- Command 对象已使用关联的数据对象和属性（如 Connection 对象、命令文本和命令类型）进行初始化。此外，动态参数 @CourseID 已分配给实际的 CourseID，后者是此方法的输入参数。
- 调用 ExecuteReader() 方法执行此数据查询后，需要检查属性 HasRows 的状态。如果该属性为 true，表示已从 Course 表中检索到至少一行，则将执行用户定义的 FillCourseDetail() 方法，从 DataReader 中提取详细课程信息，并将其分配给返回实例中的关联成员数据。
- 否则，如果该属性为 false，表示未从 Course 表中检索到任何行，则将使用用户定义的 ReportError() 方法显示并报告错误消息。
- 执行清理操作以释放此方法中使用的所有对象。
- 最后，包含详细课程信息的实例将返回给调用过程。

对用户定义的 FillCourseDetail() 方法的唯一修改是将第一个输入参数 `sResult` 的数据类型从 `SQLInsertBase` 更改为 `SQLBase`。

对此 Web 方法的最后修改是修改用户定义的 ReportError() 方法。对此方法执行以下修改：

- 将传递的参数 ErrSource 的数据类型从 SQLInsertBase 更改为 SQLBase。
- 将第一条语句从 `ErrSource.SQLInsertOk = false;` 更改为 `ErrSource.SQLOk = false;`。
- 将第二条语句从 `MessageBox.Show(ErrSource.SQLInsertError);` 更改为 `MessageBox.Show(ErrSource.SQLError);`。

接下来，让我们开发一个新的 Web 方法 SQLDeleteSP 以执行数据删除操作。

### 9.5.2.4 添加新 Web 方法 SQLDeleteSP

如我们在第 7.1.1 节中讨论的，要从关系数据库中删除一条记录，需要遵循以下列出的操作步骤：

- 使用子表中的外键删除与父表相关的记录。
- 删除定义为父表主键的记录。

换句话说，要从父表中删除一条记录，必须先删除所有作为外键并位于不同子表中与该记录相关的记录。在我们的情况中，要使用 course_id 作为主键从 Course 表（父表）中删除一条记录，必须先删除那些使用 course_id 作为外键并位于 StudentCourse 表（子表）中的记录。幸运的是，在我们的示例数据库中，我们只有一个与父表相关的子表。请参阅第 2 章中的第 2.5 节和图 2.5，以了解我们示例数据库中不同数据表之间关系的清晰描述。

从本次讨论可以发现，要从我们的示例数据库中删除一条课程记录，需要执行两个删除查询：第一个查询用于从子表或 StudentCourse 表中删除相关记录，第二个查询用于从父表或 Course 表中删除目标记录。幸运的是，在我们构建示例数据库中数据表之间的关系时，我们已为删除规则设置了级联模式。请参阅第 2 章中的第 2.10.4.5 节，以获取关于此问题的更详细讨论。级联删除模式意味着，如果从父表中删除一条记录，数据库引擎还会自动删除子表中所有相关记录。为了节省时间和空间并提高效率，我们倾向于将此删除查询放入名为 WebDeleteCourseSP() 的存储过程中，我们将在下一节中开发该存储过程。将单个输入参数 course_id 作为主键传递到此存储过程中。目前，我们只是假设已经开发了该存储过程，并将在本 Web 方法中使用它。

打开我们的 Web Service 项目和代码隐藏页 WebServiceSQLUpdateDelete.cs。创建 Web 方法 SQLDeleteSP()，如图 9.75 所示。让我们仔细查看这段代码，了解其工作原理。

- 此 Web 方法的名称为 SQLDeleteSP，返回的数据类型是我们修改后的基类 SQLBase。
- 查询字符串的内容等于我们即将开发的存储过程的名称。关键是，此查询字符串中使用的名称必须与稍后在存储过程中使用的名称完全一致。否则，由于存储过程在项目运行时按其名称标识，可能会遇到运行错误。

```csharp
[WebMethod]
public SqlResult SQLDeleteSP(string CourseID)
{
    string cmdString = "dbo.WebDeleteCourseSP";
    SqlConnection sqlConnection = new SqlConnection();
    SqlCommand cmdSQL = new SqlCommand();
    int intDelete = 0;
    SQLResult.SQLOk = true;
    sqlConnection = SQLConn();
    if (sqlConnection == null)
    {
        SQLResult.SQLError = "Database connection is failed";
        ReportError(SQLResult);
        return null;
    }
    sqlCommand = new SqlCommand(cmdString, sqlConnection);
    sqlCommand.CommandType = CommandType.StoredProcedure;
    sqlCommand.Parameters.Add("@CourseID", SqlDbType.Text).Value = CourseID;
    intDelete = sqlCommand.ExecuteNonQuery();
    if (intDelete == 0)
    {
        SQLResult.SQLError = "Data deleting is failed";
        ReportError(SQLResult);
    }
    sqlConnection.Close();
    sqlConnection.Dispose();
    return SQLResult;
}
```

图 9.75 Web 方法 SQLDeleteSP 的代码。

- 创建了我们修改后的基类 SQLBase 的一个实例 SQLResult。该实例包含此 Web 方法的运行状态，并在方法完成时返回给调用过程。此外，声明了一个局部整数变量 intDelete，该变量用于保存调用 ExecuteNonQuery() 方法后返回的值。
- 首先，我们将此 Web 方法的良好运行状态预设到成员数据 SQLOk，以表明迄今为止我们的 Web 方法运行正常。
- 如果在数据库连接过程中遇到任何错误，错误信息将存储到成员数据 SQLError 中，并使用用户定义的 ReportError() 方法进行报告。
- Command 对象使用包含两个参数（命令字符串和连接对象）的构造函数创建。然后，使用关联的数据对象和属性（如命令类型）初始化 Command 对象。关键是，命令类型属性必须设置为 StoredProcedure 的值，因为此命令稍后将调用存储过程来执行此数据删除操作。
- 此外，动态参数 @CourseID 已分配给实际的 CourseID，后者是此 Web 方法的输入参数。
- 执行 ExecuteNonQuery() 方法以调用我们的存储过程来执行此数据删除操作。此方法返回一个整数值以指示此方法的运行状态，并将返回值分配给局部整数变量 intDelete。

