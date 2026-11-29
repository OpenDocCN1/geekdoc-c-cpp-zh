

- J. 如果此填充成功，Course 表的 Count 属性应大于 0，这意味着表中至少填充了一行。将使用已填充的表作为参数调用用户定义的方法 FillCourseTable()，以在 Course 窗体的 CourseList 框控件中填充 course_id。

- K. 否则，如果此 Count 等于 0，这意味着没有行或记录被填充到 Course 表中。将针对此情况显示一条错误消息。

- L. 将执行一些必要的清理工作，以释放此数据查询中使用的所有对象。

- M. 如果用户选择了 DataReader 方法，将调用 ExecuteReader() 方法对 Course 表执行只读操作。

- N. 如果 DataReader 的 HasRows 属性为 True，这意味着 DataReader 确实接收到了一些数据，将使用 DataReader 作为参数执行用户定义的方法 FillCourseReader()，以在 Course 窗体窗口的 CourseList 框控件中填充 course_id。

- O. 如果 HasRows 属性为 false，将显示一条错误消息。

- P. DataReader 对象在使用完毕后将被释放。

- Q. 如果用户选择 LINQ to DataSet 方法，首先需要清理 CourseList 控件，使其准备好填充 course_id。

- R. 然后需要通过执行 Fill() 方法构建一个新的 DataSet 对象，以在该新 DataSet 对象中填充 Course 表，因为我们需要此 DataSet 来执行 LINQ to DataSet 查询。

- S. 将创建并执行一个典型的 LINQ 查询结构，以检索所选 faculty_id 的所有相关 course_id。courseinfo 是一个带有 var 数据类型的 Visual C# 2008 隐式类型局部变量。Visual C# 2008 将能够自动将此 var 转换为任何合适的数据类型；在此示例中，它在看到时是一个集合。使用迭代变量 ci 来遍历来自 Course 表的此查询结果。然后使用 WHERE 子句执行类似的 SQL SELECT 语句。此结构的第一个关键点是运算符 AsEnumerable()。由于不同的数据库系统使用不同的集合和查询操作，必须将这些集合转换为 IEnumerable<T> 类型才能使用 LINQ 查询操作。LINQ 使用的一种特殊数据查询操作是标准查询运算符方法，可对 IEnumerable<T> 序列执行数据查询。如果没有此运算符，将遇到编译错误。第二个关键点是，必须使用显式转换 (string) 将 strFacultyID 转换为 string 对象，然后将其分配给 faculty_id 字段作为此查询的条件。

- T. 使用 foreach 循环从选定的数据行 cRow 中提取每个列，该行是从 LINQ 查询获得的 courseinfo 中获取的。然后，将每个列添加到 CourseForm 窗口的 CourseList 中以显示它们。由于我们使用的是未类型化的 DataSet，必须使用字段字符串和列名明确指示每个列的位置。

- U. 此 DataSet 的清理非常重要，如果没有此清理，大量重复的 course_id 序列将被添加到 CourseList 中。原因是，如果未清理 DataSet，则每次执行 Fill() 方法时，新的 course_id 列都将附加到 DataSet 中。

- V. 在退出此方法之前，将释放两个 Command 对象。

- W. 此代码非常重要，它用于从 CourseList 框中选择第一个 course_id 作为默认项，并且此代码可用于触发 CourseList_SelectedIndexChanged() 方法，以在五个文本框中显示所选 course_id 的详细信息。如果未选择此默认 course_id，则在首次执行 CourseList_SelectedIndexChanged() 方法时，将无法显示任何详细课程信息。

```
private void FillCourseTable(DataTable CourseTable)
{
    CourseList.Items.Clear();
    foreach (DataRow row in CourseTable.Rows)
    {
        CourseList.Items.Add(row[0]); //the 1st column is course_id - strCourse
    }
}

private void FillCourseReader(OleDbDataReader CourseReader)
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

图 5.92 两个用户定义方法的代码。

现在让我们来看看两个用户定义方法 FillCourseTable() 和 FillCourseReader() 的代码。这两个方法用于使用从 DataAdapter 或 DataReader 获取的查询数据来填充 Course 窗体上的 CourseList 框控件。这两个方法的详细代码如图 5.92 所示。

让我们看看这段代码是如何工作的。

- A. 在填充 CourseList 框之前，需要执行清理工作。此清理非常重要且必要，否则如果您忘记先清理，此列表框中将显示多个重复的 course_id。

- B. 使用 foreach 循环扫描已填充 Course 表的所有行。请回顾，我们从数据库的 Course 表中查询了六列，并将它们从第一列（即 course_id）开始填充到 DataSet 中的此 Course 表（请参阅 cmdSelect 按钮 Click 方法中定义的查询字符串 strCourse；参见图 5.91）。现在，我们需要从 Course 表返回的每一行中提取第一列——course_id（列索引 = 0）。然后使用 Add() 方法将每个 course_id 添加到 CourseList 控件中以显示它们。

- C. 对于 FillCourseReader() 方法，创建了一个局部字符串变量 strCourse，该变量可被视为中间变量，用于暂时保存从 Course 表查询的列。

- D. 在填充 CourseList 框之前，我们还需要清理它。

- E. 使用 while 循环检索每个第一列的数据 [GetString(0)]，其列索引为 0，数据值为 course_id。查询的数据首先分配给中间变量 strCourse，然后使用 Add() 方法将其添加到 CourseList 框中。

接下来我们需要处理 CourseList_SelectedIndexChanged() 方法的代码。此方法的功能是显示 CourseList 框中所选 course_id 相关的详细课程信息，包括 Course 窗体上 5 个文本框控件中的课程名称、教室、课程表、学分和注册人数。当用户单击 CourseList 框中的某个 course_id 时，可以触发此方法。

通过在“解决方案资源管理器”窗口中单击“查看设计器”按钮打开 Course 窗体窗口，然后双击 CourseList 框以打开其 CourseList_SelectedIndexChanged() 方法。将图 5.93 所示的代码输入此方法。此部分的代码段与我们为 cmdSelect 按钮 Click 方法所做的非常相似。

让我们看看这段代码是如何工作的。

- A. 查询字符串定义了包含详细课程信息的 6 个数据列。请注意，第一列是课程名称，列索引为 0，WHERE 子句的条件是 course_id。这是因为我们想要检索与所选 course_id 相关的所有课程信息，并将这些信息显示在 5 个文本框控件中。

- B. 此方法中使用的数据组件和对象在此处声明和创建，包括 CourseDataAdapter、Command、DataTable、DataReader 以及 LoginForm 类的一个实例。创建此新实例的目的是从 LoginForm 对象获取 Connection 对象，因为我们在该类中创建了数据库连接对象。

- C. Command 对象使用 Connection 对象、CommandType 和 CommandText 属性进行初始化。

- D. 动态参数 @Param1 被实际参数 CourseList.SelectedItem 替换，该参数将在项目运行时由用户从 CourseList 框中选择。

- E. 如果用户选择 DataAdapter 方法，则将构建的命令对象分配给 CourseDataAdapter 的 SelectCommand 属性，并使用 Course 表作为参数执行 Fill() 方法以填充 Course 表。

- F. 如果此填充成功（可以通过检查 DataTable 的 Count 属性来检测），则查询的数据已存储在 Course 表中。接下来，将使用 DataTable 作为参数执行 FillCourseTextBox() 方法，以填充 Course 窗体窗口中的五个文本框控件。

- G. 否则，如果此填充失败，将显示一条错误消息。

- H. 将执行清理工作以释放此部分使用的对象，包括 DataTable 和 CourseDataAdapter。

- I. 如果用户选择 DataReader 方法，将执行 ExecuteReader() 方法以执行只读操作，从 CourseList 框中检索与所选 course_id 相关的信息。

- J. 如果此只读操作成功，DataReader 的 HasRows 属性将为 True，将调用方法 FillCourseReaderTextBox() 以填充 Course 窗体窗口中的五个文本框控件。

- K. 如果此只读操作失败，将显示一条错误消息。

- L. 将执行清理工作以释放此数据查询中使用的 DataReader 对象。

