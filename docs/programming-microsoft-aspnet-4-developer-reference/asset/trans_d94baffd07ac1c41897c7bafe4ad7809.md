

刻度尺是一系列表格单元格。每个单元格对应您希望在最终仪表上看到的刻度。刻度的数量由 Segments 属性确定。Value 属性按 Maximum 值的百分比进行缩放，生成的值用于确定各个单元格的颜色。如果要表示的值大于当前刻度所表示的值，则添加一个单元格，其平均宽度由 100 除以刻度数量确定。如果值较小且分割单元格已呈现，则会发生同样的情况。（在这种情况下，finished 为 true。）

```
void BuildRuler(TableRow ruler)
{
    // Calculate the value to represent
    var val = GetValueToRepresent();
    float valueToRepresent = 100f * val / Maximum;
    var numOfSegments = GetNumOfSegments();

    int segmentWidth = 100 / numOfSegments;
    bool finished = false;
    for (int i = 1; i <= numOfSegments; i++)
    {
        if (valueToRepresent < i * segmentWidth)
        {
            if (finished)
            {
                // Still-To-Do
                var stillToDo = new TableCell();
                ruler.Cells.Add(stillToDo);
                stillToDo.Width = Unit.Percentage(segmentWidth);
            }
            else
            {
                // Cell to divide
                _dividerCell = i - 1; // need a 0-based index
                var cell = new TableCell();
                ruler.Cells.Add(cell);
                cell.Width = Unit.Percentage(segmentWidth);
                cell.Height = Unit.Percentage(100);
            }

            // Add a child table to the cell
            var child = new Table();
            child.Width = Unit.Percentage(100);
            child.Height = Unit.Percentage(100);
            cell.Controls.Add(child);
            child.CellPadding = 0;
            child.CellSpacing = 0;
            var childRow = new TableRow();
            child.Rows.Add(childRow);

            float fx = 100 *
                (valueToRepresent - segmentWidth *
                (i - 1)) / segmentWidth;
            if (valueToRepresent > (i - 1) * segmentWidth)
            {
                TableCell left = new TableCell();
                childRow.Cells.Add(left);
                left.Width = Unit.Percentage(fx);
            }
            var right = new TableCell();
            childRow.Cells.Add(right);
            right.Width = Unit.Percentage(100 - fx);
            Finished = true;
        }
        else
        {
            // Done
            var done = new TableCell();
            ruler.Cells.Add(done);
            done.Width = Unit.Percentage(segmentWidth);
        }
    }
}
```

分割单元格是分成两个部分以表示剩余值的单元格，如图 12-3 所示。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_553_0.png)

图 12-3 示例 SimpleGaugeBar 控件中的分割单元格。

分割单元格是第一个单元格，其中相应刻度的值大于要表示的值。分割单元格通过一个包含一行和两个单元格的嵌入表格呈现。分割单元格的索引会被缓存以供后续使用。

仪表的伴随文本可以显示在仪表的右侧或下方。当呈现在下方时，文本可以合并到表格中，也可以作为额外控件添加。BuildLabel 可以将文本作为额外控件添加，也可以将其放置在最右侧的单元格中。BuildLabelIntoTable 在仪表下方的额外表格行中写入文本。在这种情况下，文本继承仪表的大部分图形设置。

```
void BuildLabel(TableCell container)
{
    // Calculate the value to represent
    float buf = GetValueToRepresent();
    // Get the string to display on the label
    string msg = GetTextToRepresent();
    var lbl = new Label();
    if (container is TableCell)
        container.Controls.Add(lbl);
    else
        Controls.Add(lbl);
    lbl.Text = String.Format(msg, buf, Maximum);
}
```

```
// Build the control tree for the label
void BuildLabelIntoTable(Table t)
{
    // Calculate the value to represent
    float valueToRepresent = GetValueToRepresent();
    int numSegments = GetNumOfSegments();

    // Get the string to display on the label
    var companionText = GetTextToRepresent();
    if (c_textStyle.DisplayTextAtBottom)
    {
        // Add a bottom row
        var label = new TableRow();
        t.Rows.Add(label);

        var lblCell1 = new TableCell();
        label.Cells.Add(lblCell1);

        lblCell1.ColumnSpan = numSegments;
        lblCell1.Text = String.Format(companionText, valueToRepresent, Maximum);
    }
}
```

![](img/d5885b58b7e505fdf2c39c12f41dce6f_554_0.png)

> **注意** 在目前为止为 `SimpleGaugeBar` 控件显示的代码中，有一对未解释的方法：`GetValueToRepresent` 和 `GetTextToRepresent`。在这个简单控件中，这些方法分别返回值和 `FormatString` 属性。但是，您可以通过数据绑定功能扩展该控件。在这样做时，大部分更改将包括扩展 `GetValueToRepresent` 和 `GetTextToRepresent` 方法。

两种方法之间没有功能差异——这纯粹是外观和偏好的问题。但是，您如何控制伴随文本的呈现和样式？您可以通过一个新的样式属性来实现。

## 仪表的实际应用

编译后，`SimpleGaugeBar` 控件可以安装到 Visual Studio 工具箱中，并拖放到您正在开发的任何 Web 窗体页面上。以下是添加到页面的示例代码：

```
<:SimpleGaugeBar id="GaugeBar1" runat="server"
    Width="500px" Height="15px"
    FormatString="<b>{0}</b> out of <b>{1}</b>"
    Segments="10"
    Value="65">
</:SimpleGaugeBar>
```

控件中具有简单类型的属性可以使用“属性”窗口设置；对于复杂类型的属性（例如类），您需要编写类型转换器，并为 Visual Studio 的设计时环境配置该属性。以下代码演示了如何以编程方式设置仪表控件的属性：

```
private void Button1_Click(object sender, EventArgs e)
{
    GaugeBar1.Maximum = 200;
    GaugeBar1.Value = 55;
}
```

您应该先尝试设置 Maximum 属性，因为这样控件会自动验证该值。Maximum 和 Value 存储在视图状态中，并在页面回发时自动恢复。如果宿主页面禁用了视图状态，您应该修改与控件相关的代码，以便在每个请求上设置所需的属性。

## 构建数据绑定控件

到目前为止，我们已将 SimpleGaugeBar 控件创建为复合控件，以显示给定数量的刻度指示器。通过在控件上设置 Value 和 Maximum 属性，您可以在适当的比例上以图形方式表示一个值。SimpleGaugeBar 控件未进行数据绑定，这意味着其编程接口中的任何元素都无法自动且声明性地绑定到外部数据。SimpleGaugeBar 控件派生自 CompositeControl，不包含先前列出的任何关于数据绑定控件的功能。

本节的目标是扩展 SimpleGaugeBar 控件，使其支持通过可枚举对象和数据源控件进行数据绑定。

## 关键功能

SimpleGaugeBar 的数据绑定版本是一种简单绑定。几个现有属性——Value 和 FormatString——可以按照 ASP.NET 的经典数据绑定模式，自动填充外部数据。通过 DataSource 或 DataSourceID 指定的数据源对象和可绑定属性，通过映射属性映射到数据源对象上的公共字段。在简单绑定中，绑定的数据源对象是一个包含单个逻辑信息片段的单独对象——没有项，没有列表。

数据绑定控件的关键功能可以总结如下：

- 用于表示控件属性与数据源字段之间映射的附加属性
  - 用于表示和持久化数据源对象的附加属性
  - 用于持久化数据源对象的附加视图状态管理
  - 考虑绑定数据的修改后的呈现

让我们深入了解更多。

## 添加数据绑定属性

当您将数据绑定到（例如）DropDownList 控件时，您首先设置数据源，然后指定数据源上的哪些字段应用于显示生成列表的文本和值。DropDownList 控件具有一对 DataTextField 和 DataValueField 字符串属性。

前者设置为数据源上将呈现显示列表项文本的公共字段的名称。后者设置为绑定数据源对象上将呈现与每个显示列表项关联的唯一值的字段的名称。

对于新的数据绑定控件，您需要定义类似的属性来指定数据源字段与可绑定控件属性之间所需的任何映射。所有这些属性通常是存储在视图状态中的字符串属性；名称是任意的，但通常遵循 DataXxxField 模式，其中 Xxx 指示可绑定控件属性的角色。

## 添加数据项属性

按设计，绑定的数据源对象必须是实现以下任一接口的对象：IEnumerable（集合）、IListSource（ADO.NET 对象）或 IDataSource（数据源控件）。假设您将控件绑定到 DataTable 的一行。您真的需要持久化整个数据行吗？如果是，如果该数据行包含几个大型二进制大对象（BLOB）字段，该怎么办？

推荐的方法是，从最初绑定的数据源实体中提取一部分信息，并将其复制到控件特定的数据项对象中。这个对象是自定义类的实例，通常具有与控件上的可绑定属性数量相同的公共属性。例如，DropDownList 控件有两个可绑定属性：Text 和 Value。随后，数据项对象——名为 ListItem——具有两个属性：Text 和 Value。（不过，命名是任意的。）

在新的数据绑定控件中，您定义一个数据项类，该类将填充绑定数据源中包含的任何必要信息。这个数据项对象必须通过视图状态持久化，以保证控件在回发期间能够正确刷新。出于性能原因，数据项类必须能够将自身序列化到视图状态，而无需依赖二进制格式化程序。换句话说，这意味着数据项类必须实现 IStateManager，就像样式类一样。

