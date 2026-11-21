

![](img/eb7f478c8faf5839c481ed4df6f56c8b_677_0.png)

图 14-28 包含图 14-27 中方法的应用程序的输出

当你使用 group 运算符时，条件中可能值的数量决定了可能组的数量。例如，如果一家公司有五个部门，并且你使用类似以下的表达式对员工进行分组，则会形成五个组：

```
group e by e.Department
```

但是，如果在 by 子句中使用布尔表达式，则只有两个组是可能的，因为 by 表达式只有两个可能的值——true 或 false：

```
group e by e.Department == 1
```

也就是说，每个 e 都属于 e.Department == 1 为 true 的组，或属于 e.Department == 1 为 false 的组。

查询主体必须以 select 子句或 group 子句结束。因此，如果组合使用 orderby 和 group，则 orderby 必须位于前面。例如，要按姓氏字母顺序查看每个 GPA 类别中的学生，你将编写以下内容：

```
var stus = from s in cartmanCollegeDataSet.tblStudents
           orderby s.LastName
           group s by (int)s.GradePointAverage;
```

本章无法介绍所有可用的 LINQ 操作。有超过 50 个运算符可用，并且它们可以以几乎无限的方式组合。例如，你可以从数据库中插入和删除记录。此外，规范化关系数据库的一个关键特性是能够在表之间建立关系。LINQ 允许你使用相对简单的语法将多个对象集合连接在一起，这种语法对已经熟悉 SQL 的人来说很熟悉。随着你对数据库、C# 和 LINQ 了解得更多，你将发现许多可能性，并学会创建访问数据并为业务客户提供强大方式来查看和使用其信息的有用应用程序。

有关使用 LINQ 的更多好点子，请参阅 http://msdn2.microsoft.com/en-us/vcsharp/aa336746.aspx 上的“101 LINQ 示例”。

## 两真一假：使用 LINQ 运算符对数据进行排序和分组

考虑以下代码：

```
var emps =
    from e in this.abcDataSet.tblEmployees
    orderby e.LastName
    group e by e.Department;
```

- 1. 在集合 emps 中，部门 1 的 Brown 会排在部门 3 的 Adams 之前。
- 2. 在集合 emps 中，部门 4 的 Graham 会排在部门 7 的 Lee 之前。
- 3. 在集合 emps 中，部门 5 的 Kimball 会排在部门 3 的 Thompson 之前。

错误的陈述是 #2，因为每个带编号的部门组都会排在任何编号更高的组之前。在每个组内，员工将按字母顺序排列。

## 亲自动手

## 向项目添加数据集

在接下来的步骤中，你将把先前创建的数据库表添加到 C# 项目中，并从表中检索数据，以便可以在窗体中显示它。

### 向项目添加数据集：

- 1. 你的学生磁盘包含一个名为 HonestRalphsUsedCars 的 Microsoft Office Access 数据库文件。如果计算机上安装了 Access，请通过双击其名称打开数据库文件。当 Access 打开时，在“所有表”下双击 tblCars：表。（参见图 14-29）检查表中的数据。字段为 ID、ModelYear、Make、Price 和 Color。表中已输入十条记录。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_679_0.png)

图 14-29 Access 中的 HonestRalphsUsedCars tblCars 表

- 2. 关闭 Access。打开 Visual Studio 并启动一个名为 AccessCars 的新 Windows 窗体应用程序。将窗体的 Text 属性更改为 **Honest Ralph's Used Cars**。

- 3. 在屏幕顶部的主菜单中，单击 **数据**。从下拉列表中，单击 **添加新数据源** 以启动数据源配置向导。在“选择数据源类型”窗口中，选择 **数据库**，然后单击 **下一步**。参见图 14-30。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_679_1.png)

图 14-30 数据源配置向导

- 4. 在“选择数据连接”窗口中，单击新建连接。在“添加连接”对话框中，将 Microsoft Access 数据库文件选为数据源，然后单击浏览以查找要使用的文件。从存储文件的文件夹中选择 HonestRalphsUsedCars.accdb。然后单击下一步。将出现一个对话框，询问是否要将文件添加到项目中。参见图 14-31。单击是。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_680_0.png)

图 14-31 询问是否将数据文件添加到项目的对话框

- 5. 在“数据源连接”窗口中，单击下一步。在出现的下一个窗口中，选择表。然后单击完成按钮。

- 6. 在“解决方案资源管理器”中，确认 HonestRalphsUsedCars 数据库已添加到项目中。参见图 14-32。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_680_1.png)

图 14-32 已添加到项目的数据库

- 7. 从 Visual Studio 的主菜单中，单击 **数据**，然后单击 **显示数据源**。数据源窗口应出现在解决方案资源管理器下方。（如果窗口太窄无法读取内容，请拖动其边框。）参见图 14-33。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_681_0.png)

图 14-33 数据源窗口

- 8. 在设计器中将 tblCars 拖动到窗体上。窗体中会出现多个变化：一个大型数据网格出现，并且用于滚动记录的多个图标出现在窗体顶部。此外，还会出现五个新对象：honestRalphsUsedCarsDataSet、tblCarsBindingSource、tblCarsTableAdapter、tableAdapterManager 和 tblCarsBindingNavigator。这些对象共同建立了数据库与应用程序之间的连接。参见图 14-34。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_681_1.png)

图 14-34 将 tblCars 拖动到其上的窗体

- 9. 保存项目，然后从主菜单单击调试，再单击不启动调试开始。数据将出现在表格网格中，如图 14-35 所示。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_682_0.png)

图 14-35 网格中显示的 Ralph's Used Cars 数据

- 10. 关闭窗体。在设计视图中，重新定位网格并扩展表和网格以查看所有记录的字段。保存项目，然后单击调试和不启动调试开始。数据将出现在表格网格中，如图 14-36 所示。使用滚动条查看列表底部的隐藏记录。使用窗体顶部的箭头浏览记录。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_682_1.png)

图 14-36 较宽网格中显示的 Ralph's Used Cars 数据

- 11. 关闭窗体。在 IDE 中，双击窗体标题栏。Form1_Load() 方法显示如下。（请注意，注释已分为三个注释，Fill() 方法已分为两行，以便代码更好地适应此页面。）

```
private void Form1_Load(object sender, EventArgs e)
{
    // TODO: This line of code loads data into the
    // 'honestRalphsUsedCarsDataSet.tblCars' table.
    // You can move, or remove it, as needed.

    this.tblCarsTableAdapter.Fill
        (this.honestRalphsUsedCarsDataSet.tblCars);
}
```

- 12. 返回设计视图。将一个按钮拖动到窗体上，如图 14-37 所示。将其 Name 属性更改为 recordsButton，将其 Text 属性更改为 Retrieve Records。双击按钮以生成 recordsButton_Click() 方法并查看其代码。将 Fill() 方法调用从 Form1_Load() 方法剪切并粘贴到 recordsButton_Click() 方法中。保存项目，然后再次运行程序。这次网格为空。当你单击按钮时，网格将填充数据。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_683_0.png)

图 14-37 用户单击按钮后访问的 Ralph's Used Cars 数据

## 查询数据集

在接下来的步骤中，你将编写 LINQ 查询，演示如何访问 tblCars 表中存储的数据子集。

若要查询数据集：

- 1. 在 Visual Studio 的 AccessCars 项目中，转到 Form1.cs[设计] 视图。从窗体中删除数据网格。将一个标签和一个列表框拖动到窗体上，如图 14-38 所示。将标签的 Text 更改为 Inexpensive Cars。将列表框的名称更改为 inexpensiveCarsBox。适当减小窗体的宽度。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_684_0.png)

图 14-38 向 AccessCars 项目添加标签和列表框

- 2. 双击窗体上的按钮，并按图 14-39 中阴影部分所示修改 recordsButton_Click() 方法。LINQ 代码选择表中 Price 小于 $20,000 的所有记录，然后将这些汽车的 ID 号、型号年份和制造商添加到列表框中。

```
private void recordsButton_Click(object sender, EventArgs e)
{
    const int HIGHPRICE = 20000;
    this.tblCarsTableAdapter.Fill(
        this.honestRalphsUsedCarsDataSet.tblCars);
    var inexpensiveCars =
        from c in this.honestRalphsUsedCarsDataSet.tblCars
        where c.Price < HIGHPRICE
        select c;
    foreach (var c in inexpensiveCars)
        inexpensiveCarsBox.Items.Add(
            c.ID + " - " + c.ModelYear + " " + c.Make);
}
```

图 14-39 recordsButton_Click() 方法

