

```csharp
SQLUpdateDeleteRTObject.FacultyForm
FillFacultyReader()
private void FillFacultyTable(ref DataTable FacultyTable)
{
    int posI = 0;
    for (int pos2 = 0; pos2 < 6; pos2++)
    FacultyTextBox[pos2] = new TextBox(); // //Initialize the object array
    // modified on 12-3-2008
    MapFacultyTable(FacultyTextBox); //
    foreach (DataRow row in FacultyTable.Rows)
    {
    foreach (DataColumn column in FacultyTable.Columns)
    {
    FacultyTextBox[posI].Text = row[column].ToString(); //
    posI++;
    }
    }
}
private void MapFacultyTable(object[] Text) // modified on 12-3-2008
{
    Text[1] = txtName; //The order must be identical
    Text[2] = txtOffice; //with the real order in the query string
    Text[3] = txtPhone;
    Text[4] = txtCollege;
    Text[5] = txtTitle;
    Text[6] = txtEmail;
}
private void FillFacultyReader(SqlDataReader FacultyReader)
{
    int intIndex = 0;
    for (int i = 0; i < 6; intIndex++)
    FacultyTextBox[intIndex] = new TextBox(); //Initialize the object array
    MapFacultyTable(FacultyTextBox);
    while (FacultyReader.Read())
    {
    for (intIndex = 0; intIndex <= FacultyReader.FieldCount - 1; intIndex++)
    FacultyTextBox[intIndex].Text = FacultyReader.GetString(intIndex);
    }
}
```

图 7.14 教师窗体的修改。

如果您愿意，可以将其改回原始方法。不过，您需要先删除旧方法，然后通过编译和生成项目，将关联窗体的 Designer.cs 文件中新方法的名称改回原始名称。

嗯，这部分做了不少修改。不过这是件好事，因为在开发下一个项目时，我们可以节省大量时间。只需对当前项目进行少量修改，SQLUpdateDeleteRTObject 即可实现。现在让我们开始开发数据更新和删除部分的代码。

## 7.6.1.3 开发数据更新代码

如前所述，要从相关表中更新或删除现有记录，必须遵循第 7.11.1 节中列出的三个步骤。双击教师窗体窗口中的“更新”按钮，打开“更新”按钮的 Click 方法，并将图 7.15 所示的代码输入此方法中。

```csharp
SQLUpdateDeleteRTObj.FacultyForm    cmdUpdate_Click()
private void cmdUpdate_Click(object sender, EventArgs e)
{
    string cmdString = "UPDATE Faculty SET faculty_name = @name, office = @office, phone = @phone, " +
        "college = @college, title = @title, email = @email " +
        "WHERE (faculty_name LIKE @Param1)";

    LogInForm logForm = new LogInForm();
    logForm.ShowDialog();
    SqlCommand sqlCommand = new SqlCommand();
    SqlCommand sqlCommand = new SqlCommand();
    int intUpdate = 0;

    sqlCommand.Connection = logIn.sqlConnection;
    sqlCommand.CommandType = CommandType.Text;
    sqlCommand.CommandText = cmdString;
    sqlCommand.Parameters["@name"] = txtName.Text;
    sqlCommand.Parameters["@office"] = txtOffice.Text;
    sqlCommand.Parameters["@phone"] = txtPhone.Text;
    sqlCommand.Parameters["@college"] = txtCollege.Text;
    sqlCommand.Parameters["@title"] = txtTitle.Text;
    sqlCommand.Parameters["@email"] = txtEmail.Text;
    sqlCommand.Parameters["@Param1"] = ComboName.Text;

    UpdateParameters(ref sqlCommand cmd)
    {
        cmd.Parameters.Add("@name", SqlDbType.Char).Value = txtName.Text;
        cmd.Parameters.Add("@office", SqlDbType.Char).Value = txtOffice.Text;
        cmd.Parameters.Add("@phone", SqlDbType.Char).Value = txtPhone.Text;
        cmd.Parameters.Add("@college", SqlDbType.Char).Value = txtCollege.Text;
        cmd.Parameters.Add("@title", SqlDbType.Char).Value = txtTitle.Text;
        cmd.Parameters.Add("@email", SqlDbType.Char).Value = txtEmail.Text;
        cmd.Parameters.Add("@Param1", SqlDbType.Char).Value = ComboName.Text;
    }
}
```

图 7.15 数据更新操作的代码。

让我们来看看这段代码是如何工作的。

- A. 此方法开头首先定义更新查询字符串。教师表中的所有六个数据列均为输入参数。动态参数 @Param1 表示旧教师姓名，即尚未更新的教师姓名。

- B. 此处声明了所有数据组件和局部变量，例如 Command 对象、LogInForm 对象和 intUpdate。LogInForm 对象和 getLogInForm() 方法用于访问我们在 LogIn 窗体对象中构建的 Connection 对象，并使用该 Connection 对象初始化 Command 对象。整型变量 intUpdate 用于保存调用 ExecuteNonQuery() 方法返回的数据。

- C. 使用 Connection 对象和 Parameter 对象初始化并构建 Command 对象。

- D. 调用用户定义的方法 UpdateParameters() 将所有更新参数添加到 Command 对象的 Parameters 属性中。传递参数时使用的传递模式是按引用传递，这意味着该 Command 对象的有效起始地址被传入方法，对该 Command 对象的任何修改都是永久性的，并可以返回到调用方法。

- E. 然后执行 Command 类的 ExecuteNonQuery() 方法来更新教师表。该方法的运行结果被返回并存储在局部变量 intUpdate 中。

- F. 数据更新后，释放 Command 对象，并通过执行 UpdateFaculty() 方法在 ComboName 框中刷新更新后的教师成员。在刷新此更新之前，通过运行其 Clear() 方法清理 ComboName 框。

- G. 调用 ExecuteNonQuery() 方法返回的值等于教师表中已更新的行数。零表示没有行被更新，将显示错误消息，如果发生这种情况，则退出该过程。

- H. 此步骤中显示了用户定义方法 UpdateParameters() 的详细代码。六条新教师信息被分配到教师表中的关联列。

至此，我们已完成教师表数据更新操作的代码编写。接下来，我们来处理数据更新后的数据验证，以确认数据更新是否成功。

## 7.6.1.4 验证数据更新

执行此数据验证不需要添加任何新窗体窗口，我们可以使用教师窗体窗口来执行此验证操作。通过单击教师窗体窗口上的“选择”按钮，我们可以执行选择查询，从数据库中检索更新后的教师记录，并在教师窗体上显示它。

在运行项目测试数据更新功能之前，我们更希望先完成数据删除操作的代码编写。

## 7.6.2 从 SQL Server 数据库的教师表中删除数据

如前所述，要从我们的数据库中删除教师记录，必须遵循以下两个步骤：

- 1. 首先，从子表（Login 和 Course 表）中删除记录。
- 2. 其次，从父表（Faculty 表）中删除记录。

数据删除功能可以通过教师窗体窗口中“删除”按钮的 Click 方法来执行。因此，此功能的主要代码是在该方法中开发的。

## 7.6.2.1 开发数据删除代码

双击教师窗体窗口中的“删除”按钮，打开“删除”按钮的 Click 方法，并将图 7.16 所示的代码输入此方法中。

让我们仔细看看这段代码，了解它是如何工作的。

- A. 此方法开头首先声明删除查询字符串。唯一的输入参数是 faculty_name。尽管教师表的主键是 faculty_id，但为了方便用户，使用 faculty_name 作为此数据删除查询的条件。使用 faculty_name 列作为删除条件的一个潜在问题是，该应用程序的教师表中不应存在重复的 faculty_name。换句话说，每个教师姓名必须是唯一的。

