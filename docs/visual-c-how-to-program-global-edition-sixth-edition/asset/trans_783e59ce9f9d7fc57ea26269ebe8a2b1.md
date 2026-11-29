

或者，您可以通过在“属性”窗口中查看 Items 属性，以可视方式向 ListBox 和 CheckedListBox 添加项。单击省略号按钮将打开“字符串集合编辑器”，其中包含用于添加项的文本区域；每个项单独占一行（图 15.17）。随后，Visual Studio 会编写代码，将这些字符串添加到 InitializeComponent 方法内的 Items 集合中。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_658_0.png)

### 图 15.17 | 字符串集合编辑器。

图 15.18 使用类 ListBoxTestForm 向列表框 displayListBox 添加、移除和清除项。类 ListBoxTestForm 使用文本框 inputTextBox 允许用户输入新项。当用户单击“添加”按钮时，新项会出现在 displayListBox 中。同样，如果用户选择某项并单击“移除”，则该项会被删除。单击“清除”时，会删除 displayListBox 中的所有条目。用户通过单击“退出”来终止应用程序。

addButton_Click 事件处理程序（第 20–24 行）调用列表框中 Items 集合的 Add 方法。该方法接受一个字符串作为要添加到列表框 Items 集合中的项。在此例中，使用的字符串是来自 inputTextBox 的用户输入（第 22 行）。添加项后，inputTextBox.Text 会被清除（第 23 行）。

removeButton_Click 事件处理程序（第 27–34 行）使用 RemoveAt 方法从列表框中移除一项。事件处理程序 removeButton_Click 首先使用属性 SelectedIndex 确定选定的是哪个索引。如果 SelectedIndex 不是 -1（即已选中某项），则第 32 行移除与所选索引对应的项。

```csharp
// Fig. 15.18: ListBoxTestForm.cs
// Program that adds, removes and clears ListBox items.

using System;
using System.Windows.Forms;

namespace ListBoxTest
{
// Form uses a TextBox and Buttons to add,
// remove, and clear ListBox items
public partial class ListBoxTestForm : Form
{
// constructor
public ListBoxTestForm()
{
    InitializeComponent();
}

// add new item to ListBox (text from input TextBox)
// and clear input TextBox
private void addButton_Click(object sender, EventArgs e)
{
    displayListBox.Items.Add(inputTextBox.Text);
    inputTextBox.Clear();
}

// remove item if one is selected
private void removeButton_Click(object sender, EventArgs e)
{
    // check whether item is selected; if so, remove
    if (displayListBox.SelectedIndex != -1)
        displayListBox.Items.RemoveAt(displayListBox.SelectedIndex);

}

// clear all items in ListBox
private void clearButton_Click(object sender, EventArgs e)
{
    displayListBox.Items.Clear();
}

// exit app
private void exitButton_Click(object sender, EventArgs e)
{
    Application.Exit();
}

}
}
```

### 图 15.18 | 添加、移除和清除列表框项的程序。（第 1 部分，共 3 部分。）

a) 添加 Dog、Cat 和 Chicken 且在添加 Cow 之前的 GUI

![](img/0bb58a0bf8cd9ce396869b1f2d921360_659_0.png)

b) 添加 Cow 且在删除 Chicken 之前的 GUI

![](img/0bb58a0bf8cd9ce396869b1f2d921360_659_1.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_660_0.png)

### 图 15.18 | 添加、移除和清除列表框项的程序。（第 3 部分，共 3 部分。）

ClearButton_Click 事件处理程序（第 37–40 行）调用 Items 集合的 Clear 方法（第 39 行）。这将移除 displayListBox 中的所有条目。最后，事件处理程序 exitButton_Click（第 43–46 行）通过调用 Application.Exit 方法（第 45 行）终止应用程序。

## 15.7 CheckedListBox 控件

CheckedListBox 控件派生自 ListBox，并为每个项显示一个复选框。可以通过 Add 和 AddRange 方法或通过“字符串集合编辑器”添加项。CheckedListBox 允许勾选多个项，但项的选择更具限制性。SelectionMode 属性的唯一值为 None 和 One。One 允许单选，而 None 不允许任何选择。因为项必须先被选择才能被勾选，所以如果希望允许用户勾选项，必须将 SelectionMode 设置为 One。因此，在 One 和 None 之间切换 SelectionMode 属性，实际上是在启用和禁用用户勾选列表项的功能之间进行切换。CheckedListBox 的常用属性、方法和事件如图 15.19 所示。

> **常见编程错误 15.1**
> 如果您尝试在 CheckedListBox 的“属性”窗口中将 SelectionMode 属性设置为 Multiple、Single 或 NotExtended，IDE 将显示错误消息。如果以编程方式设置此值，将发生运行时错误。

每当用户勾选或取消勾选 CheckedListBox 项时，都会发生 ItemCheck 事件。事件参数属性 CurrentValue 和 NewValue 分别返回项当前状态和新状态的 CheckState 值。通过比较这些值，您可以确定 CheckedListBox 项是被勾选还是取消勾选。CheckedListBox 控件保留了 SelectedItems 和 SelectedIndices 属性（它们从类 ListBox 继承而来）。不过，它还包含 CheckedItems 和 CheckedIndices 属性，用于返回有关已勾选项和索引的信息。

| CheckedListBox 属性、方法和事件 | 说明 |
| :--- | :--- |
| 常用属性 | （ListBox 的所有属性、方法和事件均由 CheckedListBox 继承。） |
| CheckedItems | 仅在运行时可访问。以 CheckedListBox.CheckedItemCollection 形式返回已勾选项的集合。这与所选项不同，所选项是高亮显示的（但不一定被勾选）。任何给定时间最多只能有一个所选项。 |
| CheckedIndices | 仅在运行时可访问。以 CheckedListBox.CheckedIndexCollection 形式返回所有已勾选项的索引。 |
| CheckOnClick | 当为 true 且用户单击某项时，该项既会被选择，也会被勾选或取消勾选。默认情况下，此属性为 false，这意味着用户必须先选择某项，然后再单击它一次才能勾选或取消勾选。 |
| SelectionMode | 确定是否可以选择和勾选项。可能的值为 One（默认值；允许放置多个勾选）或 None（不允许放置任何勾选）。 |
| 常用方法 GetItemChecked | 接受一个索引，如果对应项已被勾选，则返回 true。 |
| 常用事件（事件参数 ItemCheckEventArgs）ItemCheck | 当某项被勾选或取消勾选时生成。 |
| ItemCheckEventArgs 属性 CurrentValue | 指示当前项是否已被勾选或未被勾选。可能的值为 Checked、Unchecked 和 Indeterminate。 |
| Index | 返回更改项的从零开始的索引。 |
| NewValue | 指定项的新状态。 |

### 图 15.19 | CheckedListBox 属性、方法和事件。

在图 15.20 中，类 CheckedListBoxTestForm 使用 CheckedListBox 和 ListBox 来显示用户选择的图书。CheckedListBox 允许用户选择多个标题。在“字符串集合编辑器”中，为一些 Deitel 图书添加了项：C、C++、Java、Internet & WWW、Visual Basic、Visual C++ 和 Visual C#（缩写 HTTP 代表“How to Program”）。ListBox（名为 displayListBox）显示用户的选择。在随本示例附带的屏幕截图中，CheckedListBox 位于左侧，ListBox 位于右侧。

```csharp
// Fig. 15.20: CheckedListBoxTestForm.cs
// Using a CheckedListBox to add items to a display ListBox

using System.Windows.Forms;

namespace CheckedListBoxTest
{
    // Form uses a checked ListBox to add items to a display ListBox
    public partial class CheckedListBoxTestForm : Form
    {
        // constructor
        public CheckedListBoxTestForm()
        {
            InitializeComponent();
        }

        // item checked or unchecked
        // or add or remove from display ListBox
        private void itemCheckedListBox_ItemCheck(
            object sender, ItemCheckEventArgs e)
        {
            // obtain reference of selected item
            string item = itemCheckedListBox.SelectedItem.ToString();

            // if item checked, add to ListBox
            // otherwise remove from ListBox
            if (e.NewValue == CheckState.Checked)
            {
                displayListBox.Items.Add(item);
            }
            else
            {
                displayListBox.Items.Remove(item);
            }
        }
    }
}
```

### 图 15.20 | 使用 CheckedListBox 向显示 ListBox 添加项。（第 1 部分，共 2 部分）

![](img/0bb58a0bf8cd9ce396869b1f2d921360_662_0.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_662_1.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_662_2.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_662_3.png)

### 图 15.20 | 使用 CheckedListBox 向显示 ListBox 添加项。（第 2 部分，共 2 部分。）

当用户在 itemCheckedListBox 中勾选或取消勾选某项时，会发生 ItemCheck 事件，事件处理程序 itemCheckedListBox_ItemCheck（第 19–35 行）将执行。if...else 语句（第 27–34 行）确定用户是勾选了还是取消勾选了

