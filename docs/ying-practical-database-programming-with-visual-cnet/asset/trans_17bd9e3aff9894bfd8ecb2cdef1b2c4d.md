

此命名空间。执行以下操作，将此 Oracle 客户端引用添加到我们的项目中：

- 1. 打开“解决方案资源管理器”窗口。
- 2. 右键单击我们的项目 OracleInsertRTObject，从弹出菜单中选择“添加引用”项，打开“添加引用”对话框。
- 3. 向下浏览列表，直到找到 System.Data.OracleClient 项，选中它，然后单击“确定”按钮，将此引用添加到我们的项目中。

要确认此添加操作，请从“解决方案资源管理器”窗口单击“显示所有文件”按钮，然后展开“引用”项，即可找到我们刚刚添加到项目中的此引用。

现在，让我们通过从“解决方案资源管理器”窗口单击“查看代码”按钮，打开 Login 窗体的代码窗口。在打开的代码窗口中，将光标移至位于窗口顶部的命名空间区域，并向此窗体添加一个 Oracle 命名空间：

```
using System.Data.OracleClient;
```

这样一来，我们就在 LogIn 窗体窗口中完成了 Oracle 命名空间的添加。对以下三个窗体进行相同的添加操作：

- Faculty Form
- Course Form
- Insert Faculty Form

现在让我们修改此项目中所有窗体窗口的项目命名空间。

## 6.8.2 修改项目命名空间

本部分需要执行的修改是更改以下所有文件的项目命名空间：

- 1. 窗体窗口对象文件
- 2. 窗体窗口设计器对象文件
- 3. 项目主入口文件

打开以下窗体窗口对象文件，并将命名空间从 SQLInsertRTObject 更改为 OracleInsertRTObject：

- LoginForm.cs
- Selection.cs
- Faculty Form.cs
- Course Form.cs
- Insert Faculty Form.cs

打开与上述列出的窗体窗口对象文件相关的所有窗体窗口设计器文件，并将命名空间从 SQLInsertRTObject 更改为 OracleInsertRTObject。这些文件包含：

- LogIn Form.Designer.cs
- Selection.Designer.cs
- Faculty Form.Designer.cs
- Course Form.Designer.cs
- Insert Faculty Form.Designer.cs

打开项目主入口文件 Program.cs，并将命名空间从 SQLInsertRTOObject 更改为 OracleInsertRTOObject。在本部分中，我们将使用“插入教师窗体”作为示例，说明如何将新教师记录插入到 Oracle Database 10g Express Edition (XE) 的 Faculty 表中。

现在让我们修改此项目中使用的连接字符串，以使其与 Oracle 数据库查询匹配。

## 6.8.3 修改数据库连接字符串

数据库连接字符串用于根据关联数据库的正确语法和格式连接到所需数据库。要进行此修改，首先我们需要打开 LogIn 窗体的构造函数，因为连接字符串定义在其中。

打开 LogIn 窗体的构造函数，更改连接字符串的名称和内容，如图 6.66 所示。

让我们仔细查看这些修改，以了解它们的工作原理。

- A. 将位于 System.Data 命名空间下的 OracleClient 命名空间添加到此代码窗口中，因为我们稍后需要使用与 Oracle 数据提供程序相关的数据组件，以便针对 Oracle 数据库执行数据插入操作。
- B. 将字段级 Connection 对象的类型更改为 OracleConnection，对象名称更改为 oraConnection。此对象的访问模式为 Public，因为我们稍后需要在所有窗体中使用此连接对象来执行数据插入操作。
- C. 连接字符串已根据 Oracle 的数据库连接要求以及第 5.19.1 节中列出的过程进行了修改。连接字符串指示详细的连接信息，包括数据提供程序的名称、数据库的位置和名称，以及用于访问数据库的用户名和密码。在此示例中，我们的数据库未使用用户名和密码，因此这两项未包含在此连接字符串中。如果您的数据库确实使用了它们，可以添加这两条信息。数据源为 XE，它是您应用程序的数据库别名。用户 ID 是我们的示例数据库名称 CSE_DEPT，密码是在您下载 Oracle Database 10g XE 时创建的密码。请参阅第 5.20.2 节以获取此连接字符串的详细描述。可以使用加法运算符 (+) 将多个子字符串连接起来，以形成 Oracle 数据库的完整连接字符串。
- D. 通过使用关键字 new，我们使用在步骤 C 中刚刚构建的连接字符串，创建 Connection 类 oraConnection 的新实例。
- E. 此处使用 try...catch 块来尝试捕获在打开我们的项目与 Oracle 数据库文件之间的连接时可能发生的任何错误，并且进一步将我们的项目连接到我们选择的数据库。使用这种策略的优点是避免不必要的系统调试过程，并简化此调试过程。

```
using System.Data.OracleClient;
namespace OracleInsertRTOObject
{
    public partial class LogInForm : Form
    {
        public OracleConnection oraConnection;
        public LogInForm()
        {
            InitializeComponent();
            string oraString = "User ID = CSE_DEPT;" +
            "Password = rebak7";
            oraConnection = new OracleConnection(oraString);
            try
            {
                oraConnection.Open();
            }
            catch (OracleException e)
            {
                MessageBox.Show("Oracle Error");
                MessageBox.Show("Error Code = " + e.ErrorCode);
                MessageBox.Show("Error Message = " + e.Message);
            }
            catch (InvalidOperationException e)
            {
                MessageBox.Show("Invalid Connection Message = " + e.Message);
            }
            if (oraConnection.State != ConnectionState.Open)
            {
                MessageBox.Show("Database connection is Failed");
                Application.Exit();
            }
        }
    }
}
```

图 6.66 LogIn 窗体中连接字符串的修改。

- F. 如果与 Oracle 连接相关的错误发生，将显示一系列 OracleException 错误消息。
- G. 如果遇到无效操作错误，也将显示 InvalidOperationException 错误消息。
- H. 此步骤用于确认我们的数据库连接是否成功。如果不成功，将显示错误消息并退出项目。

转到“文件” > “全部保存”以保存这些修改。接下来，让我们继续修改 LogIn 窗体中的登录查询字符串。

## 6.8.4 修改 LogIn 查询字符串

在此应用程序中，此窗体使用了两个 LogIn 按钮，因为采用了两种不同的登录方法。为了节省时间和空间，我们只修改一种方法：TableAdapter 方法。通过从 LogIn 窗体窗口双击 TabLogIn 按钮打开其 Click 方法，并对此方法执行图 6.67 所示的修改。

```
private void cmdTabLogin_Click(object sender, EventArgs e)
{
    string cmdString = "SELECT user_name, pass_word, faculty_id, student_id FROM LogIn ";
    cmdString += "WHERE (user_name = :name ) AND (pass_word = :word)";
    OracleDataAdapter LoginDataAdapter = new OracleDataAdapter();
    DataTable dataTable = new DataTable();
    OracleCommand oraCommand = new OracleCommand(cmdString);
    SelectionForm selfForm = new SelectionForm();
    oraCommand.Connection = oraConnection;
    oraCommand.CommandType = CommandType.Text;
    oraCommand.CommandText = cmdString;
    oraCommand.Parameters.Add("@name", OracleType.VarChar).Value = txtUserName.Text;
    oraCommand.Parameters.Add("@word", OracleType.Char, 8).Value = txtPassWord.Text;
    LoginDataAdapter.SelectCommand = oraCommand;
    LoginDataAdapter.Fill(dataTable);
    if (oraDataTable.Rows.Count > 0)
    {
        //MessageBox.Show("Login is successful");
        selfForm.Show();
        this.Hide();
    }
    else
    {
        MessageBox.Show("No matched username/password found!");
        oraCommand.Dispose();
        LoginDataAdapter.Dispose();
    }
}
```

图 6.67 LogIn 窗体中登录查询字符串的修改。

让我们看看这些修改，以了解它们的工作原理。

- A. 此查询字符串的大部分内容用于 Oracle 数据库，唯一的修改是 WHERE 子句中使用的 LIKE 符号。将这两个 LIKE 符号分别更改为两个参数 name 和 word 前面的赋值运算符 (=)。这是 Oracle 数据库使用的语法。
- B. 从步骤 B 开始，将此方法中使用的所有 Oracle 类的前缀从 Sql 更改为 Oracle。所有修改均已以粗体突出显示。
- C. 从步骤 C 开始，将此方法中使用的所有 Oracle 对象的前缀从 sql 更改为 ora。所有修改均已以粗体突出显示。
- D. 修改 Add() 方法中的第一个名义参数 @name 和 @word，删除这两个参数前面的 @ 符号，因为这是 Oracle 数据库的查询语法。同时将这两个参数的名义数据类型从 SqlDbType 更改为 OracleType。

您可以对 ReadLogIn 和取消按钮方法中的代码执行类似的修改。

现在让我们转到“教师窗体”以修改教师表查询字符串。

## 6.8.5 修改教师查询字符串

首先，请确保包含所有与 Oracle 数据库相关的数据组件的命名空间 System.Data.OracleClient 已添加到命名空间中

