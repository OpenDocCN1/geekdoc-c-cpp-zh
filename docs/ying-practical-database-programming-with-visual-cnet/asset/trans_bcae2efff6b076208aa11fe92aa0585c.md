

## 5.15 为课程表单开发查询数据的代码

基于我们对课程表单功能的上述分析，当用户选择一个教师名称并单击“选择”按钮时，该教师教授的所有课程（基本上是所有 course_id）都应列在课程列表框中。要查看每个课程的详细信息，请从 CourseList 控件中单击 course_id，与所选 course_id 相关的所有详细信息都将显示在五个文本框控件中。代码分为两部分。第一部分是使用 TableAdapter 方法查询数据，第二部分是使用 LINQ 方法执行数据查询。

### 5.15.1 使用 TableAdapter 方法从课程表查询数据

打开 CourseForm 窗口，从“解决方案资源管理器”窗口中单击“查看代码”按钮以打开代码窗口。删除所有默认代码，并将代码输入到图 5.61 所示的 CourseForm_Load() 方法中。

这段代码很简单，没有技巧。Add 方法用于将所有教师名称添加到教师名称组合框中，并将两个方法添加到方法组合框中。将 SelectedIndex 属性重置为 0 是为了在项目运行时从组合框中选择第一个教师和第一个方法作为默认值。

通过从“解决方案资源管理器”窗口单击“查看设计器”按钮打开 CourseForm 窗口，然后双击“选择”按钮以打开其 Click 方法。将代码输入到图 5.62 所示的此方法中。

让我们看看这段代码是如何工作的。

- A. 根据位于命名空间 CSE_DEPTDataSetTableAdapters 中的 FacultyTableAdapter 类创建一个新的教师表适配器对象。我们需要此对象来访问教师表，以根据所选教师名称检索 faculty_id。

```
private void CourseForm_Load(object sender, EventArgs e)
{
    this.ComboName.Items.Add("Ying Bai");
    ComboName.Items.Add("Sathis Bhalla");
    ComboName.Items.Add("Black Anderson");
    ComboName.Items.Add("David Brown");
    ComboName.Items.Add("Jenny King");
    ComboName.Items.Add("Alice Brown");
    ComboName.Items.Add("Debby Angles");
    ComboName.Items.Add("John Smith");
    ComboMethod.SelectedIndex = 0;
    ComboMethod.Items.Add("TableAdapter Method");
    ComboMethod.Items.Add("LINQ & DataSet Method");
    this.ComboMethod.SelectedIndex = 0;
}
```

图 5.61 CourseForm_Load 方法的代码。

![](img/11be9e4dde15044cb2e8250d8afd8922_323_0.png)

图 5.62 选择按钮 Click 方法的代码。

- C. 如果返回的 faculty_id 不是空字符串，这意味着已获得有效的 faculty_id，那么我们可以继续基于此 faculty_id 执行以下教师课程查询。

- D. 如果用户选择了 LINQ to DataSet 方法来执行此查询，则将调用用户定义的方法 LINQtoDataSet() 来执行此数据操作。参数是我们上面第一次查询中获得的 faculty_id。

- E. 否则，用户选择了 TableAdapter 方法，我们在数据集设计器中构建的查询 FillByFacultyID() 将被调用，以使用动态参数 @Param1 填充我们数据集中的 Course 表，该参数现在被我们的实际参数 strFacultyID 替换。

- F. 要检查此填充是否成功，将检测 Course 表的 Count 属性。如果此属性重置为 0，这意味着没有任何数据填充到我们数据集中的 Course 表，则填充失败，并将显示一条警告消息要求用户处理此情况。否则，填充成功，所选教师教授的所有课程（基本上是所有 course id）都将填充到 Course 表中，并加载到课程表单的 Course ListBox 控件中。此外，Course ListBox 中所选 course_id 的详细课程信息（包括课程标题、课程安排、教室、学分和注册人数）将显示在五个文本框控件中，因为这五个文本框控件已绑定到 Course 表中的相关列。

- G. 如果返回的 faculty_id 是空字符串，这意味着无法从教师表中找到有效的 faculty_id，则将显示一条警告消息以指示此情况。

通过从“解决方案资源管理器”窗口单击“查看设计器”按钮返回到课程表单窗口，然后双击“返回”按钮以打开其 Click 方法，并将此 Hide() 的代码输入到此方法中。

就这样！使用 TableAdapter 的此数据查询代码已完成。接下来让我们处理使用 LINQ to dataset 方法的数据查询代码。

### 5.15.2 使用 LINQ 方法从课程表查询数据

在上一节中我们进行的代码中（请参阅图 5.62），如果用户从方法组合框中选择了 LINQ 方法，程序将被定向到 LINQtoDataSet() 方法。关于 LINQ to DataSet 之间的数据查询的详细讨论，请参阅第 4 章。在本节中，我们将开发代码以使用此方法从我们数据集中的 Course 表执行数据查询。

如果 CourseForm 的代码窗口未打开，请打开它，创建一个名为 LINQtoDataSet() 的新方法，并将图 5.63 所示的代码输入到此方法中。让我们看看这段代码是如何工作的。

- A. 首先，我们需要调用在第 5.14 节中构建的查询方法 FillByFacultyID()，以将数据库中 Course 表的课程数据加载到我们数据集中的 Course 表。此操作对我们的下一步操作（即从数据集中的 Course 表检索数据并将其显示在 CourseList 框中）至关重要且必要。

- B. 创建并执行了一个典型的 LINQ 查询结构，以检索所选教师的所有相关课程信息。courseinfo 是一个带有 var 数据类型的 C# 2008 隐式类型局部变量。C# 2008 将能够在看到它时自动将此 var 转换为任何合适的数据类型，在此示例中，它是 DataSet。使用迭代变量 ci 来遍历来自 Course 表的此查询结果。然后执行带有 WHERE 子句的类似 SQL SELECT 语句。

- C. foreach 循环用于从所选数据行 cRow 中提取每个列，该行是从我们从 LINQ 查询中获得的 courseinfo 中获取的。将每个列分配给关联的文本框，以在 CourseForm 窗口中显示它们。

此分配中存在一个技巧，即 foreach 循环的最后运行状态。当 foreach 循环完成时，存储在迭代变量 cRow（cRow.course）中的课程标题列将包含最后一个课程标题，即使我们想将第一个课程标题分配给此变量。为了避免此错误，第一个分配不得包含在此循环中。因此，我们应该注释掉第一个分配。但是，如何将课程标题列分配给 CourseForm 窗口中的 Course 文本框呢？当您从 CourseList 框中自动单击并选择所需的 course_id 时，此工作可以由 BindingSource 处理。

![](img/11be9e4dde15044cb2e8250d8afd8922_324_0.png)

图 5.63 LINQ to DataSet 方法的代码。

![](img/11be9e4dde15044cb2e8250d8afd8922_325_0.png)

图 5.64 课程表单的运行状态。

至此，我们已完成 CourseForm 的所有代码。现在让我们通过运行项目来测试我们的项目。单击“开始”按钮运行我们的项目。在登录表单中输入 ybai 和 rebak 作为用户名和密码，然后从选择组合框中选择课程信息，单击“确定”打开我们的课程表单，如图 5.64 所示。

在打开的 CourseForm 窗口中，选择默认教师名称 Ying Bai，单击“选择”按钮，将该教师教授的所有课程（course_id）加载并填充到我们数据集中的 Course 表以及此表单的 Course ListBox 中。填充的 course_id 显示在 Course ListBox 中，如图 5.64 所示。

现在让我们再进一步，只需从 Course ListBox 中单击 course_id。立即将显示所选课程的详细信息，包括课程、安排、教室、学分和注册人数，这些信息将显示在五个文本框控件中。这很合理，因为这五个文本框控件已绑定到我们数据集中课程表的五个关联列。当您从 Course ListBox 中单击一个 course_id 时，实际上您从 Course 表中选择并提取了一条课程记录。请回顾，在第 5.14 节执行此数据绑定时，Course ListBox 是通过使用 CourseBindingSource 绑定到我们数据集中的 Course 表的。对于所选课程记录，该记录的五个列已绑定到表单中的五个文本框控件，因此与这五个列相关的数据也将反映在这些五个文本框控件上。这些关系可以通过图 5.65 中的连接来表示和说明。

您可以尝试选择 LINQ to DataSet 方法来执行此数据查询，将获得相同的查询结果，且不会出现任何问题。这很有趣，不是吗？

是的！这是 Visual Studio 2008 提供的强大功能。通过使用这些设计工具和向导，在 Visual C# 2008 环境中开发专业的数据库编程非常容易，在 Windows 应用程序模板中开发数据库编程也很有趣。

