

```csharp
using System.Data.SqlClient;
......
public partial class Course : System.Web.UI.Page
{
    private TextBox[] CourseTextBox = new TextBox[6];
    protected void Page_Load(object sender, EventArgs e)
    {
        if (!((SqlConnection)Application["sqlConnection"]).State == ConnectionState.Open)
        {
            ((SqlConnection)Application["sqlConnection"]).Open();
        }
        if (!IsPostBack)
        {
            //these items can only be added into the combo box in one time
            ComboName.Items.Add("Ying Bai");
            ComboName.Items.Add("Satish Bhalia");
            ComboName.Items.Add("Black Anderson");
            ComboName.Items.Add("David Cameron");
            ComboName.Items.Add("Jenny King");
            ComboName.Items.Add("Alice Brown");
            ComboName.Items.Add("Debby Angles");
            ComboName.Items.Add("Jeff Henry");
        }
    }
}
```

图 8.25 Page_Load 方法的代码。

## 8.3.9.1 课程页面加载和结束方法的代码

打开 Page_Load() 方法，并将图 8.25 中所示的代码输入到该方法中。

让我们仔细看看这段代码，了解它的工作原理。

- A. 由于我们需要使用该命名空间中存储的一些数据组件来对示例数据库中的 Course 表执行数据操作，因此将 SQL Server 数据提供程序相关的命名空间添加到此页面中。

- B. 这段代码片段与我们为教师窗体（Faculty Form）所做的类似。课程窗体页面中的五个文本框控件用于显示从教师名称组合框中选定的教师相关的详细课程信息。Course 表有七列，虽然我们只需要其中五列，但我们仍将此 TextBox 数组的大小设置为 6。该数组中的每个元素或每个 TextBox 控件的索引从 0 到 5。

- C. 此代码段的功能是：在执行任何数据查询之前，我们需要检查是否有可用的有效数据库连接。由于我们在登录页面中创建了类级别的连接实例并将其存储在应用程序状态中，因此现在需要检查此连接对象，如果我们的应用程序尚未连接到数据库，则将其重新连接到数据库。

- D. 这段代码用于初始化教师名称组合框控件，并使用 Add() 方法将所有教师添加到此组合框控件中，以便用户在项目运行时选择一位教师以获取课程信息。此代码片段存在一个潜在的 bug。如我们在第 8.3.8.1 节中所述，每当用户单击并选择列表框控件中的某个项目时，AutoPostBack 属性将被设置为 true，并且该属性将被发送回服务器，以指示用户对此列表框执行了操作。服务器接收到此属性后，会将刷新后的课程页面重新发送到客户端。因此，当刷新后的课程页面发送回来时，课程页面的 Page_Load() 方法将被触发并再次运行。执行此 Page_Load() 方法的结果是：当课程页面首次显示时，将所有教师的另一份副本附加到已添加到组合框控件 ComboName 中的教师列表末尾。随着从 CourseList 框中单击的教师项目数量增加，所有教师的副本数量也会增加，并在 ComboName 框中显示。为避免这种重复，我们只需在课程页面首次显示时添加所有教师，如果发生任何其他 AutoPostBack 属性，则不执行任何操作。

返回按钮的单击方法代码与教师页面中返回按钮的代码类似。当用户单击此按钮时，课程页面应切换回选择页面。服务器 Response 对象的 Redirect() 方法用于实现此切换回功能。双击课程页面窗口中的返回按钮，并将以下代码输入到此方法中：

```
Response.Redirect("Selection.aspx");
```

让我们继续编写选择按钮的单击方法代码。

## 8.3.9.2 选择按钮单击方法的代码

如我们在本节开头所述，此方法的功能是：当用户从教师名称组合框控件中选择所需的教师并单击选择按钮时，应从数据库中检索所选教师所教授的所有相关 course_id，并在课程页面的列表框控件 ListRows 中显示。

双击课程页面窗口中的选择按钮以打开其单击方法，并将图 8.26 中所示的代码输入到此方法中。

让我们看看这段代码，了解它的工作原理。

![](img/11be9e4dde15044cb2e8250d8afd8922_683_0.png)

图 8.26 选择按钮单击方法的代码。

- A. 连接表查询字符串在此方法开头声明。此处查询了两列。第一列是 course_id，第二列是课程名称。这样做的原因是，当用户从 CourseList 框中单击并选择 course_id 时，我们需要使用 course_id 而不是课程名称作为标识符，从 Course 表中获取每门课程的详细信息。我们在此连接表查询中同时使用 course_id 和课程名称，稍后将使用该 course_id。比较器 LIKE 用于替换查询字符串定义中 ON 子句条件中的原始等号，这是 SQL Server 数据库操作所要求的。有关连接表查询的更详细描述，请参阅第 5 章第 5.19.2.5 节。

- B. 此处创建了一些 SQL 数据对象，例如 Command 和 DataReader。所有这些对象都应以关键字 sql 作为前缀，以指示它们的所有组件都与 SQL Server 数据库相关。

- C. SqlCommand 对象使用连接字符串、命令类型、命令文本和命令参数进行初始化。参数名称必须与查询字符串中定义的动态标识符 @name 相同，该标识符位于 ON 子句中 LIKE 比较器之后。参数值是教师名称组合框的内容，用户在项目稍后运行时应输入该内容。

- D. 执行 Command 类的 ExecuteReader() 方法，以读取所选教师教授的所有课程（course_id），并将其分配给 DataReader 对象。

- E. 如果 DataReader 的 HasRows 属性为 true，这意味着已从数据库中检索到至少一行数据，则将调用 FillCourseReader() 方法将 course_id 填充到 CourseList 框中。

- F. 否则，此连接查询失败，并显示一条警告消息。

- G. 最后执行一些清理操作以释放用于此查询的对象。

现在让我们处理用户定义的 FillCourseReader() 方法的代码，如图 8.27 所示。打开课程 Web 窗体的代码页面，并输入图 8.27 中所示的代码，在 Course 类中创建此方法。

让我们看看这段代码的工作原理。

- A. 创建了一个局部字符串变量 strCourse，该变量可被视为中间变量，用于临时保存从 Course 表查询的数据。

- B. 在 CourseList 框被 course_id 填充之前，先对其进行清理。

![](img/11be9e4dde15044cb2e8250d8afd8922_684_0.png)

图 8.27 FillCourseReader 方法的代码。

- C. 使用 while 循环检索每行的第一列（GetString(0)），其列索引为 0，数据值为 course_id。查询的数据首先分配给中间变量 strCourse，然后使用 Add() 方法将其添加到 CourseList 框中。

现在让我们开始开发列表框控件 CourseList 的 SelectedIndexChanged 事件方法的代码。此方法的功能是：当用户从列表框控件 CourseList 中单击任何 course_id 时，列表框中所选 course_id 相关的详细课程信息（如课程标题、日程、学分、教室和注册人数）将从数据库中检索并显示在课程页面窗体上的五个文本框中。

## 8.3.9.3 列表框控件 SelectedIndexChanged 方法的代码

双击课程 Web 窗体中的列表框控件 CourseList 以打开此事件方法，然后将图 8.28 中所示的代码输入到此方法中。让我们仔细看看这段代码，了解它的工作原理。

- A. 查询字符串是使用六个查询列创建的，例如 course、credit、classroom、schedule、enrollment 和 course_id。查询条件是 course_id，用户在项目运行时通过从 CourseList 框控件中单击有效的 course_id 来选择它。

- B. 创建了两个 SQL 数据对象，这些对象用于在数据库和我们的项目之间执行数据操作。所有这些对象都应以关键字 sql 作为前缀，因为在本项目中我们使用了 SQL Server 数据提供程序。

- C. SQL 命令对象使用连接对象、命令类型、命令文本和命令参数进行初始化。参数名称必须与查询字符串中定义的动态标识符 @courseid 相同，该标识符位于 WHERE 子句中 LIKE 比较器之后。参数值是用户从 CourseList 框控件中选择的 course_id。

```
protected void CourseList_SelectedIndexChanged(object sender, EventArgs e)
{
    string cmdString = "SELECT course, credit, classroom, schedule, enrollment, course_id FROM Course ";
    cmdString += "WHERE course_id LIKE @courseid";
    SqlCommand sqlCommand = new SqlCommand();
    SqlDataReader sqlDataReader;
    sqlCommand.Connection = new SqlConnection("sqlConnection");
    sqlCommand.CommandType = CommandType.Text;
    sqlCommand.CommandText = cmdString;
    sqlCommand.Parameters.Add("@courseid", SqlDbType.Char).Value = CourseList.SelectedItem;
    sqlDataReader = sqlCommand.ExecuteReader();
    if (sqlDataReader.HasRows == true)
    {
        FillCourseReaderTextBox(sqlDataReader);
    }
    else
    {
        Response.Write("<script>alert('No matched course information found!')</script>");
    }
    sqlDataReader.Close();
    sqlCommand.Dispose();
}
```

图 8.28 SelectedIndexChanged 事件方法的代码。

