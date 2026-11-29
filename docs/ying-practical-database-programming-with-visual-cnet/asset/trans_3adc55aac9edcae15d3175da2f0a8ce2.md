

```csharp
private void cmdSelect_Click(object sender, EventArgs e)
{
    string cmdString = "Faculty_Course.SelectFacultyCourse";
    OracleParameter paramFacultyName = new OracleParameter();
    OracleParameter paramFacultyCourse = new OracleParameter();
    OracleParameter paramCourseName = new OracleParameter();
    OracleCommand oraCommand = new OracleCommand(cmdString);
    OracleDataAdapter oraAdapter = new OracleDataAdapter();
    DataTable oraDataTable = new DataTable();
    OracleDataReader oraDataReader;
    List<FacultyCourse> oraListFacultyCourse = new List<FacultyCourse>();
    log4net.ILog log = log4net.LogManager.GetLogger(typeof(Form));
    paramFacultyName.ParameterName = "FacultyName";
    paramFacultyName.OracleType = OracleType.VarChar;
    paramFacultyName.Direction = ParameterDirection.Input;
    paramFacultyCourse.ParameterName = "FacultyCourse";
    paramFacultyCourse.OracleType = OracleType.Cursor;
    paramFacultyCourse.Direction = ParameterDirection.Output;
    oraCommand.CommandType = CommandType.StoredProcedure;
    oraCommand.CommandText = cmdString;
    oraCommand.Parameters.Add(paramFacultyName);
    oraCommand.Parameters.Add(paramFacultyCourse);
    oraCommand.Connection = oraConnection;
    if (ComboMethod.Text == "DataAdapter Method")
    {
        ComboDataAdapter.SelectCommand = oraCommand;
        CourseDataAdapter.Fill(oraDataTable);
        if (oraDataTable.Rows.Count > 0)
        FillCourseTable(oraDataTable);
        else
        {
        MessageBox.Show("No matched course found!");
        oraDataTable.Dispose();
        CourseDataAdapter.Dispose();
        }
    }
    else if (ComboMethod.Text == "DataReader Method")
    {
        oraDataReader = oraCommand.ExecuteReader();
        if (oraDataReader.HasRows == true)
        FillCourseReader(oraDataReader);
        else
        MessageBox.Show("No matched course found!");
        oraDataReader.Close();
    }
    else //LINQ to DataSet Method is selected...
    {
        CourseDataAdapter.SelectCommand = oraCommand;
        CourseDataAdapter.Fill(ds, "Course");
        var coursenfo = (from c in ds.Tables["Course"].AsEnumerable()
        select c);
        CourseList.Items.Clear();
        foreach (var Row in coursenfo)
        {
        CourseList.Items.Add(Row.Field<string>("course_id"));
        }
        ds.Clear();
    }
    CourseList.SelectedIndex = 0;
}
```

Figure 5.182 Select 按钮 Click 方法的代码。

- B. 执行此查询所用的所有数据组件在此处声明和创建。首先，创建了两个 Oracle Parameter 对象：paramFacultyName 和 paramFacultyCourse。这两个 Parameter 对象将被传递到调用的包中，它们分别用作输入参数和输出参数。此处还创建了一些其他组件，例如 DataAdapter、Command、DataTable 和 DataReader。

- C. 此处初始化第一个 Parameter 对象。参数名 FacultyName 和数据类型 VARCHAR2 必须与我们在 Oracle Database 10g XE R2 中创建此存储过程时使用的名称和数据类型完全一致。该参数的值应等于在 Visual C# .NET 的 Course 窗体窗口中从教师名称组合框 (ComboName.Text) 选择的名称。

- D. 第二个参数也使用关联的参数名和数据类型进行初始化。一个重要点是，第二个参数是输出参数，其数据类型为 cursor，且该参数的传输方向为输出。因此，必须通过向该 Parameter 对象的 Direction 属性赋值 Output 来明确指明。否则，存储过程调用可能会遇到错误，且此错误难以调试。

- E. 通过赋值关联属性（如 Connection、CommandType 和 CommandText）来初始化 Command 对象。CommandType 必须为 StoredProcedure，CommandText 应为我们在此方法开头声明的查询字符串（步骤 A）。

- F. 将两个已初始化的 Parameter 对象添加到 Command 对象中，即将它们添加到 Command 对象的 Parameters 集合属性中。

- G. 如果用户选择了 DataAdapter 方法，则将已初始化的 Command 对象赋值给 DataAdapter 的 SelectCommand 属性，并执行 Fill() 方法以填充 Course 表。基本上，只有在此刻，我们开发的 Oracle 包才会被调用并执行两个查询。如果此填充成功，返回的列应存储在 Course 数据表中。

- H. 如果 Course 表的 Count 属性大于 0，表示至少有一行被填充到表中，则会调用用户定义的方法 FillCourseTable()，将查询到的 course_id 填充到课程窗体窗口的 CourseList 框中。否则，将显示一条错误消息以指示填充失败。

- I. 执行一些清理工作以释放此查询使用的某些数据对象。

- J. 如果用户选择了 DataReader 方法，则执行 ExecuteReader() 方法以调用 DataReader 检索所需列并将返回结果存储到 DataReader 中。如果属性 HasRows 为 true，表示 DataReader 确实读回了一些行，则会调用用户定义的方法 FillCourseReader()，使用读取的行填充课程窗体窗口中的 CourseList 框。否则，将显示一条错误消息。

- K. 执行另一项清理工作以释放此查询使用的 DataReader。

- L. 如果用户选择了 LINQ to DataSet 方法，则将已初始化的 Command 对象赋值给 DataAdapter 的 SelectCommand 属性，并执行 Fill() 方法以使用存储过程初始化 DataSet。此操作不仅会填充 Course 表，还会填充 Faculty 表，因为我们在上面构建的包中包含两个查询操作。

- M. 创建并执行了一个典型的 LINQ 查询结构，以从 Course 表中检索所有 course_id。courseinfo 是一个 Visual C# 2008 隐式类型的局部变量，其数据类型为 var。Visual C# 2008 将能够自动将此 var 转换为任何合适的数据类型。在此情况下，它是一个集合。使用迭代变量 ci 遍历来自 Course 表的此查询结果。然后执行一个不带 WHERE 子句的类似 SQL SELECT 语句。这样做的原因是，我们已通过将输入参数和输出参数都分配给 Parameters 集合来构建 Command 对象 oraCommand。因此，此处无需使用任何其他 () 条件。此结构的另一个关键点是运算符 AsEnumerable()。由于不同的数据库系统使用不同的集合和查询运算符，必须将这些集合转换为 IEnumerable<T> 类型才能使用 LINQ 技术，因为 LINQ 中的所有数据操作都使用可对 IEnumerable<T> 序列执行复杂数据查询的标准查询运算符。如果没有此运算符，将会遇到编译错误。

- N. 清理 CourseList 框，以便为所选教师添加和显示所有 course_id。此代码非常重要且必不可少。如果没有此行，重复的 course_id 将被添加并显示在此 CourseList 框中。

- O. 使用 foreach 循环从选定的结果 Row 中提取每个 course_id，该 Row 是从 LINQ 查询获得的 courseinfo 中获取的。然后，将每个 course_id 添加到 CourseForm 窗口中的 CourseList 框以显示它们。由于我们使用的是非类型化的 DataSet，必须使用 field<string> 和列名明确指示每个列的位置。

- P. 此查询后清理 DataSet。此操作非常重要且必不可少。如果没有此行，由于多个重复的查询结果将被填充到 DataSet（即 Course 表）中，因此会向 CourseList 框添加并显示多个重复的 course_ids。

- Q. 此语句非常重要，用于在打开 Course 窗体时将 CourseList 框中的第一个 course_id 选为默认课程。更重要的是，此命令可作为触发事件来触发 CourseList 框的 SelectedIndexChanged 方法，以显示与该默认 course_id 相关的详细信息。该方法的代码是我们的下一项工作。

FillCourseTable() 和 Back 按钮 Click 方法的代码与此项目中使用的任何对象无关。因此，无需进行任何代码修改。用户定义的方法 FillCourseReader() 只需要进行一处小修改，即将形式参数的类型更改为 OracleDataReader，因为现在我们使用的是 Oracle 数据提供程序。方法 FillCourseTable() 和 FillCourseReader() 的详细说明可在图 5.92 中找到。为方便起见，我们在此再次列出带有一些说明的代码片段，如图 5.183 所示。

让我们看看这段代码是如何工作的。

- A. 在填充 CourseList 框之前，需要执行一项清理工作。此清理非常重要。否则，如果您忘记先清理它，多个重复的 course_ids 将被添加并显示在此列表框中。

- B. 使用 foreach 循环扫描填充的 Course 表的所有行。请回顾，我们已将数据库中 Course 表的 6 列数据填充到 DataTable 对象中的此 Course 表，从第一列 course_id 和第二列 course 开始。现在，我们需要为 Course 表返回的每一行或记录提取第一列 course_id（列索引 = 0）。然后，使用 ListBox 控件的 Add() 方法将每个检索到的 course_id 添加到 CourseList 框中。

- C. 对于 FillCourseReader() 方法，传递参数的数据类型是 OracleDataReader，因为我们使用 Oracle 数据库作为数据源。

- D. 创建一个局部字符串变量 strCourse，该变量可被视为用于临时保存从 Course 表查询到的数据的中间变量。

