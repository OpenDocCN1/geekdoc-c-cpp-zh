

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_752_0.png)

图 15-15 数据库文件已添加到项目

将数据库表添加到项目后，您可以执行图 15-16 左侧所示的程序。数据库中的数据将出现在网格中，并出现滚动条，以便您导航查看不适合的行和列。如果您希望在程序再次执行时一次查看更多列和行，可以关闭窗体，返回到 IDE，并调整窗体和 DataGridView 的大小（请参阅图 15-16 的右侧）。

> 生成图 15-16 的项目代码存储在您可下载的学生文件中，项目名为 DatabaseDemo。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_752_1.png)

图 15-16 DatabaseDemo 项目的执行

当您查看图 15-16 中窗体背后的代码时，可以看到已向 Form1_Load() 方法添加了一条注释和一条语句，该方法在 Windows 应用程序启动并初始化主窗体时执行。图 15-17 显示了该方法。

```
private void Form1_Load(object sender, EventArgs e)
{
    // TODO: This line of code loads data
    // into the 'cartmanCollegeDataSet.tblStudents' table.
    // You can move, or remove it, as needed.

    this.tblStudentsTableAdapter.Fill
    (this.cartmanCollegeDataSet.tblStudents);
}
```

图 15-17 将 CartmanCollege 数据库添加到窗体后，带有自动生成代码的 Form1_Load() 方法

> 图 15-17 中的换行已进行更改，以符合 Visual Studio 中的显示方式，从而更好地适应此页面。

如果您搜索项目代码，将发现对 cartmanCollegeDataSet 的十几处引用。当您将数据添加到项目并将表添加到窗体时，所有这些代码都会自动生成，从而为您节省了许多出错的机会。

Form1_Load() 方法中的注释表明，您可以移动 Fill() 方法语句或将其删除。Fill() 方法使用 cartmanCollegeDataSet 中 tblStudents 的数据填充表适配器。当窗体加载时，您无需将数据加载到查看网格中。例如，您可以向窗体添加一个按钮，并将 Fill() 语句移动到按钮的 Click() 方法中。然后，当窗体加载时，将不可见任何数据，但在用户单击按钮后，数据将填充表。

## 在 C# 中从 Access 数据库检索数据

- 1. 数据集是项目访问和修改的数据库的另一个名称。
- 2. BindingSource 对象在数据库与程序之间建立链接。
- 3. 表适配器在数据集与 BindingSource 之间来回传递数据。

### 将 LINQ 查询与 Access 数据库表一起使用

您不需要使用数据网格来查看数据库记录。您也不需要查看数据库表中的所有记录或查看每条记录的所有字段。相反，您可以使用 LINQ 查询在满足特定条件时从表中选择一组数据。例如，图 15-18 显示了一个 showButton_Click() 方法，可用于将列表框填充为仅包含 GPA 大于 3.0 的学生的姓氏。图中带阴影的代码与图 15-12 中用于数组的带阴影代码非常相似。此方法不使用 Console.WriteLine() 来显示学生，而是将它们添加到名为 outputListBox 的 ListBox 中。

```
private void showButton_Click(object sender, EventArgs e)
{
   const double CUTOFF = 3.0;
   this.tblStudentsTableAdapter.Fill(
      this.cartmanCollegeDataSet.tblStudents);
   var goodStudents =
      from s in this.cartmanCollegeDataSet.tblStudents
      where s.GradePointAverage > CUTOFF
      select s;
   foreach (var s in goodStudents)
      outputListBox.Items.Add(s.LastName);
}
```

图 15-18 使用 ListBox 显示高 GPA 学生姓氏的 showButton_Click() 方法

图 15-18 中的方法是名为 DatabaseDemo2 的项目的一部分，该项目位于您可下载的学生文件中。

from-where-select 组合是一条单独的语句。为清晰起见，其各部分方便地分行编写，但这不是必需的。但是，请注意，在整个语句完成之前不要使用分号。

在图 15-18 的示例中，goodStudents 是高 GPA 学生的隐式类型集合。在此示例中，goodStudents 的类型如下（其中 DatabaseDemo2 是当前项目的名称）：

```
System.Data.EnumerableRowCollection<DatabaseDemo2.CartmanCollegeDataSet.tblStudentsRow>
```

这意味着 goodStudents 是 tblStudents 数据库表中行的集合。但是，使用 var 并让类型推断比使用这个冗长的类型名称更容易。

假设您启动一个 C# Windows 窗体项目并执行以下步骤：

- 将 CartmanCollege 数据库的 tblStudents 表添加到项目。
- 从窗体中删除自动添加的网格。
- 将按钮拖到窗体上。将其 Text 属性更改为“Show students with high GPA”，Name 属性更改为 showButton。
- 将 ListBox 拖到窗体上，并将其 Name 属性更改为 outputListBox。
- 添加图 15-18 中的 showButton_Click() 方法。

当您执行程序并单击按钮时，图 15-19 显示了结果。尽管表中存储了十条学生记录，但图中仅列出了 GPA 值超过 3.0 的五名学生的姓氏。您可以通过参考图 15-6 中的完整清单来确认这些是正确的学生。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_755_0.png)

**图 15-19** 包含图 15-18 中方法的程序的执行

在图 15-18 的方法中，goodStudents 是从 CartmanCollege 数据库的 tblStudents 表中收集的学生记录集合，如 from 子句所示。where 子句指定选择条件——GPA 大于 CUTOFF。select 子句指示要选择的内容——一条记录。方法中紧随带阴影部分之后的 foreach 语句选择集合中的每条记录，并将其 LastName 字段添加到 ListBox 中。

作为图 15-18 中代码的替代方案，您可以创建姓氏集合，而不是记录集合。图 15-20 显示了一个示例，其中仅选择姓氏以添加到集合（请参阅图中第一个带阴影的表达式）。也就是说，在此示例中，goodStudents 是字符串集合，而不是记录集合。在第二个带阴影的表达式中，当每个 s 添加到 ListBox 时，会添加一个字符串。在图 15-18 的示例中，您选择记录并输出每个记录的姓氏。在此示例中，您选择姓氏并输出每个姓氏。结果与图 15-19 所示相同。

```
var goodStudents =
    from s in this.cartmanCollegeDataSet.tblStudents
    where s.GradePointAverage > CUTOFF
    select s.LastName;

foreach (var s in goodStudents)
    outputListBox.Items.Add(s);
```

图 15-20 从数据库表中收集字符串

图 15-21 包含来自不同应用程序的 showButton_Click() 方法，该应用程序不使用常量 GPA 截止值。相反，用户可以将截止 GPA 值输入到名为 gpaTextBox 的 TextBox 中（请参阅图中第一个带阴影的表达式）。在此示例中，学生的 GPA 必须大于用户提供的值才能符合列表资格。每个符合条件的学生的姓氏、逗号和名（请参阅图 15-21 中最后一个带阴影的表达式）将显示在 ListBox 中。图 15-22 显示了典型的执行情况。

```
private void showButton_Click(object sender, EventArgs e)
{
    double minGpa = Convert.ToDouble(gpaTextBox.Text);
    this.tblStudentsTableAdapter.Fill(
        this.cartmanCollegeDataSet.tblStudents);
    var goodStudents =
        from s in this.cartmanCollegeDataSet.tblStudents
        where s.GradePointAverage > minGpa
        select s;

    foreach (var s in goodStudents)
        outputListBox.Items.Add(s.LastName + ", " + s.FirstName);
}
```

图 15-21 显示用户输入最低 GPA 的学生的 showButton_Click() 方法

图 15-21 中的方法是名为 DatabaseDemo3 的项目的一部分，该项目位于您可下载的学生文件中。在图 15-21 的示例中，您可能更愿意将代码添加到 gpaTextBox_TextChanged() 方法中，而不是使用 showButton_Click() 方法，以便在用户每次输入新值作为最低 GPA 时执行，而不是在用户单击按钮时执行。您可能还希望添加一些错误检查，以防用户输入非数值。此示例中省略了错误检查，以保持简短。

