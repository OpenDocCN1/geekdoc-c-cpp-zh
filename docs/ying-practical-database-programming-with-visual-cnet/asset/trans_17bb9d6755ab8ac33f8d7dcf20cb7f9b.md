

Oracle 数据库服务器 XE 用作服务器名，用户 ID 是我们示例数据库 CSE_DEPT 的名称，密码由用户在添加新账户以创建新用户数据库时确定。

## 9.12.3 修改命名空间目录

首先，我们需要向 Web Service 项目添加 Oracle 数据提供程序引用。为此，在“解决方案资源管理器”窗口中右键单击我们的新项目图标 WebServiceOracleUpdateDelete，然后从弹出菜单中选择“添加引用”项以打开“添加引用”对话框。沿列表向下浏览，直到找到 System.Data.OracleClient 项，单击选择它，然后单击“确定”按钮将其添加到我们的项目中。

现在双击我们的代码隐藏页 WebServiceOracleUpdateDelete.cs 以打开它。在打开的页面上，将 Oracle 命名空间添加到此页面的命名空间区域中。

```csharp
using System.Data.OracleClient;
```

还要将我们的 Web Service 类的名称（位于访问修饰符 public class 之后）从 WebServiceSQLUpdateDelete 改为 WebServiceOracleUpdateDelete。对该类的构造函数名称执行相同的修改。

接下来，我们将结合上述列出的五个差异，对本 Web Service 项目中开发的四个 Web 方法进行必要的修改。

## 9.12.4 修改 Web 方法 SQLUpdateSP 和相关方法

此修改涉及以下问题：

- 1. 此 Web 方法的名称和返回数据类型类的名称
- 2. 此 Web 方法中使用的查询字符串的内容
- 3. 此 Web 方法中使用的存储过程
- 4. 此 Web 方法中使用的数据组件的名称
- 5. 用户定义的 SQLConn() 和 ReportError() 方法
- 6. 动态参数的名称

让我们按照此顺序逐步执行这些修改。打开 Web 方法 SQLUpdateSP()，并对该方法执行图 9.138 中所示的修改。

让我们仔细看看这些修改，了解它们的工作原理。

- A. 将此 Web 方法重命名为 OracleUpdateSP，并将返回类的名称更改为 OracleBase。
- B. 通过将存储过程的名称从 dbo.WebUpdateCourseSP 更改为 UpdateCourse_SP 来修改查询字符串的内容。前者是 SQL Server 存储过程，后者是将在下一节中开发的 Oracle 存储过程。

```csharp
using System.Data.OracleClient;
[WebService(Namespace = "http://www.ieee.org/9780521172354/")]
[WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
// To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line.
// [System.Web.Script.Services.ScriptService]
public class WebServiceOracleUpdateDelete : System.Web.Services.WebService
{
    public WebServiceOracleUpdateDelete()
    {
    //Uncomment the following line if using designed components
    //InitializeComponent();
    }
    [WebMethod]
    public OracleBase OracleUpdateSP(string FacultyName, string CourseID, string Course, string Schedule,
    string Classroom, int Credit, int Enroll)
    {
    string cmdString = "UPDATE_COURSE_SP";
    OracleConnection oraConnection = new OracleConnection();
    OracleCommand oraCommand = new OracleCommand();
    OracleDataAdapter oraDataAdapter = new OracleDataAdapter();
    int intUpdate = 0;
    OracleResult OracleError = true;
    oraConnection = OracleConn;
    if (oraConnection == null)
    {
    OracleResult.OracleError = "Database connection is failed";
    ReportError(OracleResult);
    return null;
    }
    oraCommand.Connection = oraConnection;
    oraCommand.CommandType = CommandType.StoredProcedure;
    oraCommand.CommandText = cmdString;
    oraCommand.Parameters.Add("FacultyName", OracleType.VarChar).Value = FacultyName;
    oraCommand.Parameters.Add("CourseID", OracleType.VarChar).Value = CourseID;
    oraCommand.Parameters.Add("Course", OracleType.VarChar).Value = Course;
    oraCommand.Parameters.Add("Schedule", OracleType.VarChar).Value = Schedule;
    oraCommand.Parameters.Add("Classroom", OracleType.VarChar).Value = Classroom;
    oraCommand.Parameters.Add("Credit", OracleType.Int32).Value = Credit;
    oraCommand.Parameters.Add("Enroll", OracleType.Int32).Value = Enroll;
    intUpdate = oraCommand.ExecuteNonQuery();
    oraConnection.Close();
    if (intUpdate == 0)
    {
    OracleResult.OracleError = "Data updating is failed";
    ReportError(OracleResult);
    }
    return OracleResult;
    }
}
```

图 9.138 修改后的 Web 方法 OracleUpdateSP。

- C. 将所有数据类的前缀从 Sql 更改为 Oracle，将所有数据对象的前缀从 sql 更改为 ora。还要将返回实例的名称从 SQLResult 更改为 OracleResult。
- D. 将返回实例的名称从 SQLResult 更改为 OracleResult，将成员数据从 SQL0K 更改为 OracleOK。
- E. 将子例程的名称从 SQLConn 更改为 OracleConn。
- F. 将所有数据对象的前缀从 sql 更改为 ora。

- G. 通过删除每个参数名前的 @ 符号来修改存储过程所有七个输入参数的参数名称。还要将前五个输入参数的数据类型从 SqlDbType.Text 更改为 OracleType.VarChar。将最后两个输入参数的数据类型从 SqlDbType.Int 更改为 OracleType.Int32。最后六个参数的前缀 'in' 与存储过程 UpdateCourseSP() 使用的输入参数匹配。
- H. 将所有数据对象的前缀从 sql1 更改为 ora。
- I. 将返回实例的名称从 SQLResult 更改为 OracleResult，并将第二个成员数据从 SQLError 更改为 OracleError。

您修改后的 Web 方法 OracleUpdateSP() 如图 9.138 所示。所有修改部分均已以粗体突出显示。

接下来，让我们对两个相关的用户定义方法 SQLConn() 和 ReportError() 进行修改。

对 SQLConn() 方法执行以下修改：

- A. 将此方法的名称从 SQLConn 更改为 OracleConn，返回类名从 SqlConnection 更改为 OracleConnection。还要将连接字符串从 sql1_conn 更改为 ora_conn。
- B. 将返回连接对象的数据类型更改为 OracleConnection。

对 ReportError() 方法执行以下修改：

- C. 将传递参数的数据类型从 SQLBase 更改为 OracleBase。
- D. 将第一个成员数据的名称从 SQL0K 更改为 OracleOK。
- E. 将第二个成员数据的名称从 SQLError 更改为 OracleError。

您修改后的方法 OracleConn() 和 ReportError() 应与图 9.139 所示一致。所有修改部分均已以粗体突出显示。

接下来，让我们开发存储过程 UpdateCourseSP 以执行课程更新功能。

```csharp
WebServiceOracleUpdateDelete    OracleConn()
A protected OracleConnection OracleConn()
{
    string cmdString = ConfigurationManager.ConnectionStrings["ora_conn"].ConnectionString;
    OracleConnection conn = new OracleConnection();
    cmdString = cmdString;
    conn.Open();
    if (conn.State == System.Data.ConnectionState.Open)
    {
        MessageBox.Show("Database Open is failed");
        conn = null;
    }
    return conn;
}
C protected void ReportError(OracleBase ErrSource)
D {
    ErrSource.OracleOK = false;
    MessageBox.Show(ErrSource.OracleError);
E }
```

图 9.139 修改后的方法 OracleConn 和 ReportError。

### 9.12.4.1 开发存储过程 UpdateCourse_SP

第 5 章第 5.20.3.5 节对在 Oracle 数据库中创建和操作包及存储过程进行了非常详细的讨论。请参阅该节以获取有关创建 Oracle 存储过程的更详细信息。

本节讨论的主题是在数据库中更新和删除数据。因此，这两个数据操作不需要返回数据。我们只需要在 Oracle 数据库中创建存储过程，而不需要创建包，以执行数据更新和删除功能。

如第 5 章第 5.20.3.6 节所讨论，可以使用不同的方法来创建 Oracle 存储过程。在本节中，我们将使用 Oracle Database 10g XE 提供的 Object Browser 页面来创建我们的存储过程。

通过转到“开始\所有程序\Oracle Database 10g Express Edition\转到数据库主页”项打开 Oracle Database 10g XE 主页。通过输入正确的用户名和密码（例如 CSE_DEPT 和 rebak）完成登录过程。单击 Object Browser 并选择 CreateProcedures 项以打开“创建过程”窗口。单击“创建”按钮，并从列表中选择“过程”图标以打开此窗口。

将 UpdateCourse_SP 输入到“过程名称”框中，保持“包含参数”复选框处于选中状态，然后单击“下一步”按钮进入下一页。

下一个窗口用于允许我们输入所有输入参数。对于此存储过程，我们需要执行两个查询。因此，我们有七个输入参数。第一个查询是根据用户输入和选择的教师名称，从 Faculty 表中获取 faculty_id。第二个查询是根据从第一个查询中获得的 faculty_id，更新 Course 表中包含当前课程六项信息的课程记录。七个输入参数是 Faculty_Name、CourseID、CourseTitle、Credit、Classroom、Schedule 和 Enrollment。第一个输入参数 FacultyName 由第一个查询使用，以下六个输入参数由第二个查询使用。

将这些输入参数逐个输入到参数框中。重点是每个输入参数的数据类型必须与 Course 表中使用的每个数据列的数据类型相同。请参阅第 2 章第 2.11.2.3 节，以获取 Course 表中这些数据列使用的数据类型的详细列表。

对于输入/输出参数定义，由于此数据更新查询不需要输出，请为所有七个参数选择 IN。您完成的参数列表应与图 9.140 所示一致。

单击“下一步”按钮进入过程定义页面。将图 9.141 中所示的代码作为过程体输入到这个新过程中，使用所谓的 SQL 过程语言扩展或 PL-SQL 语言。然后单击“下一步”和“完成”按钮以确认创建此过程。您完成的存储过程应与图 9.142 所示一致。

七个输入参数在过程开头列出，并带有关键字 IN 以指示这些参数是过程的输入。中间参数 faculty_id 从 Faculty 表的第一个查询中获得。每个参数的数据类型在关键字 IN 之后指示，它必须与 Course 表中关联数据列的数据类型相同。IS 命令是

