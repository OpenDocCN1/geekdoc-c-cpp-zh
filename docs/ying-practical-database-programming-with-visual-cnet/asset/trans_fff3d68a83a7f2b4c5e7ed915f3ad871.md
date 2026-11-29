

![](img/11be9e4dde15044cb2e8250d8afd8922_502_0.png)

图 6.27 插入按钮单击方法的代码。

![](img/11be9e4dde15044cb2e8250d8afd8922_502_1.png)

图 6.28 两个用户定义方法的代码。

这段代码的功能非常简单。首先，调用用户定义的方法 InitCourseInfo() 将每个文本框的内容赋值给字符串数组中关联的字符串项，然后执行另一个用户定义的方法 CheckCourseInfo()，以确保所有文本框都填写了课程相关信息且不存在空文本框。这两个方法的代码如图 6.28 所示。这两个方法的功能如下：

- A. 所谓的课程信息初始化，是将每个文本框的内容赋值给字符串数组 CourseInfo 中关联的字符串项。这样一来，我们稍后检查这些文本框以确保没有文本框为空时会更加方便。

- B. 创建了两个局部变量 pos 和 check。第一个用作 for 循环的循环计数器，第二个用于存储此方法的检查结果。

- C. 使用 for 循环扫描字符串数组中的所有元素，这相当于扫描所有文本框，以检查是否有任何一个为空。如果发生这种情况，检查结果 check 将加一。

- D. 最后，将检查结果返回给调用方法。非零值表示此课程窗口中存在一些空文本框，该变量的值等于检查到的空文本框数量。

![](img/11be9e4dde15044cb2e8250d8afd8922_503_0.png)

图 6.29 取消按钮单击方法的代码。

项目初始化的其他编码工作是取消按钮和后退命令按钮的编码。单击后退按钮时，应关闭当前窗体，并将项目返回到课程窗体以对新课程插入进行验证。此按钮的编码很简单。打开此方法并输入 this.Close(); 。是的，就是这样！

取消按钮的功能是清除大多数文本框的内容，以允许用户将所有课程相关信息重新输入到这些文本框中。双击该按钮打开取消按钮的单击方法，并将图 6.29 所示的代码输入到此方法中。

此方法的编码简单明了，易于理解。除了课程 ID 外，所有文本框的内容都会被清除，以允许用户重新输入新课程信息。我们保持课程 ID 文本框内容不变的一个原因是，此信息将稍后用于数据验证，因为我们需要根据课程 ID 从数据库中检索新插入的课程记录。另一个原因是，我们试图阻止 TextChanged 事件发生以重新启用插入按钮（请参阅第 6.2.8 节和图 6.36）。

现在我们可以开始配置 TableAdapter 以构建插入数据查询。

## 6.3.5 配置 TableAdapter 并构建数据插入查询

请回顾，在第 2 章构建示例数据库 CSE_DEPT 时，Course 表中没有教师姓名列，Faculty 表和 Course 表之间唯一存在的关系是 faculty_id，它是 Faculty 表中的主键，但在 Course 表中是外键。当项目运行且插入课程窗口出现时，用户需要根据教师姓名而非教师 ID 插入新课程记录。因此，对于此新课程记录插入，我们需要对两个表执行两个查询。首先，我们需要查询 Faculty 表以根据用户选择的教师姓名获取 faculty_id，其次，我们可以根据从第一个查询中获得的 faculty_id 插入新课程记录。这两个查询属于两个 TableAdapter：FacultyTableAdapter 和 CourseTableAdapter。现在让我们在两个 TableAdapter 下创建这两个查询函数。

请回顾，在第 5.14 节中，我们在 FacultyTableAdapter 下构建了一个查询函数 FindFacultyIDByName()。在本节中，我们不需要重复此操作，可以直接从本项目中使用该查询函数。我们确实需要创建第二个查询函数，以根据从第一个查询函数 FindFacultyIDByName() 获得的选定 faculty_id 插入新课程记录。

![](img/11be9e4dde15044cb2e8250d8afd8922_504_0.png)

图 6.30 查询生成器对话框。

通过单击菜单栏上的 Data|Show Data Sources 菜单项打开数据源窗口。然后在该窗口内的任意位置右键单击，并选择 Edit DataSet with Designer 项以打开 DataSet 设计器向导。在 Course 表的最后一项上右键单击，并选择 Add|Query 项以打开 TableAdapter 查询配置向导。保持默认项 Use SQL statements 选中，并单击 Next 按钮进入下一个窗口。通过选中此单选按钮选择 INSERT 项，再次单击 Next 继续。在下一个窗口中单击 Query Builder 按钮以打开查询生成器对话框，如图 6.30 所示。

默认的 INSERT 语句与我们的数据插入命令匹配，因此我们希望将其保留为查询命令，并单击 OK 按钮进入下一个窗口。

在下一个窗口中，查询生成器需要我们确认此查询函数。此窗口中显示了两个查询。第一个是 INSERT 语句，正是我们数据插入所需的。然而，第二个是 SELECT 语句，我们不需要用于此数据插入。因此，高亮显示第二条语句并从此窗口中删除它。单击 Next 按钮继续。

在下一个窗口中，我们需要为查询函数输入名称。在名称框中输入 InsertCourse，单击 Next 按钮进入下一个窗口，然后单击 Finish 按钮完成此查询生成器对话框并退出此过程。

现在我们已完成 Course TableAdapter 的配置和查询构建。接下来，我们需要开发代码以执行此数据插入函数。

## 6.3.6 使用 TableAdapter.Insert 方法开发插入数据的代码

打开插入课程窗口，双击插入按钮打开其单击方法，然后将图 6.31 所示的代码输入到此方法中。The

```c#
private void cmdInsert_Click(Object sender, EventArgs e)
{
    int check = 0, intInsert = 0;
    InitCourseInfo();
    check = CheckCourseInfo();
    if (check == 0)
    {
        facultyTableAdapter.ClearBeforeFill = true;
        string strFacultyID = facultyTableAdapter.FindFacultyIDByName(ComboName.Text);
        txtFacultyID.Text = strFacultyID;
        if (ComboMethod.Text == "TableAdapter Insert")
        {
            intInsert = courseTableAdapter.InsertCourse(txtCourseID.Text, txtCourse.Text, txtClassRoom.Text,
            txtSchedule.Text, int.Parse(txtEnroll.Text), txtFacultyID.Text, double.Parse(txtCredits.Text));
        }
        else
        { // insert new course using the TableAdapter:Update() method....
        }
        if (intInsert == 0) // data insertion is successful
        {
            cmdCancel.PerformClick(); // clear up all faculty information
            cmdInsert.Enabled = false; // disable the insert button
        }
        else
        {
            MessageBox.Show("The course insertion is failed");
            cmdInsert.Enabled = true;
        }
    }
    else
    MessageBox.Show("Fill all Course Information box, enter a NULL for blank column");
}
```

图 6.31 插入按钮单击方法的代码。

我们在上一节为该方法开发的代码已用阴影突出显示。

让我们来看看这段代码是如何工作的。

- A. 创建了一个局部整型变量 intInsert，用于保存调用第二个查询函数 InsertCourse() 返回的状态。

- B. 执行方法 InitCourseInfo() 和 CheckCourseInfo() 后，所有文本框的验证结果将被返回并存储在局部变量 check 中。返回值为零表示验证成功且没有文本框为空。然后将 TableAdapter 的 ClearBeforeFill 属性设置为 true，以清理 TableAdapter 关联的数据表（即 DataSet 中的 Faculty 表），使其准备好填充新记录。

- C. 第一个查询函数 FindFacultyIDByName()（我们在第 5 章的第 5.14 节中构建）用于根据用户在项目运行时从组合框 ComboName 中选择的教师姓名，从 Faculty 表中返回单个值——faculty_id。创建了一个字符串变量 strFacultyID，用于保存从第一个查询函数获得的返回 faculty_id。

- D. 将返回的 faculty_id 值赋给教师 ID 文本框。此步骤是必要的。稍后你会发现，当项目运行时，只有教师姓名出现并可

