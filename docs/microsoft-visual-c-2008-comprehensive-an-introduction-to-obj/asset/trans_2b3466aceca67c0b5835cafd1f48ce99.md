

![](img/eb7f478c8faf5839c481ed4df6f56c8b_512_0.png)

图 11-12 添加复选框代码后 PattysPizza 程序的典型执行情况

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;

namespace PattysPizza
{
    public partial class Form1 : Form
    {
        private const double BASE_PRICE = 12.00;
        private const double TOPPING_PRICE = 1.25;
        private double price = BASE_PRICE;

        public Form1()
        {
            InitializeComponent();
        }
    }
}
```

图 11-13 PattysPizza 应用程序的 Form1.cs 文件，显示复选框 CheckedChanged 方法（续）

```
private void sausageCheckBox_CheckedChanged(object sender, EventArgs e)
{
    if (sausageCheckBox.Checked)
        price += TOPPING_PRICE;
    else
        price -= TOPPING_PRICE;
    totalLabel.Text = "Total is " + price.ToString("C");
}

private void pepperoniCheckBox_CheckedChanged(object sender, EventArgs e)
{
    if (pepperoniCheckBox.Checked)
        price += TOPPING_PRICE;
    else
        price -= TOPPING_PRICE;
    totalLabel.Text = "Total is " + price.ToString("C");
}

private void onionCheckBox_CheckedChanged(object sender, EventArgs e)
{
    if (onionCheckBox.Checked)
        price += TOPPING_PRICE;
    else
        price -= TOPPING_PRICE;
    totalLabel.Text = "Total is " + price.ToString("C");
}

private void oliveCheckBox_CheckedChanged(object sender, EventArgs e)
{
    if (oliveCheckBox.Checked)
        price += TOPPING_PRICE;
    else
        price -= TOPPING_PRICE;
    totalLabel.Text = "Total is " + price.ToString("C");
}
}
```

图 11-13（续）

同样，您可以为 `RadioButton` 对象添加相应的代码。例如，假设收取 2.00 美元的送货费，但自取披萨或店内用餐的客户无需额外付费。`deliverRadioButton_CheckedChanged()` 方法的代码如图 11-14 所示。当用户选择 `deliverRadioButton` 时，会向总价添加 2.00 美元。当用户选择其他 `RadioButton` 之一时，`deliverRadioButton` 将取消选中，并且 2.00 美元的费用将从总价中移除。

## 第十一章

```
private void deliverRadioButton_CheckedChanged(object sender, EventArgs e)
{
    const double DELIVERY_CHARGE = 2.00;
    if (deliverRadioButton.Checked)
        price += DELIVERY_CHARGE;
    else
        price -= DELIVERY_CHARGE;
    totalLabel.Text = "Total is " + price.ToString("C");
}
```

图 11-14 deliverRadioButton_CheckedChanged() 方法

## 两真一假：使用复选框和单选按钮对象

- 复选框对象是用户可以单击以选择或取消选择选项的 GUI 小部件；当窗体包含多个复选框时，任意数量的复选框可以同时被选中或取消选中。
- 单选按钮与复选框类似，但当它们放置在窗体上时，一次只能选择一个单选按钮——选择任何单选按钮都会自动取消选择其他按钮。
- 复选框的默认事件是 CheckBoxChanged()，单选按钮的默认事件是 RadioButtonChanged()。

当应用程序启动时，有时您希望复选框或单选按钮默认被选中。如果是这样，可以将复选框或单选按钮的 Checked 属性设置为 true。

## 向窗体添加 PictureBox

PictureBox 是一个控件，您可以在其中显示来自位图、图标、JPEG、GIF 或其他图像文件类型的图形。与按钮或标签一样，您可以轻松地在 Visual Studio IDE 中将 PictureBox 控件拖放到窗体上。表 11-8 显示了 PictureBox 的常用属性和默认事件。

| 属性或方法 | 说明 |
| :--- | :--- |
| Image | 设置在 `PictureBox` 中显示的图像 |
| SizeMode | 控制 `PictureBox` 中图像的大小和位置；值为 `Normal`、`StretchImage`（将图像调整大小以适应 `PictureBox`）、`AutoSize`（将 `PictureBox` 调整大小以适应图像）和 `CenterImage`（将图像居中于 `PictureBox` 中） |
| Click() | 用户单击 `PictureBox` 时生成的默认事件 |

表 11-8 常用的 PictureBox 属性和默认事件

图 11-15 显示 IDE 中的一个新项目。以下任务已完成：

- 已启动一个项目。
- 窗体的 Text 属性已更改为“Save Money”。
- 窗体的 BackColor 属性已更改为白色。
- 已将标签拖放到窗体上，并更改了其 Text 和 Font。
- 已将 PictureBox 拖放到窗体上。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_515_0.png)

图 11-15 包含 PictureBox 的窗体的 IDE

在图 11-15 中，在屏幕右侧的属性列表中，Image 属性设置为 none。如果单击带有省略号的按钮，将出现“选择资源”窗口，如图 11-16 左侧所示。单击“导入”按钮时，可以浏览存储的图像。选择一张图像后，您将在“选择资源”窗口中看到预览，如图 11-16 右侧所示。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_516_0.png)

![](img/eb7f478c8faf5839c481ed4df6f56c8b_516_1.png)

图 11-16 选择图像前后的“选择资源”窗口

单击“确定”后，图像将出现在 PictureBox 中，如图 11-17 所示。在 IDE 右侧的解决方案资源管理器中，请注意 dollar.jpg 文件已添加到项目中。（您可以调整 PictureBox 的大小，以便图像清晰显示。）

![](img/eb7f478c8faf5839c481ed4df6f56c8b_516_2.png)

图 11-17 插入了图像的 SaveMoney 项目

如果检查生成的代码，可以找到实例化 PictureBox（默认名为 pictureBox1）的语句以及设置其属性（如 Size 和 Location）的语句。

## 两真一假：向窗体添加 PictureBox

- 1. PictureBox 是一个控件，您可以在其中显示来自位图、图标、JPEG、GIF 或其他图像文件类型的图形。
- 2. PictureBox 的默认事件是 Loading()。
- 3. PictureBox 的 Image 属性保存存储图片的文件名。

错误的陈述是 #2。默认事件是 Click()。

## 向窗体添加 ListBox、CheckedListBox 和 ComboBox 控件

按钮、单选按钮和复选框代表一个 GUI 家族，因为它们都源自 ButtonBase 类并共享某些特征。同样，ListBox、ComboBox 和 CheckedListBox 对象源自同一家族——它们都是源自 ListControl 的列表类型小部件。当然，它们也是控件，因此从 Control 类继承了 Text 和 BackColor 等属性。其他属性更具体于列表类型对象。表 11-9 描述了一些常用的 ListBox 属性。

| 属性或方法 | 说明 |
| :--- | :--- |
| Items | ListBox 中的项集合；通常这些项是字符串，但也可以是其他类型的对象 |
| MultiColumn | 指示显示是否可以为多列 |
| SelectedIndex | 返回所选项的索引。如果未选择任何项，则值为 -1。否则，它是 0 到 n - 1 之间的值，其中 n 是 ListBox 中的项数。 |
| SelectedIndices | 返回所有所选索引的集合（当 SelectionMode 大于 One 时） |
| SelectedItem | 返回所选项的引用 |
| SelectedItems | 返回所选项的集合（当 SelectionMode 大于 One 时） |
| SelectionMode | 确定可以选择多少项（参见表 11-10） |
| Sorted | 设置为 true 时对项进行排序 |
| SelectedIndexChanged() | 所选索引更改时生成的默认事件 |

图 11-18 显示窗体上的典型 ListBox。ListBox 控件使您能够显示用户可以单击选择的项列表。将 ListBox 拖放到窗体后，您可以选择其 Items 属性并在字符串集合编辑器中键入列表，如图 11-18 右侧所示。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_518_0.png)

图 11-18 正在填充 ListBox 的字符串集合编辑器以及窗体上的完成的 ListBox

使用图 11-18 中的字符串填充字符串集合编辑器后，将在 InitializeComponent() 方法中生成以下代码：

```
this.listBox1.Items.AddRange(new object[] {
    "English",
    "Math",
    "Biology",
    "Chemistry",
    "Spanish",
    "" });
```

使用 ListBox，您可以通过适当设置 SelectionMode 属性来允许用户进行单选或多选。例如，当 SelectionMode 属性设置为 One 时，用户只能从 ListBox 中进行单次选择。当 SelectionMode 设置为 MultiExtended 时，按住 Shift 并单击鼠标或按住 Shift 并按下方向键之一（上、下、左、右）会将选择范围扩展到从先前选定的项到当前项。按住 Ctrl 并单击鼠标会选择或取消选择列表中的一项。表 11-10 列出了可能的 SelectionMode 值。

> 注意 当 SelectionMode 属性设置为 SelectionMode.MultiSimple 时，单击鼠标或按空格键以选择或取消选择列表中的一项。

