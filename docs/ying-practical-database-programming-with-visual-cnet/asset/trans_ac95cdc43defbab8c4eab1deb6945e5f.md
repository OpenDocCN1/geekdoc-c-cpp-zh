

![](img/11be9e4dde15044cb2e8250d8afd8922_823_0.png)

你为 Page_Load() 方法编写的最终代码应与图 9.62 所示一致。新添加的代码已以粗体突出显示。下一步是开发 Insert 按钮的 Click 方法的代码。

### 9.4.5.3.2 开发 Insert 按钮的 Click 方法的代码

这段代码的功能是：当单击此 Insert 按钮时，将 Web 页面中六个文本框存储的新课程记录插入数据库。此代码基本上与我们在上一节开发的基于 Windows 的客户端项目中相同方法的代码相同。因此，我们可以从该方法复制代码，并将其粘贴到当前方法中，只需少量修改。

从随书 FTP 站点的 DBProjects/Chapter 9 文件夹中打开我们的基于 Windows 的客户端项目 WinClientSQLInsert（参见第 1 章），浏览到 Insert 按钮的 Click 方法。然后从该方法复制所有代码，并将其粘贴到当前基于 Web 的客户端项目中 Insert 按钮的 Click 方法。

对此方法的唯一修改是添加一个字符串变量 errMsg，用于存储调用不同 Web 方法时返回的错误信息。此外，所有消息框函数 MessageBox() 应替换为服务器类 Response 对象的 Write() 方法，因为 MessageBox() 方法只能用于基于 Windows 的应用程序。

你为 Insert 按钮的 Click 方法编写的最终代码应与图 9.63 所示一致。修改部分已以粗体突出显示。

```
public partial class Course : System.Web.UI.Page
{
    private bool dsFlag = false;
    private DataSet wsDataSet = new DataSet();
    WS_QLSInsert.SQLInsertBase wsSQLResult = new WS_QLSInsert.SQLInsertBase();

    protected void Page_Load(object sender, EventArgs e)
    {
        if (!IsPostBack)
        {   //These items can only be added into the combo box in one time
            ComboName.Items.Add("Ying Bai");
            ComboName.Items.Add("Salah Baig");
            ComboName.Items.Add("Black Anderson");
            ComboName.Items.Add("Steve Johnson");
            ComboName.Items.Add("Jenny King");
            ComboName.Items.Add("Alice Brown");
            ComboName.Items.Add("David Smith");
            ComboName.Items.Add("Jeff Henry");
            ComboMethod.Items.Add("Stored Procedure Method");
            ComboMethod.Items.Add("DataSet Method");
        }
    }
}
```

图 9.62 修改后的 Page_Load 方法。

```
protected void cmdInsert_Click(object sender, EventArgs e)
{
    WS_QLSInsert.WebServiceSQLInsert wsSQLInsert = new WS_QLSInsert.WebServiceSQLInsert();
    string errMsg;
    if (ComboMethod.Text == "Stored Procedure Method")
    {
        try
        {
            wsSQLResult = wsSQLInsert.SetSQLInsertSP(ComboName.Text, txtCourseID.Text,
                txtCourseName.Text, txtSchedule.Text, txtClassRoom.Text,
                Convert.ToInt32(txtCredits.Text), Convert.ToInt32(txtEnroll.Text));
        } catch (Exception err) { errMsg = "Web service is wrong. " + err.Message;
            Response.Write("<script>alert('" + errMsg + "')</script>"); }
        if (wsSQLResult.SQLInsertOK == false)
            Response.Write("<script>alert('" + wsSQLResult.SQLInsertError + "')</script>");
        else
        {
            dsFlag = true;    //indicate the DataSet insert is performed
            Application["dsFlag"] = dsFlag;  //reserve this flag as a global flag
            try
            {
                wsDataSet = wsSQLInsert.SQLInsertDataSet(ComboName.Text, txtCourseID.Text,
                    txtCourseName.Text, txtSchedule.Text, txtClassRoom.Text,
                    Convert.ToInt32(txtCredits.Text), Convert.ToInt32(txtEnroll.Text));
            } catch (Exception err) { errMsg = "Web service is wrong. " + err.Message;
                Response.Write("<script>alert('" + errMsg + "')</script>"); }
            Application["wsDataSet"] = wsDataSet;   //reserve the global DataSet
            cmdInsert.Enabled = false;
        }
    }
}
```

图 9.63 Insert 按钮 Click 方法的代码。

让我们快速回顾这段代码，了解其工作原理。

- A. 创建一个字符串变量 errMsg，该变量用于存储可能的错误消息，以便在数据插入操作处理过程中发生任何错误时，通过 Java alert() 方法显示。
- B. 如果用户选择了存储过程方法来执行此数据插入，则将执行在 Web 服务中开发的 Web 方法 SetSQLInsertSP()，以调用关联的存储过程并将新课程记录插入我们的示例数据库。执行此 Web 方法期间遇到的任何错误都将显示并报告。
- C. 如果用户选择了 DataSet 方法来执行此数据插入，我们需要设置一个标志，以告知项目已执行 DataSet 数据插入。
- D. 此标志使用 Application 状态函数存储到全局变量中。我们需要执行此步骤的原因是，Web 方法 SQLInsertDataSet() 具有两个功能：将数据插入数据库和从数据库检索数据。但是，为了使用此方法执行数据检索，首先必须使用此方法插入数据。否则，如果未使用此 DataSet 方法执行数据插入，则无法检索任何数据。我们使用 Application 状态来存储此标志的原因是，我们的 Web 客户端项目将在 Web 服务器上运行，每次向服务器发送请求时，服务器都会向客户端发送回刷新后的页面。因此，当刷新后的页面发送回时，所有全局变量值也将被刷新。但是，无论我们的客户端页面刷新多少次，Application 状态都不会更改。
- E. 将调用关联的 Web 方法 SQLInsertDataSet() 以将此新课程记录插入数据库。同样，如果在此调用过程中遇到任何错误，将立即显示并报告。
- F. 返回的包含所有 course_ids 的 DataSet 对象 wsDataSet 是字段级变量。出于步骤 D 中讨论的相同原因，我们需要使用 Application 状态来存储此 DataSet，因为我们需要在以后单击 Select 按钮执行验证过程时从中获取所有 course_ids。否则，每次发送回刷新后的 Course 页面时，此 DataSet 的内容都将被刷新。
- G. 最后，禁用 Insert 按钮，以避免将相同数据多次插入数据库。

### 9.4.5.3.3 开发 CourseID 文本框的 TextChanged 方法的代码

此事件方法的代码非常简单。通过双击 Web 页面窗口中的 Course ID 文本框打开此方法，并将以下代码输入此方法：

```
cmdInsert.Enabled = true;
```

如前所述，在将新课程记录插入数据库后，必须禁用 Insert 按钮，以避免将相同记录多次插入数据库。但是，当下一条新课程记录准备插入数据库时，应启用此 Insert 按钮以允许用户执行插入。为了区分现有课程记录和新课程记录，Course ID 文本框的内容或 course_id 列是一个不错的选择，因为它是我们 Course 数据表中的主键。每个 course_id 都是每条课程记录的唯一标识符，因此只要此 Course ID 文本框的内容发生更改（即表示新课程记录已准备就绪），就应在此情况下启用 Insert 按钮。

另一个重要点是，确保此 Course ID 文本框的 AutoPostBack 属性设置为 true，以便在其内容更改时允许其向客户端回发 TextChanged 事件。

### 9.4.5.3.4 修改 Select 按钮 Click 方法中的代码

此方法中的代码与我们在基于 Windows 的客户端项目 WinClientSQLInsert 中相同方法开发的代码类似。因此，我们可以复制这些代码，并将其粘贴到当前 Select 按钮 Click 方法中，只需少量修改。从我们的基于 Windows 的客户端项目 WinClientSQLInsert 打开 Select 按钮的 Click 方法，复制这些代码并将其粘贴到我们的 Select 按钮 Click 方法中。对这段复制代码的唯一修改是将基于 Windows 的消息框函数 MessageBox() 更改为基于 Web 的消息框函数。此方法的最终代码如图 9.64 所示。修改部分已以粗体突出显示。

让我们快速回顾这段代码，了解其工作原理。

- A. 首先创建我们 Web 服务引用 WebServiceSQLInsert 的实例，该实例充当桥梁，将此客户端项目与 Web 服务中开发的关联 Web 方法连接起来。还创建了一个 errMsg 字符串变量，用于存储稍后要显示和报告的错误消息。
- B. 如果用户选择了存储过程方法，则将执行关联的 Web 方法 GetSQLInsert() 以调用存储过程，根据输入的教师姓名获取所选教师教授的所有 course_ids。如果在执行此 Web 方法期间发生任何错误，将使用 Java alert() 脚本方法报告和显示错误源。

![](img/11be9e4dde15044cb2e8250d8afd8922_826_0.png)

图 9.64 Select 按钮 Click 方法的代码。

