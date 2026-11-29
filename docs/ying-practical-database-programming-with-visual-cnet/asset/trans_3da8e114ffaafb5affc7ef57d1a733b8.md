

由于用户对 faculty_id 一无所知，因此此数据插入需由用户选择来执行。因此，在执行此新课程插入时，必须在 faculty_id 文本框中填入 NULL，以便使此数据插入正常运行。

- E. 如果用户选择了 TableAdapter Insert() 方法来执行此数据插入，则将执行第二个查询函数 InsertCourse()（即我们在上一节中刚刚构建的函数），以将新课程记录插入数据库中的 Course 表。请注意，不仅此 InsertCourse() 查询函数中插入参数的顺序必须相同，而且每个参数的数据类型也必须与我们在上一节中构建的同一查询函数 InsertCourse() 中插入参数的数据类型相同。如果您不确定，请参阅图 6.30 以确认这些参数的顺序和数据类型。在此，使用 Parse() 方法将 txtEnroll 和 txtCredit 分别从 string 转换为 integer 和 double 数据类型。

- F. 如果用户选择了 TableAdapter.Update() 方法来执行此数据插入，则将执行下一节中将要开发的相关代码，以先将新课程记录添加到 DataSet 中的 Course 表；然后将其更新到数据库中的 Course 表。

- G. 第二个查询函数 InsertCourse() 将返回一个整数以指示调用此函数的执行状态。实际上，返回的整数值等于已成功添加或插入到数据库中的记录数。返回非零值意味着此插入成功，且新记录已插入到数据库中。如果发生这种情况，我们需要通过执行 PerformClick() 方法来清除所有文本框（除了 Faculty Name）的内容。此外，为了避免对同一记录进行多次插入，通过将 Insert 按钮的 Enabled 属性重置为 false 来禁用该按钮。

- H. 返回零值意味着没有记录插入到数据库中，且此数据插入失败。如果发生这种情况，将显示带有警告消息的消息框。Insert 按钮将再次启用，以允许用户执行另一次插入。

- I. 如果 CheckCourseInfo() 方法返回非零值，则意味着所有文本框的验证失败且存在一些未填写的文本框。将显示带有警告消息的消息框，要求用户填写所有文本框。

现在让我们通过运行项目来测试此数据插入。我们有两种方法。一种方法是通过从 Course Form 窗口单击 Insert 按钮来触发 Insert Course Form 窗口。要以这种方式启动项目，我们必须从 LogIn 窗体开始，然后继续进入 Selection 窗体，并通过从 Selection 窗体窗口选择 Course Information 项进入 Course 窗体。另一种方法很简单。我们可以直接从 Insert Course Form 窗口启动项目。要以这种方式启动项目，需要修改 Main() 方法内部的启动对象。要执行此操作，请从 Solution Explorer 窗口双击 Program.cs 项，然后通过替换

```
Application.Run(new LogInForm());
```

为

```
Application.Run(new InsertCourseForm());
```

来更改启动对象。

要以第一种方式启动项目，我们需要对 Course Form 进行一些小修改。首先，我们需要创建 InsertCourseForm 类的字段级实例，

```
namespace SQLInsertWizard
{
    public partial class CourseForm : Form
    {
        InsertCourseForm InsertCourse = new InsertCourseForm();
        .........
        private void cmdInsert_Click(object sender, EventArgs e)
        {
            InsertCourse.Show();
        }
    }
}
```

图 6.32 Course Form 中 Insert 按钮的 Click 方法的代码。

![](img/11be9e4dde15044cb2e8250d8afd8922_507_0.png)

图 6.33 项目的运行状态。

InsertCourse，然后向 Insert 按钮的 Click 方法添加一些代码，以便在用户从 Course Form 窗口单击此 Insert 按钮时显示 InsertCourseForm 窗口。打开 Course Form 窗口，创建类 InsertCourseForm 的字段级实例（如图 6.32 中步骤 A 所示），然后双击 Insert 按钮以打开其 Click 方法。将图 6.32 中步骤 B 所示的代码输入此方法。

单击 Insert 按钮时，将创建一个新的 InsertCourseForm 对象 InsertCourse，并调用 Show() 方法来显示此窗体窗口。

现在让我们使用第一种方法运行项目，通过单击 Start Debugging 按钮来测试我们的数据插入。项目的运行状态如图 6.33 所示。为 Login 窗体输入合适的用户名和密码，例如 jhenry 和 test，并从 Selection Form 窗口选择 Course Information 项以打开 Course Form 窗口。然后单击 Insert 按钮以打开 Insert Course Form 窗口。

此时，由于我们尚未开发第二种方法的代码，因此只能测试第一种数据插入方法——TableAdapter.Insert()。从 Faculty Name 组合框中选择一位教师，并将图 6.33 所示的新课程信息输入到相关文本框中。我们可能不记得所选教师的 Faculty ID；因此，此时输入 NULL（当然，如果您记得，可以将所选 faculty_id 输入到 Faculty ID 文本框中）。单击 Insert 按钮；除 Course ID 文本框外，包含新课程信息的所有文本框都将被清除。我们尝试保持此 Course ID 文本框的内容不变，以避免发生 TextChanged 事件，并且因为我们希望避免错误地多次插入相同数据。单击 Insert Course Form、Course Form 和 Selection Form 窗口中的 Back、Back 和 Exit 按钮以终止项目。我们将在下一节验证此数据插入。接下来，让我们开发使用第二种方法 TableAdapter.Update() 插入新课程数据的代码。

## 6.3.7 使用 TableAdapter.Update() 方法开发插入数据的代码

打开 Insert Course Form 窗口中 Insert 按钮的 Click 方法，并将图 6.34 所示的代码添加到此方法中。由于我们在上一节中已经为第一种数据插入方法开发了一些代码，因此所有这些已开发的代码都带有阴影突出显示。让我们看看这段代码以了解其工作原理。

- A. 首先，我们需要声明 DataRow 类的新对象。每个 DataRow 对象都可以映射到数据表中的实际行。由于我们在本项目中使用 DataSet 来管理所有数据表，因此 DataRow 对象前必须加上 DataSet 前缀。此外，我们需要在 Course 数据表中创建一行。CourseRow 被选为 DataRow 类。

- B. 接下来，我们需要创建 NewCourseRow 类的新对象。

- C. 调用用户定义的方法 InsertCourseRow() 以将七个文本框中存储的关于新插入课程的所有信息添加到此新创建的 DataRow 对象中。此用户定义方法的功能和代码将在下面解释。该方法返回一个已完成的 DataRow，其中已添加关于新插入课程记录的所有信息。

- D. 已完成的 DataRow 被添加到我们 DataSet 中的 Course 表。请注意，将新记录添加到 DataSet 中的数据表与将新记录添加到数据库中的数据表无关。DataSet 中的数据表只是数据库中实际数据表的映射。要将此新记录添加到数据库，需要执行下一步。

- E. 执行 TableAdapter 的 Update() 方法，以便将此新记录添加到实际数据库中。如前所述，您可以通过传递不同的参数来控制要添加到数据库中的数据量。此处我们只想向 Course 表添加一条新记录；因此，将一个数据表作为参数传递。此 Update() 方法应返回一个整数值以指示更新是否成功。返回的整数值等于已成功添加到数据库中的行数。返回值为零意味着此更新失败，因为没有新行添加到数据库中。

