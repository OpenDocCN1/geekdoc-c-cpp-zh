

```csharp
SQLSelectROObject.StudentForm cmdSelect_Click()
private void cmdSelect_Click(object sender, EventArgs e)
{
    string strStudent = "dbo.StudentInfo";
    string strStudentCourse = "dbo.StudentCourseInfo";
    SqlDataAdapter StudentDataAdapter = new SqlDataAdapter();
    SqlDataAdapter StudentCourseDataAdapter = new SqlDataAdapter();
    SqlCommand sqlCommand = new SqlCommand();
    SqlCommand sqlCommandStudentCourse = new SqlCommand();
    DataTable sqlStudentTable = new DataTable();
    DataTable sqlStudentCourseTable = new DataTable();
    SqlDataReader sqlStudentReader;
    SqlDataReader sqlStudentCourseReader;
    string strName = string.Empty;

    if (FindName(ComboName.Text))
    {
        MessageBox.Show("No Matched Student's Image Found!");
    }
    BuildCommand(ref sqlCommand, strStudent);
    sqlCommand.Parameters.Add("@StudentName", SqlDbType.Char).Value = ComboName.Text;
    StudentDataAdapter.SelectCommand = sqlCommand;
    FillMethod(TableName == "DataTable" ? sqlStudentTable : sqlStudentCourseTable);
    if (TableName == "DataTable")
    {
        StudentDataAdapter.Fill(sqlStudentTable);
        if (sqlStudentTable.Rows.Count > 0)
        {
            FillTextBox(sqlStudentTable);
        }
        else
        {
            MessageBox.Show("No matched student found!");
            BuildCommand(ref sqlCommandStudentCourse, strStudentCourse);
            sqlCommandStudentCourse.Parameters.Add("@StudentID", SqlDbType.Char).Value = txtID.Text;
            StudentCourseDataAdapter.SelectCommand = sqlCommandStudentCourse;
            sqlStudentCourseTable.Fill(sqlStudentCourseTable);
            if (FillList(sqlStudentCourseTable) == 0)
            {
                MessageBox.Show("No matched course_id found!");
            }
        }
    }
    else //DataReader Method is selected
    {
        sqlStudentReader = sqlCommand.ExecuteReader();
        if (sqlStudentReader.HasRows == true)
        {
            FillStudentReader(sqlStudentReader);
        }
        else
        {
            MessageBox.Show("No matched student found!");
            BuildCommand(ref sqlCommandStudentCourse, strStudentCourse);
            sqlCommandStudentCourse.Parameters.Add("@StudentID", SqlDbType.Char).Value = txtID.Text;
            StudentCourseDataAdapter.SelectCommand = sqlCommandStudentCourse;
            if (sqlStudentCourseReader.HasRows == true)
            {
                FillCourseReader(sqlStudentCourseReader);
            }
            else
            {
                MessageBox.Show("No matched course_id found!");
                sqlStudentReader.Close();
                sqlStudentCourseReader.Close();
            }
        }
    }
    sqlStudentTable.Dispose();
    sqlStudentCourseTable.Dispose();
    StudentDataAdapter.Dispose();
    StudentCourseDataAdapter.Dispose();
    sqlCommand.Dispose();
    sqlCommandStudentCourse.Dispose();
}
```

这是Command类的属性，在存储过程执行之前使用Add()方法。已初始化的Command对象sqlCmdStudent被分配给DataAdapter的SelectCommand属性，以便在下一步中使用。

- E. 如果用户选择了DataAdapter方法，将调用DataAdapter的Fill()方法来填充Student表，这实际上会调用我们的第一个存储过程来填充Student表。

- G. 如果此调用成功，Count属性应大于0，这意味着至少有一行被填充到Student表中，并且将调用用户定义的方法FillStudentTextBox()，以使用存储过程检索的六个列来填充Student窗体中的六个文本框。否则，如果此调用失败，将显示错误消息。

- H. 将再次调用用户定义的方法BuildCommand()来初始化我们的第二个Command对象sqlCmdStudentCourse。要分配给Command对象属性的值为：

  - • CommandType = CommandType.StoredProcedure

  - • CommandText = "dbo.StudentCourseInfo"

CommandText的内容必须与我们上面开发的存储过程的名称相等。

- I. 存储过程dbo.StudentCourseInfo的唯一输入参数是StudentID，它是从第一个存储过程的调用中获得的，并存储在学生ID文本框txtID中。此动态参数必须在存储过程执行之前，使用Add()方法添加到Command类属性的Parameters集合中。已初始化的Command对象sqlCmdStudentCourse被分配给另一个DataAdapter的SelectCommand属性，以便在下一步中使用。

- J. 将调用DataAdapter的Fill()方法来填充StudentCourse表，这会调用我们的第二个存储过程来填充StudentCourse表。

- K. 如果此调用成功，Count属性应大于0，这意味着至少有一行被填充到StudentCourse表中，并且将调用用户定义的方法FillCourseList()，以使用存储过程检索的所有课程（course_id）填充Student窗体中的CourseList列表框。否则，如果此调用失败，将显示错误消息。

- L. 如果用户选择了DataReader方法，将调用ExecuteReader()方法来检索与所选学生相关的所有信息，并将其分配给sqlStudentReader对象。

- M. 如果此方法成功执行，这意味着至少有一行数据被读取并分配给DataReader，HasRows属性应为true，并且将执行用户定义的方法FillStudentReader()，以将相关信息填充到Student窗体中的六个文本框中。

- N. 否则，将显示错误消息以指示此情况。

- O. 将调用BuildCommand()方法，使用我们的第二个存储过程构建StudentCourse Command对象。此存储过程的唯一输入参数是StudentID，它被添加到Command对象属性的Parameters集合中。完成的Command对象被分配给StudentCourse DataAdapter的SelectCommand属性。

- P. 将调用ExecuteReader()方法来运行我们的第二个存储过程，以读取所选学生所修的所有课程，并将其分配给StudentCourse DataReader对象。

- Q. 如果方法ExecuteReader()成功运行，DataReader对象的HasRows属性应为true，将执行用户定义的方法FillCourseReader()，以将所有课程（course_id）填充到CourseList列表框中。否则，如果此方法失败，将显示错误消息。

- R. 在退出此方法之前，将释放两个学生DataReader对象。

- S. 将执行清理工作以释放此方法中使用的所有其他数据对象。

方法FillName()的代码与我们在第5.18.5.2节中为同一方法开发的代码相同。请参阅图5.99以获取此编码的详细信息。

为了从此子例程中获取正确的学生图像文件，请注意，您必须将所有学生的图像文件存储在Visual C# 2008项目可执行文件所在的文件夹中。在我们的应用程序中，此文件夹是C:\\Book\\Chapter 5\\SQLSelectROObject\\bin\\Debug。如果您将这些学生的图像文件放在另一个文件夹中，则必须提供完整名称（包括驱动器名称、路径和图像文件名）才能访问该学生的图像文件，并将其分配给此方法中的返回字符串变量strName。BuildCommand()方法的代码如图5.131所示。

此代码简单明了，易于理解。首先，创建一个新的LogInForm实例，并调用getLogInForm()方法来获取全局连接对象，并将其分配给Connection对象的Connection属性。然后，通过将CommandType和CommandText等相关属性分配给它来初始化Command对象。关键点是，分配给CommandType的值必须是StoredProcedure，分配给CommandText的值必须等于我们在上一节中开发的存储过程的名称。

方法FillStudentTextBox()、MapStudentTextBox()和FillCourseList()的代码如图5.132所示。总共需要六个选定学生的信息，因此使用了一个包含六个文本框的数组StudentTextBox[5]（索引从0开始）。

在方法FillStudentTextBox()中，使用双重foreach循环从返回的行中检索每个查询列。由于我们只从Student表中检索回一行数据，外层循环只执行一次。每个获取的列都分配给关联的文本框以在Student窗体中显示。该方法

![](img/11be9e4dde15044cb2e8250d8afd8922_403_0.png)

图5.131 BuildCommand方法的代码。

