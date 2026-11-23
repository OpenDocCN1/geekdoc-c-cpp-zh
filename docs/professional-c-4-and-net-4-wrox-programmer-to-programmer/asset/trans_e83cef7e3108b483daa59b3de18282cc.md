

## Windows Functionality

System.Windows.Forms 命名空间是少数依赖于 Windows 功能的命名空间之一。Control 类是一个很好的例子。如果你对 System.Windows.Forms.dll 进行反汇编，你会看到对 UnsafeNativeMethods 类的一系列引用。.NET Framework 使用此类来封装许多标准 Win32 API 调用。通过使用 Win32 API 的互操作性，仍然可以使用 System.Windows.Forms 命名空间实现标准 Windows 应用程序的外观和感觉。

支持与 Windows 交互的功能包括 Handle 和 IsHandleCreated 属性。Handle 属性返回一个包含控件 HWND（窗口句柄）的 IntPtr。窗口句柄是一个不透明值，用于唯一标识窗口。控件可以被视为一个窗口，因此它有一个对应的 HWND。你可以使用 Handle 属性来调用任意数量的 Win32 API 调用。

要访问 Windows 消息，可以重写 WndProc 方法。WndProc 方法将 Message 对象作为参数。Message 对象是 Windows 消息的简单包装器。它包含 HWnd、LParam、WParam、Msg 和 Result 属性。如果你希望消息由系统处理，必须确保将消息传递给 base.WndProc(msg) 方法。如果不将消息传递给 Windows，可能会产生严重后果，因为正常的事件处理将不再运行，你很可能会导致应用程序以戏剧性的方式失败。如果你想处理消息，则不希望将消息传递下去。

## Miscellaneous Functionality

一些较难分类的项目是数据绑定功能。BindingContext 属性返回一个 BindingManagerBase 对象。DataBindings 集合维护一个 ControlBindingsCollection，它是控件的绑定对象集合。数据绑定将在本章后面讨论。

CompanyName、ProductName 和 Product 版本提供了关于控件来源及其当前版本的数据。

Invalidate 方法允许你使控件的一个区域失效以进行重绘。你可以使整个控件失效，或指定要使其失效的区域或矩形。这会导致将绘制消息发送到控件的 WndProc。你还可以选择同时使任何子控件失效。

Control 类由几十个其他属性、方法和事件组成。此列表代表了一些更常用的成员，旨在让你了解可用的功能。

## STANDARD CONTROLS AND COMPONENTS

上一节介绍了控件的一些常用方法和属性。本节介绍了随 .NET Framework 提供的各种控件，并解释了每个控件提供的附加功能。

此示例可在图书下载中的 Chapter39Code 示例中找到。

## Button

Button 类表示简单的命令按钮，并派生自 ButtonBase 类。最常见的做法是编写代码来处理按钮的 Click 事件。以下代码片段实现了 Click 事件的事件处理程序。单击按钮时，会弹出一个显示按钮名称的消息框：

```
private void btnTest_Click(object sender, System.EventArgs e)
{
    MessageBox.Show(((Button)sender).Name + " was clicked.");
}
```

使用 PerformClick 方法，可以在用户未实际单击按钮的情况下模拟按钮上的 Click 事件，在测试 UI 时这可能很有用。窗口还具有默认按钮的概念，如果用户在该窗口中按 Enter 键，则会自动单击该按钮。要将按钮标识为默认按钮，请将包含该按钮的窗体上的 AcceptButton 属性设置为按钮对象。然后，当用户按 Enter 键时，会引发默认按钮的按钮 Click 事件。图 39-1 显示标题为 Default 的按钮是默认按钮（注意深色边框）。你还可以将按钮定义为 CancelButton，这表示当用户按 Esc 键时，该按钮将接收单击事件。

![](img/70ec1e507fa16a933b9a183760a019c9_1187_0.png)

按钮可以包含图像和文本。图像通过 ImageList 对象或 Image 属性提供。ImageList 对象正是其名称所指的内容：由放置在窗体上的组件管理的图像列表。它们将在本章后面详细介绍。

Text 和 Image 都具有 Align 属性，用于对齐按钮上的文本或图像。Align 属性采用 ContentAlignment 枚举值。文本或图像可以左右和上下组合对齐。

## CheckBox

CheckBox 控件也派生自 ButtonBase，用于接受来自用户的两状态或三状态响应。如果将 ThreeState 属性设置为 true，CheckBox 的 CheckState 属性可以是下表中的三个 CheckState 枚举值之一。

| 值 | 说明 |
| :--- | :--- |
| Checked | 复选框带有复选标记。 |
| Unchecked | 复选框不带有复选标记。 |
| Indeterminate | 在这种情况下，复选框变为灰色。 |

不确定状态在需要向用户传达选项未设置时很有用。如果你想要布尔值，也可以检查 Checked 属性。

当 CheckState 或 Checked 属性更改时，会发生 CheckedChanged 和 CheckStateChanged 事件。对于三状态复选框，需要附加到 CheckStateChanged 事件。捕获这些事件对于根据 CheckBox 的新状态设置其他值可能很有用。示例包含以下代码，用于显示三状态复选框的状态：

```csharp
private void threeState_CheckStateChanged(object sender, EventArgs e)
{
    CheckBox cb = sender as CheckBox;
    if (null != cb)
    {
        threeState.Text =
            string.Format("State is {0}", cb.CheckState);
    }
}
```

代码片段 03 MainExample/ButtonExample.cs

随着复选框状态的更改，标签将使用新状态进行更新。

## RadioButton

最后一个派生自 ButtonBase 的控件是单选按钮。单选按钮通常作为一组使用。有时也称为选项按钮，单选按钮允许用户从多个选项中选择一个。当同一容器中有多个 RadioButton 控件时，每次只能选择一个。因此，如果你有三个选项——例如，红色、绿色和蓝色——如果选择了红色选项，而用户单击了蓝色选项，则红色会自动取消选择。

Appearance 属性采用 Appearance 枚举值。可以是 Button 或 Normal。选择 Normal 时，单选按钮看起来像旁边带有标签的小圆圈。选择按钮会填充圆圈；选择另一个按钮会取消选择当前选中的按钮，并使圆圈看起来为空。选择 Button 时，控件看起来像标准按钮，但它像切换开关一样工作——选中为按下位置，未选中为正常或弹出位置。

CheckedAlign 属性确定圆圈相对于标签文本的位置。它可以位于标签上方、任一侧或下方。

每当 Checked 属性的值更改时，就会引发 CheckedChanged 事件。这样，你可以根据控件的新值执行其他操作。

## ComboBox、ListBox 和 CheckedListBox

ComboBox、ListBox 和 CheckedListBox 都派生自 ListControl 类。此类提供一些基本的列表管理功能。使用列表控件最重要的方面是向列表添加数据和从列表中选择数据。使用哪个列表通常取决于列表的使用方式以及列表中将包含的数据类型。如果需要多选，或者用户必须随时能够看到列表中的多个项目，则 ListBox 或 CheckedListBox 是最佳选择。如果列表中任何一次只选择单个项目，则 ComboBox 可能是不错的选择。

在列表框有用之前，必须向其中添加数据。通过向 ListBox.ObjectCollection 添加对象来添加数据。此集合由列表的 Items 属性公开。由于集合存储对象，任何有效的 .NET 类型都可以添加到列表中。为了标识项目，需要设置两个重要属性。第一个是 DisplayMember 属性。此设置告诉 ListControl 应在列表中显示对象的哪个属性。另一个是 ValueMember，即你希望作为值返回的对象属性。如果向列表中添加了字符串，则默认情况下字符串值用于这两个属性。示例应用程序中的 ListExample 窗体演示了如何将数据加载到列表框中。示例使用 Vendor 对象作为列表数据。Vendor 对象仅包含两个属性：Name 和 Id。DisplayMember 属性设置为 Name 属性。这告诉列表控件向用户显示列表中 Name 属性的值。

数据加载到列表中后，可以使用 SelectedItem 和 SelectedIndex 属性来获取数据。SelectedItem 属性返回当前选中的对象。如果列表设置为允许多选，则无法保证返回哪个选定的项目。在这种情况下，应使用 SelectedItems 集合。它包含列表中当前选定的所有项目的列表。

如果需要特定索引处的项目，可以使用 Items 属性来访问 ListBox.ObjectCollection。由于这是标准 .NET 集合类，因此集合中的项目可以像访问任何其他集合类一样进行访问。

如果使用 DataBinding 来填充列表，SelectedValue 属性将返回选定对象中设置为 ValueMember 属性的属性值。如果设置为 ValueMember，SelectedValue 将返回选定项目中的 Id 值。要使用 ValueMember 和 SelectedValue，必须通过 DataSource 属性加载列表。必须先将 ArrayList 或任何其他基于 IList 的集合加载对象，然后才能将列表分配给 DataSource 属性。

ComboBox 的 Items 属性返回 ComboBox.ObjectCollection。ComboBox 是编辑控件和列表框的组合。通过将 DropDownStyle 枚举值传递给 DropDownStyle 属性来设置 ComboBox 的样式。下表列出了各种 DropDownStyle 值。

| 值 | 说明 |
|---|---|
| DropDown | 组合框的文本部分可编辑，用户可以输入值。他们还可以单击箭头按钮以显示值的下拉列表。 |
| DropDownList | 文本部分不可编辑。用户必须从列表中进行选择。 |
| Simple | 这与 DropDown 类似，只不过列表始终可见。 |

