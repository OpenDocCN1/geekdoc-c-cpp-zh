

有了可用于提供数据的 UtilData 类，我们就可以开始绑定该数据，先从复杂数据绑定开始。

## 4.2 复杂数据绑定

我们之前提到过，单项控件（如 TextBox）和多项控件（如 ListBox）都可以作为数据绑定的接收者。由于单项控件本质上比多项控件更简单，你可能会认为向单项控件进行数据绑定比向多项控件进行数据绑定更容易。事实上，情况恰恰相反。这是因为可绑定的数据对象必须包含表格形式的数据数组，而多项控件的设计目的就是显示数据数组。数据对象与多项控件之间存在天然的匹配关系。表 4.1 列出了支持复杂数据绑定的控件。表 4.2 显示了用于复杂数据绑定的控件属性。（注意：SelectedItem 和 SelectedValue 属性用于在绑定完成后从数据对象中提取数据，它们不用于执行绑定。）

| 控件 | 备注 |
| :--- | :--- |
| ComboBox | |
| DataGrid | 显示整个数据对象 |
| ListBox | |

| 属性 | 定义 | 备注 |
| :--- | :--- | :--- |
| DataSource | 数据对象 | 必需 |
| DisplayMember | 要显示的数据对象属性（列） | DataGrid 可选 |
| ValueMember | 用作行标识符的数据对象属性 | 可选；数据对象的主键列 |
| SelectedIndex | 当前选定项的索引 | 从零开始 |
| SelectedItem | 映射到当前选定项的数据对象项 | 等于 DataObject[Control.SelectedIndex] |
| SelectedValue | 当前选定项的 ValueMember 值 | |

我们将先介绍如何将复杂数据绑定与 ComboBox 控件配合使用，然后在本章后面使用 DataGrid 控件完成对复杂数据绑定的介绍。

## 4.2.1 将复杂数据绑定与 ComboBox 控件配合使用

此处有必要重复我们之前说过的一句话：ComboBox 是对象列表，而不仅仅是一维字符串列表，尽管我们在 ComboBox 的每一行中只看到显示的单个字符串。但可以将每个 ComboBox 项视为包含三个字段：显示字段、键字段和索引器字段。

为了说明复杂数据绑定，我们将编写一个名为 TimeTracker 的应用程序（其屏幕截图出现在本章前面的图 4.4 中），以使用 Tasks 结构与 ComboBox 控件的复杂数据绑定。稍后，在介绍简单数据绑定时，我们将进一步修改该应用程序，将其数据绑定到一些 TextBox 控件。完成的应用程序位于 BindListToControls 项目中。

要将数据绑定到我们的 ComboBox，我们设置表 4.2 中列出的三个属性：一个用于标识数据源，一个用于标识要显示的数据源属性，另一个用于标识数据源的主键字段。

```
// Bind the drop-down ComboBox to the Tasks List.
cboxTasks.DataSource = allTasks;
cboxTasks.DisplayMember = "strName";
cboxTasks.ValueMember = "strIdent";
```

这段代码替换了接下来显示的代码，后者遍历了任务列表并以编程方式加载了 ComboBox：

```
// Load Proj data into the ComboBox.
foreach( Task theTask in theTasks )
{
    cboxTasks.Items.Add(theTask.strTaskName);
}
```

当我们查看这两段代码片段时，似乎使用前者而非后者并没有太大好处。两者在大小和难度上看起来差不多。但使用数据绑定可以带来额外的好处。你可以使用控件的 SelectedValue 和 SelectedIndex 属性来访问数据对象中的选定项，也可以将 SelectedValue 属性传递给需要主键作为输入的数据库例程。最重要的是，对控件中数据的更改会反映到数据对象中，反之亦然。因此，复杂数据绑定实际上与其名称所暗示的恰恰相反——它很简单。但是，如前所述，它仅适用于表 4.1 中列出的多项控件。对于其他控件，你必须使用简单数据绑定。

## 4.3 简单数据绑定

所有控件都支持简单数据绑定，因为它内置于 Control 基类中，但通常用于显示单个值的控件，例如 TextBox 控件。因此，简单数据绑定比复杂数据绑定稍微复杂一些。当我们绑定到单项控件时，我们是将数据对象的单个数据元素绑定到控件的单值属性（例如 Text 属性）。要标识表格形式数据数组中的单个数据元素，我们需要指定三个信息：对象的标识、哪一列以及哪一行。

由于我们要将该数据元素绑定到控件的单值属性，因此还需要指定两个额外信息：对控件的引用和属性名称。因此，简单数据绑定需要五个信息。

与复杂数据绑定所需的信息类似，简单数据绑定所需的信息存储在要绑定的控件的属性中。在复杂数据绑定的情况下，信息存储在控件的 BindingsCollection 属性中。

## 4.3.1 BindingsCollection 属性

BindingsCollection 属性中的每个条目都是 Binding 类型的对象，包含将源数据对象的一个数据元素绑定到控件的一个属性所需的信息。表 4.3 列出了 Binding 对象的绑定特定 PME。

以下代码展示了如何将数据源的列绑定到控件的属性。在此示例中，数据对象已绑定到名为 cboxTasks 的 ComboBox 控件。由 strColumnName 指定名称的数据对象列正在绑定到 txtTarget TextBox 控件的 Text 属性。

```
txtTarget.DataBindings.Add("Text",
cboxTasks.DataSource,
strColumnName);
```

当我们查看这段代码时，似乎只涵盖了前面提到的五个信息中的四个。我们在方法调用中指定了控件的标识，所以这是一个信息。另外三个信息作为方法调用的参数指定：控件的属性、对数据对象的引用以及数据对象中列的名称。因此，我们还缺少一个信息。我们如何指定包含要绑定的数据元素的行呢？答案是，我们不指定。

我们依赖于源数据对象能够跟踪“当前”行。在数据库术语中，这意味着源对象需要游标功能。List 对象不具备该功能。虽然我们的 Task 结构的 List 具有索引器方法，允许我们访问任何行，但它没有属性来跟踪我们当前正在访问哪一行。

但是，我们仍然可以将 TextBox 控件绑定到我们的 Task 结构的 List。我们只需通过 ComboBox 控件来实现，因为 ComboBox 确实具有游标功能，并且我们已经将 List 绑定到了 ComboBox。SelectedItemIndex 属性是 ComboBox 控件的游标。因此，一旦我们将 List 绑定到 ComboBox，就可以通过 ComboBox 将该 List 绑定到我们的 TextBox 控件，每个 TextBox 一个绑定。以下代码执行其中一个绑定：

```
txtTaskActual.DataBindings.Add(
    "Text", cboxTasks.DataSource, "durTaskActual" );
```

完成此操作后，当前选定行的 durTaskActual 值将绑定到 txtTaskActual TextBox 控件的 Text 属性。当用户从 ComboBox 中选择新项时，TextBox 控件将自动更新，显示新选定项目的字段。TextBox 控件 Text 属性值的任何更改（无论是由用户输入还是由编程更新引起）都将更新数据对象；数据项中数据元素的任何更改都将更新 TextBox 控件的 Text 属性，该更改将立即对用户可见。

请注意，我们将 TextBox 控件绑定到 ComboBox 的 DataSource 属性，而不是绑定到 ComboBox 本身。这意味着我们将 TextBox 控件绑定到我们的 Task 结构的 List。我们在绑定中使用 ComboBox 的唯一原因是，ComboBox 而非 List 能够维护当前行的知识。

如果我们想要绑定的数据列（txtTaskActual.Text）已为 ComboBox 所知，例如 ComboBox 的 ValueMember 属性，我们可以按如下所示编写数据绑定语句：

```
txtTaskActual.DataBindings.Add(
    "Text", cboxTasks.DataSource, cboxTasks.ValueMember );
```

