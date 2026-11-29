

```csharp
private void cmdInsert_Click(object sender, EventArgs e)
{
    int chk = 0;
    InitFacultyInfo();
    chk = CheckFacultyInfo();
    if (chk == 0)
    {
        if ((chkPhoto.Checked == true && (txtPhotoName.Text == "" ||
            txtPhotoLocation.Text == ""))
            MessageBox.Show("Photo Name/Photo Location is empty");
        // continue to perform the data insertion......
    }
    else
        MessageBox.Show("Fill all Faculty Information box, enter a NULL for blank column");
}
```

## 图 6.45 插入按钮 Click 方法的初始代码。

```
private void chkPhoto_CheckedChanged(object sender, EventArgs e)
{
    if ((chkPhoto.Checked == true)
    {
        txtPhotoName.Enabled = true;
        txtPhotoLocation.Enabled = true;
        txtPhotoName.Focus();
    }
    else
    {
        txtPhotoName.Enabled = false;
        txtPhotoLocation.Enabled = false;
    }
}
```

### 图 6.46 chkPhoto_CheckedChanged() 方法的代码。

如果该复选框被选中，则由用户填写文本框。否则，将显示带有警告注释的 MessageBox，提醒用户相应填写这些文本框。

接下来，让我们编写代码来初始化教师照片 (chkPhoto) 复选框。当用户单击 chkPhoto 复选框时，存在两种可能性：chkPhoto 被选中或未选中。如果被选中，则应启用照片名称 (txtPhotoName) 和照片位置 (txtPhotoLocation) 两个文本框，并在照片名称文本框中设置焦点，以便用户可以直接将照片名称输入到该文本框中，而无需先单击它。否则，如果 chkPhoto 未被选中，则应禁用这两个文本框。

要执行此编码，请从“插入教师表单”窗口双击教师照片复选框以打开其 CheckedChanged 方法，并将图 6.46 所示的代码输入到该方法中。

至此，我们已完成数据插入前的数据验证和启动代码的编写。现在让我们编写数据插入的代码。

## 6.6.4 将数据插入教师表

由于我们将开发代码以执行向 SQL Server 数据库插入数据，因此需要使用与 SQL Server 数据库相关的一些类、组件和方法，这些类、组件和方法定义在 ADO.NET 的 System.Data.SqlClient 命名空间中。我们需要编写的第一段代码是在代码窗口中声明此命名空间，以便识别这些类、组件和方法。打开“插入教师表单”窗口的代码窗口，输入此声明，该声明已在窗口顶部以粗体突出显示，如图 6.47 所示。

主要编码工作在“插入教师表单”窗口的插入按钮 Click 方法中执行。我们在上一节中已经开发了一些代码。现在让我们继续完成此编码。

打开该方法，并将图 6.48 所示的代码输入到插入按钮的 Click 方法中。上一节开发的代码已着色。

让我们来看看这段代码是如何工作的。

- A. 首先创建一个名为 intInsert 的局部整数变量，该变量用于稍后保存数据插入查询执行返回的状态。然后声明 SQL INSERT 语句，该插入查询在 VALUES 语句后包含七个参数。每个参数前都带有 @ 符号，因为这是 SQL Server 数据库的要求。

- B. 此处声明了用于执行数据插入的数据组件，包括 SqlDataAdapter 和 SqlCommand。

- C. 由于数据库 Connection 对象是在 LogIn 窗体中创建的，为了使用该对象，首先需要通过调用在 LogInForm 类中定义的 getLogInForm() 方法来获取 LogInForm 类的实例。

- D. Command 对象使用 Command 类的 Connection、CommandType 和 CommandText 属性进行初始化。

- E. 调用用户定义的方法 InsertParameters() 以向 Command 对象的 Parameters 集合填充参数。图 6.49 显示了该方法的详细代码。

![](img/11be9e4dde15044cb2e8250d8afd8922_525_0.png)

### 图 6.47 命名空间声明的代码。

```csharp
private void cmdInsert_Click(object sender, EventArgs e)
{
    int check = 0; intInsert = 0;
    string cmdstring = "INSERT INTO Faculty(faculty_id, faculty_name, office, phone, college, title, email) " +
    "VALUES (@faculty_id, @faculty_name,@office,@phone,@college,@title,@email)";
    SqlDataAdapter FacultyDataAdapter = new SqlDataAdapter();
    SqlCommand cmd = new SqlCommand(cmdstring);
    InitFacultyInfo();
    check = CheckFacultyInfo();
    if (check == 0)
    {
        logForm = logForm.getLogInstance();
        if ((chkPhoto.Checked == true && (txtPhotoName.Text == "" || txtPhotoLocation.Text == ""))
            MessageBox.Show("Photo Name/Photo Location is empty.");
        SqlCommand.Connection = logForm.sqlConnection;
        sqlCommand.CommandText = cmdstring;
        sqlCommand.CommandType = cmdType.Text;
        InsertParameters(sqlCommand);
        //FacultyDataAdapter.InsertCommand = cmdCommand;
        intInsert = FacultyDataAdapter.InsertCommand.ExecuteNonQuery();
        Insert = sqlCommand.ExecuteNonQuery();
        if (Insert == 0)
            MessageBox.Show("The data insertion is failed.");
        else
        {
            cmdCancel.PerformClick(); // clean up all faculty information
            cmdInsert.Enabled = false;
        }
    }
    else
        MessageBox.Show("Fill all Faculty Information box, enter a NULL for blank column");
}
```

### 图 6.48 插入按钮 Click 方法的代码。

```csharp
private void InsertParameters(SqlCommand cmd)
{
    cmd.Parameters.Add("@faculty_id", SqlDbType.Char).Value = txtID.Text;
    cmd.Parameters.Add("@faculty_name", SqlDbType.Char).Value = txtName.Text;
    cmd.Parameters.Add("@office", SqlDbType.Char).Value = txtOffice.Text;
    cmd.Parameters.Add("@phone", SqlDbType.Char).Value = txtPhone.Text;
    cmd.Parameters.Add("@college", SqlDbType.Char).Value = txtCollege.Text;
    cmd.Parameters.Add("@title", SqlDbType.Char).Value = txtTitle.Text;
    cmd.Parameters.Add("@email", SqlDbType.Char).Value = txtEmail.Text;
}
```

### 图 6.49 用户定义的 InsertParameters() 方法的代码。

- F. Command 对象初始化后，调用 Command 类的 ExecuteNonQuery() 方法将新记录插入数据库中的 Faculty 表。浅色注释掉的代码提供了另一种数据插入方法，它们可以执行与此相同的插入功能。

- G. ExecuteNonQuery() 方法返回一个整数作为反馈，以指示此插入是否成功。返回整数的值正好等于

```
private void txtID_TextChanged(object sender, EventArgs e)
{
    cmdInsert.Enabled = true;
}
```

### 图 6.50 TextChanged 方法的代码。

教师数据表中新插入记录的数量。如果返回值为零，则表示没有新记录插入 Faculty 表，且插入失败。如果发生这种情况，将显示一条警告消息以向用户指示此情况。

- H. 如果变量 intInsert 的返回值非零，则此数据插入成功。通过为取消按钮执行系统方法 PerformClick() 来采取取消操作，这相当于单击取消按钮，以清除包含新插入教师信息的所有文本框的内容（教师 ID 除外）。此外，在此数据插入后禁用插入按钮，以避免重复插入相同数据。当教师 ID 文本框的内容更改时，该按钮将再次启用，这意味着准备插入一条新的不同记录到 Faculty 表中。

用户定义的方法 InsertParameters() 的详细代码如图 6.49 所示。

这段代码很简单；使用 Add() 方法将相关文本框中存储的每条教师相关信息分配给每个匹配的参数。请注意，每个参数前必须加上 @ 符号，因为这是 SQL Server 数据库操作的要求。

另一段代码是针对教师 ID 文本框，实际上是针对教师 ID 文本框的 TextChanged 事件及其方法。如前所述，为了避免重复插入相同数据，在完成一次数据插入后将禁用插入按钮。当教师 ID 文本框的内容更改时，该插入按钮将再次启用，这意味着当准备将一条新的不同记录插入数据库时。从“插入教师表单”窗口双击教师 ID 文本框以打开此方法，并将图 6.50 所示的代码输入到该方法中。

现在让我们先运行项目来测试我们开发的代码，尝试向数据库中的 Faculty 数据表插入一条新记录。但是，在运行项目之前，我们需要在 Faculty 窗体中添加一些代码，以便在用户从 Faculty 窗体单击插入按钮时触发“插入教师表单”窗口。

需要向 Faculty 窗体窗口添加两段代码：

- 1. 当用户从 Faculty 窗体单击插入按钮时，显示“插入教师表单”窗口。
- 2. 当用户从 Faculty 窗体单击返回按钮时，关闭“插入教师表单”窗口并隐藏 Faculty 窗体窗口。

为执行操作 1 和 2 的编码，我们首先需要创建 InsertFacultyForm 类的新字段级实例 InsertFaculty，如图 6.51 中步骤 A 所示。然后，打开 Faculty 窗体窗口并双击插入按钮以打开其 Click 方法。将图 6.51 中步骤 B 所示的代码输入到该方法中以

