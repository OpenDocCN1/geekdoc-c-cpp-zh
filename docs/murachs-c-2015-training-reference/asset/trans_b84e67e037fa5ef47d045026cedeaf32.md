

## 一个带有垂直排列的三个子窗体的 MDI 应用程序

![](img/71238040e6ebdb807ff663de9d2d2b61_838_0.png)

## 创建并显示子窗体新实例的代码

```
private void mnuNewFutureValue_Click(object sender, EventArgs e)
{
    Form newForm = new frmFutureValue();
    newForm.MdiParent = this;
    newForm.Show();
}
```

## 引用活动子窗体的代码

```
private void mnuClose_Click(object sender, EventArgs e)
{
    Form activeForm = this.ActiveMdiChild;
    if (activeForm != null)
        activeForm.Close();
}
```

## 垂直排列子窗体的代码

```
private void mnuTileVertical_Click(object sender, EventArgs e)
{
    this.LayoutMdi(MdiLayout.TileVertical);
}
```

## 退出应用程序并关闭所有子窗体的代码

```
private void mnuExit_Click(object sender, EventArgs e)
{
    Application.Exit();
}
```

## 说明

- 可以通过将菜单条的 MdiWindowListItem 属性设置为菜单名称，在菜单中显示打开的子窗体列表。此类列表通常显示在“窗口”菜单中。
- 在此示例中，操作菜单存储在子窗体中。当包含该菜单的子窗体为活动窗体时，此菜单会出现在父窗体中。

## 如何向窗体添加工具栏

本章前面，你学习了如何向窗体添加菜单以提供对应用程序功能的访问。现在，你将学习如何添加工具栏。大多数情况下，工具栏上的按钮会复制菜单系统提供的功能。但是，工具栏按钮允许用户通过单击一次来访问这些功能。

### 如何创建工具栏

要创建 *工具栏*，你向窗体添加一个 ToolStrip 控件。与 MenuStrip 控件一样，此控件出现在组件设计器托盘中。然后，默认情况下，此控件停靠在窗体顶部（位于窗体上任何菜单下方）并横跨窗体的整个宽度。

图 25-8 展示了两个工具栏示例。这里，第一个工具栏包括用于保存、打印、剪切和粘贴等功能的标准工具栏按钮。你可以使用工具栏的智能标签菜单中的“插入标准项”命令来创建这样的工具栏。第二个工具栏有两个自定义按钮，允许用户显示“未来值”或“折旧”窗体。要添加自定义按钮，可以使用此图中显示的“项集合编辑器”。

默认情况下，你添加到工具栏的每个按钮都显示一个图形图像。要指定按钮的图像，可以使用按钮的 Image 属性来显示一个对话框，以便选择图像。例如，在此图中，第二个工具栏中的两个按钮使用存储在 bmp 文件中的图像，这些 bmp 文件与窗体存储在同一目录中。如果你有使用计算机图形的经验，可以创建自己的图像。或者，你可能能够在 Internet 上找到可使用的图像。

在为按钮指定了合适的图像后，你需要设置 ToolTipText 属性，该属性指定当用户将鼠标指针放在按钮上时显示的文本。此文本称为 *工具提示*，很重要，因为用户通常很难仅从按钮的图像中确定按钮的功能。例如，没有工具提示，很难确定第二个工具栏中两个自定义按钮的功能。但是，如果用户指向第一个按钮，它将显示一个工具提示，内容为“打开新的未来值窗体”，这让用户清楚地知道按钮的作用。

为按钮包含工具提示的替代方案是在按钮本身上包含文本。要做到这一点，你将按钮的 DisplayStyle 属性设置为 Text 或 ImageAndText，并将 Text 属性设置为要显示的文本。

默认情况下，你添加到工具栏的项显示为标准推送按钮。但是，你可以通过在“项集合编辑器”对话框顶部的组合框中选择不同类型的项来创建其他类型的工具栏项。例如，如果从此组合框中选择 DropDownButton，你可以创建一个从按钮下拉的菜单。经过少量实验，你应该能够使用此对话框向工具栏添加各种控件。

## 带有标准项的 ToolStrip

![](img/71238040e6ebdb807ff663de9d2d2b61_840_0.png)

## 带有两个自定义按钮的 ToolStrip

![](img/71238040e6ebdb807ff663de9d2d2b61_840_1.png)

## ToolStrip 的“项集合编辑器”对话框

![](img/71238040e6ebdb807ff663de9d2d2b61_840_2.png)

## 说明

- 要创建 *工具栏*，请向窗体添加 ToolStrip 控件。默认情况下，工具栏停靠在窗体顶部（位于菜单下方）并横跨窗体宽度。
- 要插入上面显示的标准项，请从 ToolStrip 控件的智能标签菜单中选择“插入标准项”命令。
- 要显示工具栏的“项集合编辑器”对话框，请从 ToolStrip 控件的智能标签菜单中选择“编辑项”命令。你可以使用此对话框向工具栏添加按钮并设置这些按钮的属性。
- 要在按钮上包含图像，可以使用按钮的 Image 属性来显示一个对话框，以便为按钮指定图像文件。此对话框支持大多数现代图像文件格式，包括 gif、jpg、bmp、wmf 和 png。
- 要指定用户用鼠标指向按钮时显示的文本（称为 *工具提示*），可以在按钮的 ToolTipText 属性中输入文本。

## 如何编写与工具栏配合使用的代码

在为窗体创建工具栏后，你需要添加使其工作的代码。要做到这一点，你可以编写类似于图 25-9 中所示的事件处理程序。

第一个示例处理工具栏上“未来值”按钮的 Click 事件。此事件处理程序使用“新建未来值”菜单项的 PerformClick 方法来执行该事件处理程序。这样，你就不必重复创建和显示窗体的代码。

第二个示例显示或隐藏工具栏。在此示例中，主菜单中添加了一个“视图”菜单，该菜单包含一个名为 mnuToolbar 的单个菜单项。该项使用复选标记来指示是否显示工具栏。每次单击此类菜单项时，已选中的项应变为未选中，反之亦然，名为 tlbMain 的工具栏应相应地隐藏或显示。

此菜单项 Click 事件的代码使用菜单项的 Checked 属性来确定当前是否显示工具栏。如果是，该方法将此属性设置为 false 以删除复选标记，并将工具栏的 Visible 属性设置为 false 以将其隐藏。相反，如果菜单项的 Checked 属性为 false，则将其设置为 true 以显示复选标记，并将工具栏的 Visible 属性设置为 true 以显示工具栏。

编写此处理程序的另一种方法如下：

```
mnuToolbar.Checked = !mnuToolbar.Checked;
tlbMain.Visible = !tlbMain.Visible;
```

这里，非运算符 (!) 用于反转菜单项的 Checked 属性和工具栏的 Visible 属性的值。虽然此代码不如此图中的代码易于理解，但此类代码常被使用。

## ToolStrip 上按钮 Click 事件的代码

```
private void btnFutureValue_Click(object sender, EventArgs e)
{
    mnuNewFutureValue.PerformClick();
}
```

## 显示或隐藏工具栏的“视图”菜单

![](img/71238040e6ebdb807ff663de9d2d2b61_842_0.png)

## 根据菜单选择显示或隐藏工具栏的代码

```
private void mnuToolbar_Click(object sender, EventArgs e)
{
    if (mnuToolbar.Checked == true)
    {
        mnuToolbar.Checked = false;
        tlbMain.Visible = false;
    }
    else if (mnuToolbar.Checked == false)
    {
        mnuToolbar.Checked = true;
        tlbMain.Visible = true;
    }
}
```

## 说明

- 你使用工具栏中按钮的 Click 事件来响应用户单击该按钮。
- 你可以使用菜单项的 Checked 属性来处理显示在项左侧的复选标记。
- 你可以使用控件的 Visible 属性来显示或隐藏控件。

