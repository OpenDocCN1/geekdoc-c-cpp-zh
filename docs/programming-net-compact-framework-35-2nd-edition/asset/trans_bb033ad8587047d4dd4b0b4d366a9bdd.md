

![](img/bf92d391bea708e23aaa0fb3cdafba5b_180_0.png)

### 图 4.10: 添加表格样式

我们再次面对一个新的对话框，再次单击“添加”按钮，随后出现 DataGridColumnStyle 集合对话框，该对话框允许我们输入信息，将数据对象的某一列映射到 DataGrid 的第一列。我们为列样式对象输入名称，决定 DataGrid 中列标题显示的内容，并指定数据对象的列名，在此例中为 strName。我们保留 NullText 规范不变，并将宽度从默认的 50 像素加倍至 100 像素。然后将此列样式添加到我们的 DataGridTableStyle 中，如图 4.11 所示。

![](img/bf92d391bea708e23aaa0fb3cdafba5b_181_0.png)

### 图 4.11: 输入 DataGridColumnStyle 属性

我们对希望在 DataGrid 中显示的每个数据对象列重复此步骤。然后返回到 DataGridTableStyle 集合对话框并将 TableStyle 添加到 DataGrid。现在只需编写以下代码，将我们的 DataTable 绑定到 DataGrid，并将其放置在窗体的 Load 事件中：

```
dgridProjects.DataSource = dpProjects.GetProjectsDT();
```

运行应用程序时，我们将获得本章后续图 4.13 中所示的更精细结果，这正是我们想要的结果。

## 4.4.4 在运行时创建样式

我们本可以通过编写代码而不是在设计器中构建刚才创建的 DataGridTableStyle 对象，这样做有一些好处。通常修改代码比修改设计更容易，而且通过修改先前创建的代码来生成第二个 DataGridTableStyle 对象，几乎总是比重复整个设计时样式创建过程更容易。设计时固然很好，但其可重用性不高。

清单 4.6 显示了创建一个与我们在设计时刚刚创建的完全相同的 DataGridTableStyle 对象的代码。

### 清单 4.6: 创建 DataGrid 表和列样式

```
internal static void AddCustomDataTableStyle
(
    DataGrid dgrdTarget,
    string strTable
)

{
    DataGridTableStyle dgtsStyle;
    DataGridTextBoxColumn dgtsColumn;

    switch (strTable)
    {
    case "Projects":
        // Define a Style for the Projects
        // DataTable or List to be used by
        // the DataGrid when displaying projects.

    dgtsStyle = new DataGridTableStyle();
    // Specify that it is to be applied whenever
    // a data object named Projects is assigned
    // to the DataGrid's DataSource property.
    dgtsStyle.MappingName = "Projects";

    // Add columns.
    // Specify:
    // Column/field name
    // Column header
    // Column width in pixels

    dgtsColumn = new DataGridTextBoxColumn();
    dgtsColumn.MappingName = "strName";
    dgtsColumn.HeaderText = "Name";
    dgtsColumn.Width = 100;
    dgtsStyle.GridColumnStyles.Add(dgtsColumn);

    dgtsColumn = new DataGridTextBoxColumn();
    dgtsColumn.MappingName = "dateStart";
    dgtsColumn.HeaderText = "Start";
    dgtsColumn.Width = 50;
    dgtsStyle.GridColumnStyles.Add(dgtsColumn);

    dgtsColumn = new DataGridTextBoxColumn();
    dgtsColumn.MappingName = "dateEnd";
    dgtsColumn.HeaderText = "End";
    dgtsColumn.Width = 50;
    dgtsStyle.GridColumnStyles.Add(dgtsColumn);

    dgtsColumn = new DataGridTextBoxColumn();
    dgtsColumn.MappingName = "ctTasks";
    dgtsColumn.HeaderText = "Tasks";
    dgtsColumn.Width = 50;
    dgtsStyle.GridColumnStyles.Add(dgtsColumn);

    // Add the style to the DataGrid.
    dgrdTarget.TableStyles.Add(dgtsStyle);

    break;
    case "Tasks":
        break;
    default:
        break;
}
```

为了模块化我们的应用程序，我们添加一个名为 UtilGUI 的类，并将清单 4.6 中的代码放置在该类中。此代码位于 BindToDataGridStyled 项目中。

现在我们有能力将数据对象的数据呈现给用户，让我们来看看如何处理用户对这些数据的反应。也就是说，让我们看看 DataGrid 控件引发的事件，以及如何获取响应这些事件所需的信息。

## 4.4.5 响应用户输入

说到数据绑定，DataGrid 控件是功能最强大、也最复杂的控件。我们在进行样式设置时就见过这一点，现在当我们响应 DataGrid 因用户输入而引发的事件时，又一次看到了这一点。

DataGrid 控件是一个只读控件。尽管用户可以通过用触控笔轻点来指定当前单元格，但随后无法向该单元格输入数据。因此，响应用户输入可能涉及深入到所选项目中，也可能需要向用户呈现一个输入控件，然后更新数据。

DataGrid 控件向用户显示数据单元格。DataGrid 控件的表面被分解为不同类型的区域。这些类型在 System.Windows.Forms.DataGrid 命名空间中定义的 DataGrid.HitTestType 枚举中列出，并在表 4.10 中简要显示。您可以在在线帮助的 DataGrid.HitTestType 下找到更详细的列表。

如表 4.10 所示，数据单元格是类型 1 的单元格。位于数据列上方、列标题出现的位置的单元格是类型 2 的单元格。每行左侧的单元格是类型 4 的单元格。每个列标题之间的细分隔线

### 表 4.10: DataGrid 控件的区域类型

| Type | Location |
| :--- | :--- |
| 0 | DataGrid 控件的空区域 |
| 1 | 数据单元格 |
| 2 | 列标题 |
| 4 | 行标题 |
| 8 | 列调整大小 |
| 16 | 行调整大小 |

是类型 8 的单元格，而行之间的线是类型 16 的单元格。DataGrid 控件的任何其他区域都位于类型 0 的单元格中。

如前一段所述，所有数据单元格的 HitTestType 为 1，这映射到枚举名称 Cell。此外，所有数据单元格的数据类型均为 System.String。无论底层绑定数据对象列的数据类型是什么，DataGrid 单元格的内容始终是字符串。

数据单元格是一个二维、从零开始的数组，从左上角的单元格 (0,0) 开始编号。在任何时刻，最多只有一个数据单元格是当前单元格。用户通过用触控笔轻点或使用 Tab 键或箭头键来指定当前单元格。

当用户轻点一个数据单元格时，该数据单元格成为当前单元格，DataGrid 控件通过高亮显示单元格背景来指示这一点。如果用户轻点行标题，DataGrid 控件会高亮显示整行。即使整行被高亮显示，也只有一个单元格是当前单元格——即行号与高亮行相同且列号与先前选定的当前单元格相同的单元格。因此，如果当前单元格是单元格 (2,1)——第 2 行，第 1 列——而用户轻点第 0 行的行标题，则单元格 (0,1) 成为新的当前单元格。

有时，您的应用程序关注的不是当前单元格，而是鼠标下方的单元格。这不仅发生在用户轻点数据单元格时，也发生在用户在 DataGrid 控件内的其他位置（例如行标题内）轻点时。

DataGrid 控件的 HitTest 方法以 DataGrid 坐标作为输入并返回一个 HitTest 对象，用于确定鼠标下方单元格的单元格类型、行号和列号。表 4.11 列出了 HitTest 对象的 PMEs。

一旦知道行号和列号，Item 属性就可以从单元格中检索实际数据值。清单 4.7 对此进行了说明，

### 表 4.11: HitTest 对象的 PMEs

| PME | Definition | Remarks |
|---|---|---|
| Type | 单元格类型 | DataGrid.HitTestType |
| Column | 列号 | |
| Row | 行号 | |
| Nowhere | 类型 0 的位置 | 静态方法 |

该清单响应 MouseMove 事件，获取鼠标下方单元格的行、列、类型和值信息，并将该信息显示在 lblDatum 标签组中。

### 清单 4.7: 显示 HitTest 信息

```
private void Grid_MouseMove(object sender,
    MouseEventArgs e)
{
    // Store the DataGrid object for early binding.
    DataGrid dgrdSender = (DataGrid)sender;

    // Use the DataGrid's HitTest method to get the
    // HitTest object for this mouse location.
    DataGrid.HitTestInfo httsInfo;
    httsInfo = dgrdSender.HitTest(e.X, e.Y);

    // Display HitTest properties in the labels.
    lblDatumType.Text = httsInfo.Type.ToString();
    lblDatumRow.Text = httsInfo.Row.ToString();
    lblDatumColumn.Text = httsInfo.Column.ToString();
}
```

因此，在响应鼠标事件时，应用程序始终可以确定事件是发生在数据单元格内，还是发生在 DataGrid 控件位于数据单元格之外的特定区域内。

更困难的任务是将 DataGrid 控件的单元格追溯回底层数据对象的数据元素。您可能永远不需要这样做，因为数据绑定会为您将 DataGrid 控件的每个单元格绑定到绑定数据对象的一个数据元素。要更改数据对象中的值，您只需以编程方式更改 DataGrid 中对应的值即可；您不需要直接访问数据对象本身。然而，也许您需要知道在更新之前绑定到特定 DataGrid 单元格的数据元素的列名或数据类型。在本章后面的就地编辑示例应用程序中会出现这种情况，因为它必须检查数据对象列名以确保某个列未被更新。因此，如果您曾经需要直接访问绑定到 DataGrid 控件的数据对象，此处将解释如何操作。

要访问数据对象的字段，您需要逆向工程您先前在 DataGrid 控件和数据对象之间建立的映射。由于 .NET Compact Framework DataGrid 控件不支持排序，因此 DataGrid 控件和数据对象之间将存在一对一的关系。

