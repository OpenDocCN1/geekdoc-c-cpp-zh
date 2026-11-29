


protected void cmdExit_Click(object sender, EventArgs e)
{
    if (((SqlConnection)Application["sqlConnection"]).State == ConnectionState.Open)
    {
    ((SqlConnection)Application["sqlConnection"]).Close();
    }
    Response.Write("<script>window.close()</script>");
}

图 8.14 退出按钮的 Click 方法代码。

我们已完成 Selection 页面的代码编写。在运行项目测试此页面之前，我们需要对 LogIn 页面中 LogIn 按钮的 Click 方法代码进行一些修改，以便在 LogIn 过程成功时，应用程序能够从 LogIn 页面切换到 Selection 页面。

打开 LogIn 页面和 LogIn 按钮的 Click 方法，替换 if 块内的代码体：

```
Response.Write("<script>alert('Login is successful!')</script>");
```

替换为以下代码：

```
Response.Redirect("Selection.aspx");
```

这样一来，只要登录过程成功，下一页（即 Selection 页面）就会通过执行服务器 Response 对象的 Redirect() 方法来打开。此方法的参数是 Selection 页面的 URL 地址。由于 Selection 页面与 LogIn 页面位于同一应用程序中，因此直接使用页面名称。

现在让我们运行应用程序来测试这两个页面。确保 LogIn 页面是我们应用程序的起始页面。为此，在“解决方案资源管理器”窗口中右键单击 Login.aspx，从弹出菜单中选择“设置为起始页”项。单击“开始调试”按钮运行我们的项目。在用户名和密码框中输入合适的用户名和密码，例如 ybai 和 rebak，然后单击 LogIn 按钮。如果登录过程成功，将显示 Selection 页面，如图 8.15 所示。单击 Exit 按钮关闭我们的应用程序。现在让我们开始开发下一个页面，即 Faculty 页面。

## 8.3.6 创建第三个用户界面—Faculty 页面

在“解决方案资源管理器”窗口中右键单击我们的项目文件夹，从弹出菜单中选择“添加新项”。在打开的对话框中，保持默认模板“Web 窗体”被选中，然后在名称框中输入 Faculty.aspx 作为新页面的名称，并单击“添加”按钮将此新页面添加到我们的项目中。在打开的 Web 窗体中，将表 8.4 所示的控件添加到此页面。

如我们在上一节中所述，在从“工具箱”窗口拖动这些控件并将其放置到页面之前，必须先使用键盘上的空格键或回车键来定位页面上这些控件的位置。您不能像在基于 Windows 的应用程序中那样，将控件随意放置在窗体的任意位置，因为基于 Web 的应用程序有特殊的布局要求。

![](img/11be9e4dde15044cb2e8250d8afd8922_671_0.png)

图 8.15 第二个页面（Selection 页面）的运行状态。

表 8.4 Faculty 窗体的控件

| 类型 | ID | 文本 | TabIndex | 背景色 | 字体 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Label | Label1 | CSE 系 Faculty 页面 | 0 | #EDEDE0 | 粗体 / 大号 |
| Image | PhotoBox | | 22 | | |
| Label | Label2 | 教师姓名 | 1 | | 粗体 / 小号 |
| DropDownList | ComboName | | 2 | | |
| Label | Label3 | 教师 ID | 3 | | 粗体 / 小号 |
| TextBox | txtID | | 4 | | |
| Label | Label4 | 姓名 | 5 | | 粗体 / 小号 |
| TextBox | txtName | | 6 | | |
| Label | Label5 | 职称 | 7 | | 粗体 / 小号 |
| TextBox | txtTitle | | 8 | | |
| Label | Label6 | 办公室 | 9 | | 粗体 / 小号 |
| TextBox | txtOffice | | 10 | | 粗体 / 小号 |
| Label | Label7 | 电话 | 11 | | |
| TextBox | txtPhone | | 12 | | |
| Label | Label8 | 学院 | 13 | | 粗体 / 小号 |
| TextBox | txtCollege | | 14 | | |
| Label | Label9 | 电子邮件 | 15 | | 粗体 / 小号 |
| TextBox | txtEmail | | 16 | | |
| Button | cmdSelect | 选择 | 17 | | 粗体 / 小号 |
| Button | cmdInsert | 插入 | 18 | | 粗体 / 小号 |
| Button | cmdUpdate | 更新 | 19 | | 粗体 / 小号 |
| Button | cmdDelete | 删除 | 20 | | 粗体 / 小号 |
| Button | cmdBack | 返回 | 21 | | 粗体 / 小号 |

需要注意的是，Image 控件在页面窗体上的位置。从“工具箱”窗口拖动一个 Image 控件并将其放置到页面窗口后，应将 ImageAlign 属性设置为 Left。这样一来，我们就可以继续向此 Web 页面添加所有其他控件（如标签和文本框），而不会出现重叠问题。

现在您可以放大此 Image 并将其放置在 Web 页面的左侧。您完成的 Faculty 页面应与图 8.16 所示一致。

![](img/11be9e4dde15044cb2e8250d8afd8922_672_0.png)

图 8.16 完成的 Faculty 页面。

虽然我们在此图页面中添加了五个按钮，但在本节中，我们只处理 Select 和 Back 按钮，即这两个按钮的 Click 方法，因为我们想讨论如何从数据库中检索查询数据并在此 Faculty 页面上显示它们。其他按钮将在后续章节中使用。现在让我们开始开发 Faculty 页面的代码。

## 8.3.7 开发代码以选择所需的教师信息

首先，让我们运行项目以生成配置文件 web.config，以配置我们刚刚添加到 Faculty 页面的所有控件。单击“开始调试”按钮运行项目，并输入合适的用户名和密码以打开 Selection 页面。从此页面选择“教师信息”项目以打开 Faculty 页面。单击此页面右上角的“关闭”按钮以关闭项目。

打开 Faculty 窗体的代码页面，和之前一样，我们先在此页面顶部添加与 SQL 数据提供程序相关的命名空间，以引用 SQL 数据提供程序的所有数据组件：

```
using System.Data.SqlClient;
```

此页面的代码可分为三部分：Page_Load() 方法的代码、Select 按钮 Click 方法的代码以及其他方法的代码。首先，让我们处理 Page_Load() 方法的代码。

### 8.3.7.1 开发 Page_Load 方法的代码

在打开的代码页面中，打开 Page_Load() 方法，并将图 8.17 所示的代码输入此方法。让我们仔细查看这段代码，了解其工作原理。

```
using System.Data.SqlClient;
public partial class Faculty : System.Web.UI.Page {
private TextBox[] FacultyTextBox = new TextBox[7];
protected void Page_Load(object sender, EventArgs e)
{
    if ((!IsPostBack) && (Session["ConnectionState"].State == ConnectionState.Open))
    {
    ((SqlConnection)Application["sqlConnection"]).Open();
    }
    if (!IsPostBack)
    {
        ComboBox1.Items.Add("Ying Bai");
        ComboBox1.Items.Add("Sushil Bhardwaj");
        ComboBox1.Items.Add("Blake Harrison");
        ComboBox1.Items.Add("Steve Johnson");
        ComboBox1.Items.Add("Jenny King");
        ComboBox1.Items.Add("Alice Brown");
        ComboBox1.Items.Add("Cathy Anger");
        ComboBox1.Items.Add("Jeff Henry");
    }
}
```

图 8.17 Page_Load 方法的代码。

- A. 由于我们需要使用该命名空间中位于某些 SQL Server 数据组件，因此已将与 SQL Server 数据提供程序相关的命名空间添加到此命名空间区域。
- B. 首先创建一个字段级文本框数组，因为我们需要此数组来保存六条教师信息，并稍后在六个文本框中显示它们。
- C. 在对数据库执行数据操作之前，我们需要确保已设置有效的数据库连接，以便在我们的项目和数据库之间传输数据。利用应用程序状态（用于保存我们的全局连接对象变量）来执行此检查，并在数据库未连接时连接到我们的数据库。
- D. 随着项目运行，每次用户单击 Select 按钮执行数据查询时，都会向数据库服务器和 Web 服务器（可以是与数据库服务器相同的服务器）发送请求。然后，Web 服务器在收到此请求时（IsPostBack = true）会向客户端回发一个刷新后的 Faculty 页面。每次发生这种情况，Page_Load() 方法都会再次激活，并且重复的八名教师成员会再次附加到组合框控件 ComboName 的末尾。为了避免这种重复，我们需要检查页面的 IsPostBack 属性，并且仅在项目启动时（IsPostBack = false）将八名教师成员添加到组合框控件一次。有关 AutoPostBack 属性的更详细讨论，请参阅第 8.3.8.1 节。

接下来，我们需要开发 Select 按钮 Click 方法的代码，以针对数据库执行数据查询操作。

### 8.3.7.2 开发 Select 按钮方法的代码

此代码的功能是根据用户从组合框控件中选择的教师成员，向数据库发出查询以检索教师信息。

