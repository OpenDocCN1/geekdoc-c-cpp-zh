

![](img/11be9e4dde15044cb2e8250d8afd8922_568_0.png)

图 6.81 完成的参数列表。

单击“Next”按钮以转到过程定义页面。将图 6.82a 中显示的代码作为过程体输入到这个新过程中，使用名为 SQL 的过程语言扩展或 PL-SQL 的语言。然后单击“Next”和“Finish”按钮以确认创建此过程。您完成的存储过程应与图 6.82b 中显示的过程一致。

此过程开头列出了七个输入参数，并使用关键字 IN 表示这些参数是过程的输入。中间参数 faculty_id 从此过程中的 Faculty 表的第一个查询获得。每个参数的数据类型在关键字 IN 之后指示，并且必须与 Course 表中关联数据列的数据类型相同。在过程标题后附加了 IS 命令，以指示中间查询结果 faculty_id 将由稍后声明的局部变量 facultyID 保存。

此过程包含两个查询。第一个查询用于根据输入参数 FacultyName 从 Faculty 表获取 faculty_id，第二个查询用于根据第一个查询获得的 faculty_id 将七个输入参数插入 Course 表中。每个 PL-SQL 语句和命令结束后必须附加分号。

一个重要问题是，您需要创建一个局部变量 facultyID，并将其附加在 IS 命令后，如图 6.83 所示，此代码已用阴影突出显示。单击“Edit”按钮以添加此局部变量。此局部变量用于保存第一个查询执行返回的 faculty_id。

在 INSERT 命令中分配输入参数或参数时的另一个重要问题是，这些参数或参数的顺序必须与关联数据表中数据列的顺序相同。例如，在 Course 表中，数据列的顺序是 course_id、credit、classroom、schedule、enrollment 和 faculty_id。因此，放置在 INSERT 参数列表中的输入参数顺序必须与上面显示的数据列顺序相同。

```
SELECT faculty_id INTO facultyID FROM Faculty
WHERE faculty_name = FacultyName;
INSERT INTO COURSE VALUES (CourseID, Course, Credit,
Classroom, Schedule, Enroll, facultyID);
```

(a)

![](img/11be9e4dde15044cb2e8250d8afd8922_569_0.png)

(b)

图 6.82 存储过程体。

![](img/11be9e4dde15044cb2e8250d8afd8922_569_1.png)

图 6.83 已完成的存储过程。

为确保此过程无错误，我们需要先对其进行编译。单击“Compile”按钮来编译和检查我们的过程。如果我们的过程是无错误的存储过程，应显示成功编译消息。

通过单击“Close”按钮关闭 Oracle Database 10g Express Edition。

接下来，我们需要在 Visual C#.NET 项目中开发代码，以调用此存储过程来执行数据插入功能。

## 6.10.2.2 开发调用存储过程以将数据插入 Course 表中的代码

基本上，本节要开发的代码与我们在第 6.10.1.3 节中开发的代码非常相似。此代码的过程是开发一个新窗体 InsertCourseForm，使用户能够通过此窗体将与新课程相关的七条信息输入到 Course 表中。为了节省时间和空间，您可以将 InsertCourseForm 从项目 SQLInsertRTObjectSP 插入到此项目中。为此，打开我们的新项目 OracleInsertRTObjectSP，转到菜单项 Project|Add Existing Item 以打开“添加现有项”对话框。浏览到项目 SQLInsertRTObjectSP 并选择项 Insert Course Form.es，然后单击“Add”按钮将此窗体添加到我们的新项目中。在以下部分中，我们只强调和突出显示 Oracle 数据库代码中重要且不同的部分。

### 6.10.2.2.1 数据插入前的数据验证和启动代码

本节的代码与 6.10.1.3.1 节中的代码部分相同。唯一的区别是与 Oracle 数据组件相关的命名空间。由于我们使用的是 Oracle 数据库，命名空间应为 System.Data.OracleClient，它包含 Oracle 数据提供程序提供的所有数据组件。在第 6.10.2 节中，我们修改了项目 OracleInsertRTObject 并创建了新项目 OracleInsertRTObjectSP。现在打开这个新项目和 Insert Course Form 的代码窗口。将命名空间 System.Data.OracleClient 添加到此代码窗口的命名空间区域中。

还要删除与 Faculty ID 文本框相关的代码。包含与该文本框相关代码的两个方法是：InitCourseInfo() 和“取消”按钮的 Click 方法。

### 6.10.2.2.2 开发调用存储过程的代码

调用存储过程的主要代码在 Insert Course Form 窗口中“插入”按钮的 Click 方法和用户定义的 InsertParameters() 方法内开发。这些方法的代码与我们在上一个项目 SQLInsertRTObjectSP 中为相同方法所做的代码非常相似。对这两个方法进行了一些修改，以使其适用于 Oracle 数据库。首先，让我们专注于“插入”按钮 Click 方法的修改。对此方法执行以下已在图 6.84 中以粗体突出显示的修改。让我们根据图 6.84 中定义的步骤，逐一详细讨论这些修改。

- A. 将查询字符串的内容（应为存储过程名称）更改为我们在第 6.10.2.1 节中使用 Oracle Database 10g XE 的 Object Browser 页面创建此存储过程时定义的过程名称。

- B. 将所有 Oracle 数据库类的前缀从 Sql 更改为 Oracle，并将所有 Oracle 数据对象的前缀从 sql 更改为 ora。

- C. 将所有 Oracle 对象的前缀从 sql 更改为 ora。此更改涉及的步骤从 C 到 H。

现在让我们对用户定义的 InsertParameters() 方法进行修改。对此方法执行图 6.85 中显示的以下修改，所有修改均已在图 6.85 中以粗体突出显示。

第一个修改是将传递参数的数据类型从 SqlCommand 更改为 OracleCommand，因为我们使用的是 Oracle 命令对象。第二个修改是删除每个参数名称前的 @ 符号，该参数名称表示为

```
private void cmdInsert_Click(object sender, EventArgs e)
{
    int check = 0, intInsert = 0;
    string cmdString = "InsertFacultyCourse";
    OracleCommand cmdOraCommand = new OracleCommand();
    LogInForm logForm = new LogInForm();
    InsertInfoForm infoForm = new InsertInfoForm();
    cmdOraCommand.Connection = logForm.Connection;
    if (check == 0)
    {
        logForm = LogForm.getLogInForm();
        if (logForm == null)
        {
            oraCommand.Connection = logForm.oraConnection;
            oraCommand.CommandType = CommandType.StoredProcedure;
            oraCommand.CommandText = cmdString;
            OracleCommandBuilder.DeriveParameters(cmdOraCommand);
            intInsert = cmdOraCommand.ExecuteNonQuery();
            cmdOraCommand.Parameters["@FacultyName"].Value = txtFacultyName.Text;
            if (intInsert == 0)
            {
                MessageBox.Show("The data insertion is failed");
            }
            else
            {
                cmdCancel.PerformClick(); // clean up all faculty information
                cmdInsert.Enabled = false;
            }
        }
        else
        {
            MessageBox.Show("Fill all course Information box, enter a NULL for blank column");
        }
    }
}
```

图 6.84 “插入”按钮 Click 方法代码的修改。

```
private void InsertParameters(ref OracleCommand cmd)
{
    cmd.Parameters.Add("FacultyName", OracleType.Char).Value = ComboBoxName.Text;
    cmd.Parameters.Add("CourseID", OracleType.Char).Value = txtCourseID.Text;
    cmd.Parameters.Add("CourseName", OracleType.Char).Value = txtCourseName.Text;
    cmd.Parameters.Add("Schedule", OracleType.Char).Value = txtSchedule.Text;
    cmd.Parameters.Add("Classroom", OracleType.Char).Value = txtClassRoom.Text;
    cmd.Parameters.Add("Credit", OracleType.Char).Value = txtCredits.Text;
    cmd.Parameters.Add("Enroll", OracleType.Char).Value = txtEnroll.Text;
}
```

图 6.85 InsertParameters 方法的修改。

该字符串位于第一个参数的位置。最后，将每个参数的数据类型从 SqlDbType 更改为 OracleType。

此方法的功能是将每个文本框中存储的每条信息分配给我们在 Oracle 存储过程 InsertFacultyCourse 中定义的关联输入参数。此代码的一个关键点是，每个参数的名称（表示为字符串并位于第一个参数的位置）必须与我们在存储过程中定义的每个输入参数的名称相同。例如，此处使用的参数 FacultyName 的名称必须与我们定义的输入参数列表中存在的输入参数名称 FacultyName 相同。

