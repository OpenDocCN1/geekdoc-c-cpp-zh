

```csharp
private void CourseList_SelectedIndexChanged(object sender, EventArgs e)
{
    string cmdString = "SELECT course, credit, classroom, schedule, enrollment, course_id FROM Course ";
    cmdString += "WHERE course_id = @Param1";
    OleDbDataAdapter CourseDataAdapter = new OleDbDataAdapter();
    OleDbCommand accCommand = new OleDbCommand(cmdString);
    DataTable accDataTable = new DataTable();
    OleDbDataReader accDataReader;
    LogInForm logForm = new LogInForm();
    logForm = logForm.getLogInForm();
    OleDbConnection accConnection = new OleDbConnection();
    accCommand.CommandType = CommandType.Text;
    accCommand.CommandText = cmdString;
    accCommand.Parameters.Add("@Param1", OleDbType.Char).Value = CourseList.SelectedItem;
    if (ComboMethod.Text == "DataAdapter Method")
    {
        CourseDataAdapter.SelectCommand = accCommand;
        CourseDataAdapter.Fill(accDataTable);
        if (accDataTable.Rows.Count == 0)
            FillCourseTextBox(accDataTable);
        else
        {
            MessageBox.Show("No matched course information found!");
            accDataTable.Dispose();
            CourseDataAdapter.Dispose();
        }
    }
    else if (ComboMethod.Text == "DataReader Method")
    {
        accDataReader = accCommand.ExecuteReader();
        if (accDataReader.HasRows == true)
            FillCourseReaderTextBox(accDataReader);
        else
        {
            MessageBox.Show("No matched course information found!");
            accDataReader.Close();
            CourseDataAdapter.Dispose();
        }
    }
    else //LINQ & DataSet Methods is selected
    {
        DataSet dc = new DataSet();
        CourseDataAdapter.SelectCommand = accCommand;
        CourseDataAdapter.Fill(dc, "Course");
        var crnt = from c in dc.Tables["Course"].AsEnumerable()
                   where c.Field<string>("course_id") == (string)CourseList.SelectedItem
                   select c;
        foreach (var crow in crnt)
        {
            btname.Text = crow.Field<string>("course");
            btSchedule.Text = crow.Field<string>("schedule");
            btcredit.Text = crow.Field<int>("credit").ToString();
            btcredits.Text = crow.Field<int>("credits").ToString();
            btEnroll.Text = crow.Field<int>("enrollment").ToString();
            dc.Clear();
        }
        dc.Clear();
        accCommand.Dispose();
    }
}
```

图 5.93 CourseList SelectedIndexChanged 方法的代码。

- M. 如果用户选择 LINQ to DataSet 方法，首先我们需要创建一个新的 DataSet 对象 dc，并通过执行 Fill() 方法来构建它。CourseDataAdapter 的 SelectCommand 属性应已使用我们在步骤 C 中构建的 accCommand 对象进行初始化。

- N. 将创建并执行一个典型的 LINQ 查询结构，以检索与 course_id 相关的详细课程信息。crnt 是一个带有 var 数据类型的 Visual C# 2008 隐式类型局部变量。Visual C# 2008 将能够自动将此 var 转换为任何合适的数据类型。在此示例中，它是一个集合，在对其进行赋值时。使用迭代变量 c 来遍历来自 Course 表的此查询结果。然后带有 WHERE 子句执行类似的 SQL SELECT 语句。此结构的第一个关键点是运算符 AsEnumerable()。由于不同的数据库系统使用不同的集合和查询运算符，必须将这些集合转换为 IEnumerable<T> 类型才能使用 LINQ 技术，因为 LINQ 中的所有数据操作都使用可对 IEnumerable<T> 序列执行复杂数据查询的标准查询运算符方法。如果没有此运算符，将遇到编译错误。第二个关键点是，必须使用显式转换 (string) 将 CourseList.SelectedItem 转换为 string 对象，然后将其分配给 course_id 字段作为此查询的条件。

- O. 使用 foreach 循环从 LINQ 查询中获得的 crnt 所获取的选定数据行中提取每个列。然后，将每个列分配给 CourseForm 窗口中关联的文本框控件以显示它们。由于我们使用的是非类型化 DataSet，必须使用 Field<string> 和列名明确指示每个列的位置。

- P. 此数据查询完成后，我们需要清理 DataSet 对象。此清理工作非常重要且必不可少。否则，如果忘记此清理代码，每次单击“选择”按钮使用此方法查询 course_id 时，多个重复的 course_id 都会附加到 DataSet 并显示在 CourseList 框中。

- Q. 最后释放 Command 对象。

三个用户定义的方法 FillCourseTextBox()、MapCourseTable() 和 FillCourseReaderTextBox() 的代码如图 5.94 所示。让我们看看这段代码是如何工作的。

- A. 创建一个局部整数变量 pos1，该变量将用作 foreach 循环的循环计数器，以从 Course 表中检索每个列，并将每个列分配给 Course 窗体中关联的文本框控件以显示它们。

- B. 此处初始化类级别的对象数组和文本框数组。这里初始化了六个文本框对象，它们可以映射到 Course 窗体窗口中的五个文本框控件（请注意，course_id 在 CourseForm 中没有匹配的文本框控件，因为我们不需要它）。我们将使用这五个文本框对象来稍后显示从 CourseList 框中选定的 course_id 的详细课程信息。

- C. 执行 MapCourseTable() 方法，以在 Course 窗体窗口上的每个文本框控件与查询结果中每个查询列之间建立一对一映射关系。此步骤是必要的，因为 CourseForm 上五个文本框控件的分布顺序与 CourseList.SelectedIndexChanged() 方法中定义的查询字符串 cmdString 中的列顺序不同。

- D. 使用双重 foreach 循环从 Course DataTable 中检索所有列和所有行；也就是说，外层循环只执行一次，因为我们仅根据 Course 数据表中选定的 course_id 查询一条记录（一行）。内层循环

```
AccessSelectRToObject.CourseForm  v  FillCourseTextBox()  v
private void FillCourseTextBox(DataTable CourseTable)
{
    int pos = 0;
    for (int pos2 = 0; pos2 < 5; pos2++)
    {
        CourseTextBox[pos2] = new TextBox();
        MapCourseTable(CourseTextBox);
        foreach (DataRow row in CourseTable.Rows)
        {
            foreach (DataColumn column in CourseTable.Columns)
            {
                CourseTextBox[pos].Text = row[column].ToString();
                pos++;
            }
        }
    }
}
private void MapCourseTable(Object[] Course)
{
    Course[0] = txtName;    //The order must be identical with
    Course[1] = txtCredits;    //the real order in the query string -
    Course[2] = txtSchedule;    //CmbString
    Course[3] = txtEnrollment;
    Course[4] = txtEnroll;
}
private void FillCourseReaderTextBox(OleDbDataReader CourseReader)
{
    int intIndex = 0;
    for (intIndex = 0; intIndex < 5; intIndex++)
    {
        CourseTextBox[intIndex] = new TextBox();
        MapCourseTable(CourseTextBox);
        while (CourseReader.Read())
        {
            for (intIndex = 0; intIndex <= CourseReader.FieldCount - 1; intIndex++)
            {
                CourseTextBox[intIndex].Text = CourseReader.GetValue(intIndex).ToString();
            }
        }
    }
}
```

图 5.94 三个方法的代码。

将执行六次以提取六条与课程相关的信息，包含课程名称、教室、学分、课程表、注册人数和 course_id。然后将检索到的信息分配给文本框数组中的每个文本框控件，这些信息将稍后在 CourseForm 中的该文本框控件中显示。course_id 是个例外，因为我们不需要在此应用程序中显示它。

- E. 对于 MapCourseTable() 方法，它将每个文本框控件分配给文本框数组中的匹配对象，以在它们之间建立正确的关系。

- F. 在 FillCourseReaderTextBox() 方法中，首先创建一个循环计数器 intIndex，它用于文本框对象数组的初始化循环以及稍后从 DataReader 检索数据的循环。

- G. 此循环用于初始化文本框对象数组。

- H. 执行 MapCourseTable() 方法，以在文本框控件和文本框数组之间建立正确的关系。

- I. 使用 while 循环和 for 循环从 DataReader 中逐个提取所有五条与课程相关的信息。Read() 方法用作 while 循环条件。A

