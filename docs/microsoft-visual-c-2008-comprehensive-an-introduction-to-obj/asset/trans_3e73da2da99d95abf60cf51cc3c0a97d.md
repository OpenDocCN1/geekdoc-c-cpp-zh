

图 14-14 显示了一个名为 StudentsDemo 的新 Windows 窗体项目，其中仅执行了这两个步骤。本章前面图 14-5 和 14-6 中所示的 Cartman College 数据库已添加到项目中。可以在窗体上看到数据网格。在屏幕右侧，解决方案资源管理器包含 CartmanCollege 数据库。在右下角的数据源窗口中，可以看到 cartmanCollegeDataSet 只包含一个名为 tblStudents 的表。屏幕底部显示了几个对象的图标，这些对象在添加数据源并将表拖放到窗体上时自动添加到了项目中。这些包括：

- cartmanCollegeDataSet
- tblStudentsBindingSource
- tblStudentsTableAdapter
- tblAdapterManager
- tblStudentsBindingNavigator

![](img/eb7f478c8faf5839c481ed4df6f56c8b_667_0.png)

图 14-14 已添加数据源并将表拖放到窗体上的项目

查看图 14-14 中窗体背后的代码时，可以看到 Form1_Load() 方法中添加了一条注释和一条语句，该方法在 Windows 应用程序启动并初始化主窗体时执行。图 14-15 显示了该方法。

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    // TODO: This line of code loads data
    // into the 'cartmanCollegeDataSet.tblStudents' table.
    // You can move, or remove it, as needed.

    this.tblStudentsTableAdapter.Fill
    (this.cartmanCollegeDataSet.tblStudents);
}
```

图 14-15 将 CartmanCollege 数据库添加到窗体后，Form1_Load() 方法中自动生成的代码

Form1_Load() 方法中的注释表明，您可以移动 Fill() 方法语句或将其删除。Fill() 方法使用 cartmanCollegeDataSet 中 tblStudents 的数据填充表适配器。

当您执行包含图 14-15 中方法的程序时，数据库中 tblStudents 的数据会加载到窗体中，如图 14-16 所示。存放数据的网格不够宽，无法显示每条记录中的所有字段，但如果您将该图与图 14-6 进行比较，应该能够确认公开的数据来自数据库。

> **注意**
> 如果您搜索项目中的代码，将找到 18 处对 cartmanCollegeDataSet 的引用。当您将数据添加到项目并将表添加到窗体时，所有这些代码都会自动生成，从而为您节省了许多出错的机会。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_668_0.png)

图 14-16 包含已加载数据的窗体

您可以返回设计视图并增大窗体和网格的大小，以使显示更易于阅读。图 14-17 显示了较大的视图，您可以在其中看到所有数据。在图 14-17 中，请注意窗体顶部自动为您提供的控件。您可以使用这些控件浏览记录、添加新记录、删除当前记录并保存更改。当您退出程序并重新启动它时，对数据的更改将被保留。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_669_0.png)

图 14-17 包含已加载数据的较大窗体

窗体加载时，您无需将数据加载到查看网格中。例如，您可以向窗体添加一个按钮，并将 Fill() 语句移动到按钮的 Click() 方法中。然后，当窗体加载时，将不显示任何数据，但在用户单击按钮后，数据将填充表。

## C# 中从 Access 数据库检索数据：两真一假

1. 要将数据库表添加到 Windows 窗体项目中，必须添加数据源并将表拖放到窗体上。
2. 在 IDE 中将数据库添加到 Windows 窗体项目后，您的程序可以将数据库的数据加载到网格中。
3. 在 IDE 中将数据库添加到 Windows 窗体项目后，必须在主窗体加载时在网格中查看数据。

错误的陈述是 3。窗体加载时，您无需将数据加载到查看窗体的网格中。例如，您可以向窗体添加一个按钮，当您单击按钮时。

## 将 LINQ 查询与 Access 数据库表一起使用

您不需要使用数据网格来查看数据库记录。您也不需要查看数据库表中的所有记录或查看每条记录的所有字段。相反，您可以使用 LINQ 查询在满足特定条件时从表中选择一组数据。例如，图 14-18 显示了一个 `button1_Click()` 方法，可用于将列表框填充为仅包含 GPA 大于 3.0 的学生的姓氏。图中阴影代码是图 14-12 中与数组一起使用的阴影代码的副本。此方法不使用 `Console.WriteLine()` 来显示学生，而是将它们添加到名为 `listBox1` 的 `ListBox` 中。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    const double CUTOFF = 3.0;
    this.tblStudentsTableAdapter.Fill
    (this.cartmanCollegeDataSet.tblStudents);
    var goodStudents =
    from s in this.cartmanCollegeDataSet.tblStudents
    where s.GradePointAverage > CUTOFF
    select s;
    foreach (var s in goodStudents)
    listBox1.Items.Add(s.LastName);
}
```

图 14-18 使用 ListBox 显示高 GPA 学生姓氏的 `button1_Click()` 方法

> **注意**
> 图 14-18 中的方法是名为 StudentsDemo2 的项目的一部分，该项目可在您的学生磁盘上找到。

> **注意**
> 在完成的项目中，您可能希望更改 `button1` 和 `listBox1` 的 `Name` 属性，以更好地反映其用途。但是，此示例对项目进行了尽可能少的更改，以便您能够更快地自行复制结果。

> **注意**
> `from...where...select` 组合是一条语句。按照惯例，其各部分为清晰起见分行编写，但这不是必需的。但是，请注意，在整个语句完成之前不要使用分号。

在图 14-18 的示例中，`goodStudents` 是高 GPA 学生的隐式类型集合。在此情况下，`goodStudents` 的类型如下（其中 `StudentsDemo2` 是当前项目的名称）：

```
System.Data.EnumerableRowCollection<StudentsDemo2.cartmanCollegeDataSet.tblStudentsRow>
```

这意味着 `goodStudents` 是 `tblStudents` 数据库表中行的集合。但是，使用 `var` 并让类型推断比使用这个冗长的类型名称更容易。

假设您启动一个 C# Windows 窗体项目并执行以下步骤：

- 将 CartmanCollege 数据库的 tblStudents 表添加到项目中。
- 从窗体中删除自动添加的网格。
- 将按钮拖放到窗体上并更改其 Text 属性。
- 将 ListBox 拖放到窗体上。
- 添加图 14-18 中的 button1_Click() 方法。

当您执行程序并单击按钮时，图 14-19 显示了结果。尽管表中存储了 10 条学生记录，但图中仅列出了 GPA 值超过 3.0 的五名学生的姓氏。您可以通过参考图 14-6 中的完整列表来确认这些是正确的学生。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_671_0.png)

图 14-19 执行包含图 14-18 中方法的程序

在图 14-18 的方法中，goodStudents 是从 CartmanCollege 数据库的 tblStudents 表中收集的学生记录集合，如 from 子句所示。where 子句指定选择条件——GPA 大于 CUTOFF。select 子句指示要选择的内容——一条记录。方法中阴影部分后面的 foreach 语句选择集合中的每条记录，并将其 LastName 字段添加到 ListBox。

作为图 14-18 中代码的替代方案，您可以创建姓氏集合，而不是记录集合。图 14-20 显示了一个示例，其中仅选择姓氏以添加到集合中（请参见图中第一个阴影表达式）。也就是说，在此示例中，goodStudents 是字符串集合，而不是记录集合。在第二个表达式中将每个 s 添加到 ListBox 时，添加的是字符串。换句话说，在此示例中，您不编写 s.LastName，因为每个 s 都是一个姓氏。结果与图 14-19 中显示的结果相同。

