

打开“添加引用”对话框。沿列表向下浏览，直到找到项 System.Data.OracleClient，单击选择它，然后单击“确定”按钮将其添加到我们的项目中。

现在双击我们的代码隐藏页 WebServiceOracleSelect.cs 将其打开。在打开的页面中，在此页面顶部再添加一行命名空间：

```
using System.Data.OracleClient;
```

还要更改我们 Web 服务类的名称，该类位于访问修饰符 public class 之后，以及此类的构造函数，从 WebServiceSQLSelect 更改为 WebServiceOracleSelect。

接下来，我们将结合上述列出的五个差异，对三个 Web 方法进行必要的修改。

## 9.8.4 修改 Web 方法 GetSQLSelect 及相关方法

此修改涉及以下问题：

- 1. 此 Web 方法的名称和返回的数据类型类的名称
- 2. 此 Web 方法中使用的查询字符串
- 3. 此 Web 方法中使用的数据组件的名称
- 4. 用户定义的 SQLConn() 和 ReportError() 方法
- 5. 动态参数的名称

让我们按照此顺序逐步执行这些修改。

打开 Web 方法 GetSQLSelect()，并对此方法执行图 9.104 所示的修改。

- A. 将此 Web 方法重命名为 GetOracleSelect，并将返回的类名重命名为 OracleSelectResult。
- B. 将所有数据类的前缀从 Sql 更改为 Oracle，并将所有数据对象的前缀从 sql 更改为 ora。
- C. 修改查询字符串，将动态参数 facultyName 之前的 LIKE @ 符号替换为 = 符号，该符号是 Oracle 数据库中使用的赋值运算符。
- D. 将返回的实例名从 SQLResult 更改为 OracleResult，并将成员数据从 SQLRequestOK 更改为 OracleRequestOK。
- E. 将用户定义的方法名从 SQLConn() 更改为 OracleConn()。
- F. 将所有数据对象的前缀从 sql 更改为 ora。
- G. 修改动态参数的标称名称，删除标称名称 facultyName 之前的 @ 符号。同时将其数据类型从 SqlDbType.Text 更改为 OracleType.VarChar。
- H. 将返回的实例名从 SQLResult 更改为 OracleResult，并将所有数据对象的前缀从 sql 更改为 ora。

您修改后的 Web 方法 GetOracleSelect() 应与图 9.104 所示一致。所有修改部分均已以粗体突出显示。

```
[WebMethod]
public OracleSelectResult GetOracleSelect(string FacultyName)
{
    OracleConnection oraConnection = new OracleConnection();
    OracleSelectResult OracleResult = new OracleSelectResult();
    OracleDataReader oraReader = null;
    OracleDataAdapter oraAdapter = null;
    OracleCommand oraCommand = null;
    string cmdString = "SELECT faculty_id, office, phone, college, title, email FROM Faculty " +
    "WHERE faculty_name = :facultyName";
    OracleResult.OracleRequestOK = true;
    oraConnection = OracleConn();
    if (oraConnection == null)
    {
        OracleResult.OracleResultError = "Database connection is failed";
        ReportError(OracleResult);
        return null;
    }
    oraCommand.Connection = oraConnection;
    oraCommand.CommandType = CommandType.Text;
    oraCommand.CommandText = cmdString;
    oraCommand.Parameters.Add("FacultyName", OracleType.VarChar).Value = FacultyName;
    oraReader = oraCommand.ExecuteReader();
    if (oraReader.Read())
    {
        FillFacultyReader(oraReader, OracleResult);
    }
    else
    {
        OracleResult.OracleResultError = "No matched faculty found";
        ReportError(OracleResult);
    }
    oraConnection.Close();
    oraCommand.Close();
    oraCommand.Dispose();
    return OracleResult;
}
```

图 9.104 修改后的 Web 方法 GetOracleSelect。

接下来让我们修改三个用户定义的方法：SQLConn()、FillFacultyReader() 和 ReportError()，它们与 GetOracleSelect() 方法相关。打开这些方法，并执行图 9.105 所示的修改。让我们仔细看看这些修改，了解它们的工作原理：

- A. 将此方法的名称从 SQLConn() 更改为 OracleConn()，并将返回的类名从 SqlConnection 更改为 OracleConnection。同时将连接字符串从 sql_conn 更改为 ora_conn。
- B. 将返回的连接对象的数据类型更改为 OracleConnection。
- C. 将第一个传递参数的数据类型从 SqlSelectResult 更改为 OracleSelectResult。同时将第二个传递参数的数据类型从 SqlDataReader 更改为 OracleDataReader。
- D. 将传递参数的数据类型从 SqlSelectResult 更改为 OracleSelectResult。
- E. 将第一个成员数据的名称从 SQLRequestOK 更改为 OracleRequestOK。
- F. 将第二个成员数据的名称从 SQLRequestError 更改为 OracleRequestError。

```
protected OracleConnection OracleConn()
{
    string cmdString = ConfigurationManager.ConnectionStrings["ora_conn"].ConnectionString;
    OracleConnection conn = new OracleConnection();
    conn.ConnectionString = cmdString;
    conn.Open();
    if (conn.State == System.Data.ConnectionState.Open)
    {
        MessageBox.Show("Database Open is failed");
    }
    conn = null;
    return conn;
}
protected void FillFacultyReader(ref OracleSelectResult sResult, OracleDataReader sReader)
{
    if (sReader.Read() == true)
    {
        sResult.FacultyID = Convert.ToString(sReader["faculty_id"]);
        sResult.FacultyOffice = Convert.ToString(sReader["office"]);
        sResult.FacultyPhone = Convert.ToString(sReader["phone"]);
        sResult.FacultyCollege = Convert.ToString(sReader["college"]);
        sResult.FacultyTitle = Convert.ToString(sReader["title"]);
        sResult.FacultyEmail = Convert.ToString(sReader["email"]);
    }
}
protected void ReportError(OracleSelectResult ErrSource)
{
    ErrSource.OracleRequestOK = false;
    MessageBox.Show(ErrSource.OracleRequestError);
}
```

图 9.105 修改后的方法 OracleConn、FillFacultyReader 和 ReportError。

您修改后的方法 OracleConn()、FillFacultyReader() 和 ReportError() 应与图 9.105 所示一致。所有修改部分均已以粗体突出显示。

## 9.8.5 修改后的 Web 方法 GetSQLSelectSP 及相关方法

执行此 Web 方法时，将调用存储过程 WebSelectFacultySP 以针对我们的示例数据库执行教职员工数据查询。对此 Web 方法的修改包括以下两部分：

- 1. 对存储过程的修改，因为 SQL Server 中存储过程的原型与 Oracle 数据库中存储过程的原型不同
- 2. 对此 Web 方法中代码的修改

现在让我们先对存储过程进行修改。

### 9.8.5.1 对存储过程 WebSelectFacultySP 的修改

基本上，对此存储过程的修改是在 Oracle 数据库环境中开发一个类似的过程。众所周知，要在 Oracle 数据库中开发返回数据的存储过程，必须在 Oracle 数据库中构建一个 Package，因为在 Oracle 数据库中开发的存储过程不会返回任何数据。有关在 Oracle 数据库中构建和开发 Package 的更多详细信息，请参阅第 5 章中的第 5.20.3.7 节。

可以使用多种不同的方法在 Oracle 数据库中构建 Package。在本节中，我们要使用 Oracle Database 10g Express Edition (XE) 中的 Object Browser 页面来构建此 Package。

通过依次选择“开始|所有程序|Oracle Database 10g Express Edition|转到数据库主页”，打开 Oracle Database 10g XE 主页，输入正确的用户名 CSE DEPT 和密码 reback 以完成登录过程。然后单击 Object Browser，选择 CreatePackage 项以打开“创建 Package”窗口，如图 9.106 所示。

每个 Package 包含两部分：定义或规范部分和主体部分。首先，让我们通过选中“Specification”单选按钮并单击“下一步”按钮来创建规范部分，以打开“名称”页面，如图 9.107 所示。

![](img/11be9e4dde15044cb2e8250d8afd8922_871_0.png)

图 9.106 已打开的“创建 Package”窗口。

![](img/11be9e4dde15044cb2e8250d8afd8922_871_1.png)

图 9.107 Package 窗口的“名称”页面。

