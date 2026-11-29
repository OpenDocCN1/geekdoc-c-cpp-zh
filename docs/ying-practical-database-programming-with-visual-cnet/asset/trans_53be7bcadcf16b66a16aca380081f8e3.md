

```csharp
private void FillCourseTable(DataTable CourseTable)
{
    CourseList.Items.Clear();
    foreach (DataRow row in CourseTable.Rows)
    {
        CourseList.Items.Add(row[0]); //the 1st column is course_id - cmdString
    }
}

private void FillCourseReader(OracleDataReader CourseReader)
{
    string strCourse = string.Empty;
    CourseList.Items.Clear();
    while (CourseReader.Read())
    {
        strCourse = CourseReader.GetString(0); //the 1st column is course_id
        CourseList.Items.Add(strCourse);
    }
}
```

图 5.183 FillCourseTable 和 FillCourseReader 方法的代码。

- E. 同样，在填充之前我们需要清理 CourseList 框。

- F. 使用循环来检索每个第一列的数据（GetString(0)），其列索引为 0，数据值为 course_id。查询到的数据首先被赋值给中间变量 strCourse，然后通过 Add() 方法添加到 CourseList 框中。

接下来我们需要处理 CourseList_SelectedIndexChanged() 方法的代码。该方法代码的功能是在用户从 CourseList 框中点击某个 course_id 时，显示用户所选 course_id 的详细课程信息，例如课程标题、课程学分、教室、课程安排和注册人数。Course 窗体中的五个文本框控件用于存储和显示详细课程信息。

现在让我们开始为该方法编写代码。打开 Course 窗体窗口，双击 CourseList 框（列表框内的任意位置）以打开此方法。将图 5.184 中显示的代码输入此方法。此方法仅使用 DataAdapter 查询方法。让我们来看看这段代码，了解它的工作原理。

- A. 首先声明查询字符串，我们需要从 Course 表中检索六列。事实上，我们已经在 Select 按钮方法的上一次查询中获取了 course_id。但是，为了保持代码整洁，我们仍然从此查询中检索该列。一个名为 courseid 的参数作为动态参数被分配给 course_id 列作为我们的查询条件。你需要注意，Oracle 中动态参数的赋值运算符是等号加上冒号。

- B. 此处声明了执行此查询所使用的所有数据组件，例如 DataAdapter、Command 对象和 DataTable 对象。由于我们使用 Oracle 数据组件来执行此查询，因此需要在这些对象前加上 Oracle 关键字。LogInForm 类的新实例用于允许我们访问和使用该类中定义的全局连接对象。

- C. 通过为其分配 Connection、CommandType 和 CommandText 等关联属性来初始化 Command 对象。

```csharp
private void CourseList_SelectedIndexChanged(object sender, EventArgs e)
{
    string cmdString = "SELECT course, credit, classroom, schedule, enrolment, course_id FROM Course ";
    cmdString += "WHERE course_id = :courseid";
    OracleDataAdapter CourseDataAdapter = new OracleDataAdapter();
    CourseDataAdapter.SelectCommand = new OracleCommand();
    OracleCommand oraCommand = new OracleCommand();
    DataTable oraDataTable = new DataTable();
    LoginForm logForm = new LoginForm();
    logForm = logForm.getLogInForm();
    oraCommand.Connection = logForm.oraConnection;
    oraCommand.CommandText = cmdString;
    oraCommand.CommandType = CommandType.Text;
    oraCommand.Parameters.Add("courseid", OracleType.Char).Value = CourseList.SelectedItem;
    CourseDataAdapter.SelectCommand = oraCommand;
    CourseDataAdapter.Fill(oraDataTable);
    if (oraDataTable.Rows.Count > 0)
        FillCourseTextBox(oraDataTable);
    else
        MessageBox.Show("No matched course information found!");
    oraDataTable.Dispose();
    oraCommand.Dispose();
    CourseDataAdapter.Dispose();
}
```

图 5.184 SelectedIndexChanged 方法的代码。

- D. 动态参数 courseid 通过 Add() 方法添加到 Command 对象的属性 Parameters 集合中。该参数的实际值是用户从 CourseList 框中选择的 course_id。

- E. DataAdapter 的 SelectCommand 属性被分配给已初始化的 Command 对象，并执行 Fill() 方法以填充课程表。

- F. 如果返回的数据表的 Count 属性大于 0，这意味着至少有一行被填充到表中，则调用 FillCourseTextBox() 方法用检索到的六列填充五个文本框控件。否则，如果填充失败，将显示一条错误消息。

- G. 此处执行一些清理工作以释放此填充表操作中使用的所有对象。

两个用户定义的方法 FillCourseTextBox() 和 MapCourseTable() 与本项目中使用的任何对象都无关。因此，无需对它们进行代码修改。有关这两个方法的详细逐行说明，请参阅第 5.18.4 节中的图 5.94。

Back 按钮 Click 方法的代码很简单。打开此方法，将 this.Hide(); 输入此方法。就这些！

在运行项目以测试我们的代码之前，我们需要将所有教师图像文件复制到 Visual C# 可执行文件所在的文件夹中。在此应用程序中，它是项目的 Debug 文件夹。在我们的情况中，该文件夹位于 C:\Book6\Chapter 5\OraSelectRTOObject\bin\Debug。

现在让我们启动此项目以测试我们为 Course 窗体开发的代码。单击 Debug|Start Debugging 按钮以运行项目。为 Login 窗体输入合适的用户名和密码，例如 jhenry 和 test，然后从 Selection 窗体窗口中选择 Course Information 项以打开 Course 窗体。从 Faculty Name 组合框中选择所需的教师姓名，并单击 Select 按钮，以在 CourseList 框中列出该教师教授的所有课程。然后从 CourseList 框中单击每个 course_id 项，所选 course_id 相关的详细课程信息将显示在此窗体的五个文本框控件中，如图 5.185 所示。

![](img/11be9e4dde15044cb2e8250d8afd8922_459_0.png)

图 5.185 Course 窗体的运行状态。

你可以尝试使用不同的方法与不同的教师成员执行此查询。我们的代码成功了！

至此，我们完成了本项目的所有代码。至于 Student 窗体的代码，我们更愿意将这项工作留给学生作为他们的家庭作业。名为 XEOracleSelectRObject 的完整项目可以在附带的 ftp 站点（参见第 1 章）上位于 DBProjects (Chapter 5) 文件夹中找到。

## 5.21 章节摘要

本章的主要主题是通过使用不同方法在 Visual C#.NET 2008 环境中开发专业的数据驱动应用程序。数据查询是本章的主要主题。
第一种方法是利用 Visual Studio.NET 2008 和 ADO.NET 提供的设计工具和向导来构建简单但功能强大的数据查询项目。第二种方法是使用运行时对象方法来构建可移植的数据查询项目。第三种方法是使用 LINQ to DataSet 和 LINQ to SQL 来简化数据查询并提高查询效率。
相比之下，第一种方法很简单，对于 Visual C# 和数据库的初学者来说，很容易理解和学习。该方法利用 Visual Studio.NET 2008 和 ADO.NET 提供的许多强大工具和向导来简化编码过程，当用户使用这些工具和向导执行添加新数据源、创建数据绑定和连接到所选数据源等数据操作时，大部分代码由 .NET Framework 3.5 和 Visual C#.NET 2008 自动生成。这种方法的缺点是，大量编码工作由系统在屏幕后执行。因此，很难让用户清楚了解这些工具和向导背后实际发生了什么。大部分代码由系统自动在特定位置生成。因此，不容易将这些代码翻译并在其他平台上执行。

第二种方法，即运行时对象，允许用户在项目运行后动态创建所有数据相关对象并执行相关数据操作。由于所有对象都由代码生成，因此在其他平台上翻译和执行此类项目非常容易。这种方法为用户提供了清晰的视图，并使用户能够根据自己的想法和感觉，通过代码全面而详细地了解如何控制项目的方向。这种方法的缺点是，大量代码可能会使项目变得复杂，初学者难以接受。

第三种方法，即 LINQ to DataSet 和 LINQ to SQL，是一种最新的方法，该技术随 Microsoft Visual Studio.NET 2008 一起发布。使用此技术可以显著简化编码过程，并大大提高查询效率。通过比较本章中一些项目开发的代码，可以发现这些优势。

本章讨论了三种数据库：Microsoft Access、SQL Server 和 Oracle。每个数据库都通过一个真实示例项目进行了详细说明。每个项目都使用三种不同的数据查询方法：DataAdapter 方法、运行时对象方法和 LINQ to DataSet 或 LINQ to SQL。为每个示例项目提供了逐行说明。读者在完成本章后，将能够掌握开发专业数据查询应用程序的扎实知识和实践经验。

完成本章第一部分后，你应该能够：

- 使用 Visual Studio.NET 2008 和 ADO.NET 提供的工具和向导，开发简单但功能强大的数据驱动应用程序，以在 Microsoft Access 2007、SQL Server 2005 和 Oracle 数据库上执行数据查询。
- 使用 OleDbConnection、SqlConnection 或 OracleConnection 类连接到 Microsoft Access 2007、SQL Server 2005 Express 和 Oracle 10g XE 数据库。
- 使用两种方法将数据绑定到 DataGridView。
- 使用 OleDbCommand、SqlCommand 和 OracleCommand 类使用动态参数向三种数据库执行数据查询。
- 使用 OleDbDataAdapter 使用三种数据库填充 DataSet 和 DataTable 对象。
- 使用 OleDbDataReader 类使用三种数据库查询和处理数据。
- 使用 LINQ to DataSet 简化数据查询过程并提高数据查询效率。
- 为 OleDbCommand 对象设置属性，为三种数据库构建所需的查询字符串。

完成本章第二部分后，你应该能够：

- 使用运行时对象开发专业的数据驱动应用程序，以在 Microsoft Access 2007、SQL Server 2005 和 Oracle 数据库上执行数据查询。

