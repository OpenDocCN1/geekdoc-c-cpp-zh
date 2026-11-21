

虽然本示例中的参数化查询从 Customers 表中检索单行，但在加载窗体时仍会检索所有行。如果这不是你想要的，可以从窗体的 Load 事件处理程序中删除填充 Customers 表的语句。然后，首次显示窗体时，Customers 表将不包含任何行。

## 如何使用代码处理参数化查询

如前所述，当你使用“搜索条件生成器”对话框创建参数化查询时，Visual Studio 会自动生成使用该查询填充数据表的代码。此代码显示在图 19-5 的顶部。它调用 TableAdapter 对象的方法，根据用户单击工具栏上的按钮时为参数输入的值，填充数据集中的相应表。在本示例中，该代码使用用户输入的客户 ID 值，将该客户的行填充到 Customers 表中。

如果你查看生成的代码，会发现它有些笨拙。首先，它使用 Convert 类的 ChangeType 方法将 CustomerID 参数的值从字符串类型转换为 int 类型。其次，它对 Convert 类、Forms 类和 MessageBox 类的引用进行了限定，尽管在本窗体的上下文中这并非必要。为了使代码更易于阅读，你可以像本图中第二个示例所示那样对其进行清理。在这里，Convert 类的 ChangeType 方法已被更简洁的 Convert 类的 ToInt32 方法替换，并且所有不必要的限定均已删除。此外，错误处理代码已得到增强，以便在对话框的标题栏中显示异常类型。

这里你之前未曾见过的唯一代码片段是用于填充数据集的 TableAdapter 对象的方法。该方法与查询同名，其工作方式与你在第 18 章中了解的 TableAdapter 对象的 Fill 方法类似。区别在于，参数化查询的方法允许你指定查询所需的参数。例如，在本图中，customersTableAdapter 对象的 FillByCustomerID 方法需要一个 int 类型的单个参数。要获取此参数，代码会获取用户在工具栏文本框中输入的字符串，并将其转换为 int 类型。

请注意，表适配器的 FillByCustomerID 方法仅用一行数据填充数据集的 Customers 表。然后，如果用户对该行进行任何更改，必须单击“保存”按钮将这些更改保存到数据库。如果用户改为检索另一行，则该行会填充数据集，更改将丢失。同样，用户在移动到另一行之前，必须单击“保存”按钮来保存删除操作。虽然此用户界面可用，但并不直观。因此，你通常会想要修改此类界面。

## 参数化查询的生成代码

```
private void fillByCustomerIDToolStripButton_Click(
    object sender, EventArgs e)
{
    try
    {
    this.customersTableAdapter.FillByCustomerID(
    this.mMABooksDataSet.Customers,
    ((int)(System.Convert.ChangeType(
    customerIDToolStripTextBox.Text, typeof(int)))));
    }
    catch (System.Exception ex)
    {
    System.Windows.Forms.MessageBox.Show(ex.Message);
    }
}
```

## 清理和增强后的相同代码

```
private void fillByCustomerIDToolStripButton_Click(
    object sender, EventArgs e)
{
    try
    {
    int customerID = Convert.ToInt32(
    customerIDToolStripTextBox.Text);

    this.customersTableAdapter.FillByCustomerID(
    this.mMABooksDataSet.Customers,
    customerID);
    }
    catch (Exception ex)
    {
    MessageBox.Show(ex.Message, ex.GetType().ToString());
    }
}
```

## 使用参数化查询填充表的方法语法

```
tableAdapter.QueryName(dataSet.TableName, param1[, param2]...)
```

## 说明

- 当你在“搜索条件生成器”对话框中完成查询指定后，Visual Studio 会自动生成代码，当用户单击工具栏上的按钮时，该代码使用相应的方法填充数据集中的表。
- 如果需要，你可以修改生成的代码，使其更易于阅读或更改其工作方式。

## 如何使用 ToolStrip 控件

虽然 Visual Studio 为参数化查询生成的工具栏对简单应用程序效果良好，但随着应用程序变得更加复杂，你可能希望对其进行修改。例如，你可能希望更改执行查询的按钮上的文本。或者，你可能希望添加与其他查询配合使用的其他文本框和按钮。为此，你需要使用定义工具栏的 ToolStrip 控件。

在继续之前，你应该知道，当你将数据源拖放到窗体上时生成的绑定导航器工具栏是一个自定义的 ToolStrip 控件。因此，你可以像使用任何其他 ToolStrip 控件一样使用此工具栏。例如，如果窗体不支持插入、更新和删除，你可以从此工具栏中删除“添加”、“删除”和“保存”按钮。你还可以添加执行自定义功能的控件。

## 如何使用项集合编辑器

若要处理 ToolStrip 控件上的项，请使用图 19-6 中显示的“项集合编辑器”。首先，你可以从左上角的组合框中选择要添加的控件类型，然后单击“添加”按钮来添加项。这会将项添加到“成员”列表的底部。然后，如有必要，可以使用“成员”列表右侧的上下箭头按钮移动该项。

你也可以使用“项集合编辑器”设置新项或现有项的属性。为此，只需在“成员”列表中选择该项，然后使用对话框右侧的“属性”列表设置属性。本图中的表列出了你最可能更改的四个属性。请注意，添加新的 Button 控件时，DisplayStyle 属性默认设置为 Image。如果你想显示为 Text 属性指定的文本而不是图像，则需要将 DisplayStyle 属性更改为 Text。

最后，你可以使用“项集合编辑器”删除现有项。为此，只需选择该项，然后单击“成员”列表右侧的“删除”按钮。

## 增强型 ToolStrip 控件的项集合编辑器

![](img/71238040e6ebdb807ff663de9d2d2b61_638_0.png)

## ToolStrip 项的常用属性

| 属性 | 说明 |
|---|---|
| DisplayStyle | 指示按钮是显示图像、文本还是同时显示图像和文本。 |
| Image | 如果为 DisplayStyle 属性选择 Image 或 ImageAndText，则显示在按钮上的图像。 |
| Text | 如果为 DisplayStyle 属性选择 Text 或 ImageAndText，则显示在按钮上的文本。 |
| Width | 项的宽度。 |

## 说明

- 若要显示“项集合编辑器”对话框，请显示 ToolStrip 的智能标记菜单并选择“编辑项”命令。
- 若要添加项，请从组合框中选择要添加的控件类型，然后单击“添加”按钮。若要添加分隔条，请选择 Separator。你还可以使用在窗体设计器中选中 ToolStrip 时显示的下拉列表来添加项。
- 若要移动项，请在“成员”列表中选择该项，然后单击列表右侧的上下箭头。
- 若要删除项，请在“成员”列表中选择该项，然后单击列表右侧的“删除”按钮。
- 若要设置项的属性，请在“成员”列表中选择该项，并使用对话框右侧的“属性”列表设置属性。你也可以通过在窗体设计器中选择该项，然后使用“属性”窗口来设置项的属性。

## 注意

- 由于 BindingNavigator 控件是 ToolStrip 控件，你可以使用“项集合编辑器”像处理任何其他 ToolStrip 控件一样处理它。

