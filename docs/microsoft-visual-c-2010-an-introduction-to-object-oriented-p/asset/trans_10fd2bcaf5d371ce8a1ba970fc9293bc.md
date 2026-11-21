

- 13. 从工具箱中拖动一个 PictureBox 到窗体上。选择其 Image 属性。一个对话框允许你浏览图像。在可下载的学生文件的 Chapter.12 文件夹中找到 AbeLincoln 文件并选择导入。调整窗体的大小以及标签和图片框的大小和位置，使窗体上的一切看起来都美观。参见图 12-44。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_614_0.png)

图 12-44 PictureBox 中带有图像的 LincolnForm

AbeLincoln 文件从 www.free-graphics.com 获得。你可以访问该网站下载其他图像用于自己的应用程序。你还应该在 Web 上搜索“free clip art”及类似短语。

- 14. 在解决方案资源管理器中，双击 Form1.cs 或单击设计屏幕顶部的 Form1.cs[Design] 选项卡。在 Bed and Breakfast 窗体上，双击 Lincoln Room 复选框，并将以下 if 语句添加到 LincolnCheckBox_CheckedChanged() 方法中：

```
private void LincolnCheckBox_CheckedChanged(object sender, EventArgs e)
{
    if (LincolnCheckBox.Checked)
    {
        LincolnForm lincolnForm = new LincolnForm();
        lincolnForm.ShowDialog();
        lincolnCheckBox.Checked = false;
    }
}
```

- 15. 保存项目并执行它。当 Bed and Breakfast 窗体出现时，单击任一复选框——相应的信息窗体将出现。关闭它，然后单击另一个复选框。同样，相应的窗体将出现。

- 16. 关闭所有窗体。

## 向窗体添加单选按钮

接下来，你将向 Bed and Breakfast 窗体添加更多控件。当用户必须从互斥选项中选择时，通常使用单选按钮。

向项目添加单选按钮：

- 1. 如果 BedAndBreakfast 项目尚未打开，请打开它。在主窗体的设计视图中，向窗体添加一个按钮，以图 12-45 作为位置的大致指南。将按钮的 Name 属性更改为 mealButton，将按钮的 Text 更改为 Click for meal options。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_615_0.png)

图 12-45 添加了按钮的 BedAndBreakfast 窗体

- 2. 从主菜单中选择 Project，单击 Add New Item，然后单击 Windows Form。将窗体命名为 BreakfastOptionForm 并单击 Add。在新窗体上，进行以下更改：
  - 将窗体的 BackColor 设置为 Yellow。
  - 向窗体拖动一个标签。为其指定适当的名称并将其 Text 设置为 Select your breakfast option。
  - 向窗体拖动三个单选按钮。分别将它们的 Text 属性设置为 Continental、Full 和 Deluxe。分别将它们的 Name 设置为 contButton、fullButton 和 deluxeButton。
  - 向窗体拖动一个标签，然后将其 Text 设置为 Price:，Name 设置为 priceLabel。将 Font 属性设置得比窗体上其他组件稍大一些。

所有这些控件的大致位置请参见图 12-46。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_616_0.png)

图 12-46 开发 BreakfastOptionForm

- 3. 双击 BreakfastOptionForm 的标题栏以生成名为 BreakfastOptionForm_Load() 的方法。在此方法中，你可以键入每次创建窗体时执行的语句。在 BreakfastOptionForm 类中添加以下语句，这些语句声明三个表示不同早餐选项价格的常量。在 BreakfastOptionForm_Load() 方法中，当窗体加载时，默认将 priceLabel 的 Text 设置为最低价格。

```
public partial class BreakfastOptionForm : Form
{
    private const double CONT_BREAKFAST_PRICE = 6.00;
    private const double FULL_BREAKFAST_PRICE = 9.95;
    private const double DELUXE_BREAKFAST_PRICE = 16.50;
    public BreakfastOptionForm()
    {
        InitializeComponent();
    }
    private void BreakfastOptionForm_Load(object sender, EventArgs e)
    {
        priceLabel.Text = "Price: " +
            CONT_BREAKFAST_PRICE.ToString("C");
    }
}
```

- 4. 返回 BreakfastOptionForm 的设计视图并双击 Continental 早餐单选按钮。当你看到生成的 CheckedChanged() 方法时，添加一条语句，当用户做出该选择时将 priceLabel 设置为 Continental 早餐价格：

```
private void contButton_CheckedChanged(object sender, EventArgs e)
{
    priceLabel.Text = "Price: " +
    CONT_BREAKFAST_PRICE.ToString("C");
}
```

- 5. 返回 BreakfastOptionForm 的设计视图，双击 Full 早餐单选按钮，并向生成的方法中添加一条语句，当用户做出该选择时将 priceLabel 设置为 Full 早餐价格：

```
private void fullButton_CheckedChanged(object sender, EventArgs e)
{
    priceLabel.Text = "Price: " +
    FULL_BREAKFAST_PRICE.ToString("C");
}
```

- 6. 返回 BreakfastOptionForm 的设计视图，双击 Deluxe 早餐单选按钮，并向生成的方法中添加一条语句，当用户做出该选择时将 priceLabel 设置为 Deluxe 早餐价格：

```
private void deluxeButton_CheckedChanged(object sender, EventArgs e)
{
    priceLabel.Text = "Price: " +
    DELUXE_BREAKFAST_PRICE.ToString("C");
}
```

- 7. 在解决方案资源管理器中，双击 Form1.cs 文件以查看原始窗体。双击 Click for meal options 按钮。当生成 Click() 方法时，添加以下代码，以便在用户单击按钮时加载 BreakfastOptionForm。

```
private void mealButton_Click(object sender,
    EventArgs e)
{
    BreakfastOptionForm breakfastForm = new BreakfastOptionForm();
    breakfastForm.ShowDialog();
}
```

- 8. 保存项目并执行它。当 BedAndBreakfast 窗体出现时，确认 BelleAire Suite 和 Lincoln Room 复选框仍能正常工作，单击它们时显示其信息窗体。然后单击 **点击获取餐饮选项按钮**。默认情况下，已选择 Continental 早餐选项，如图 12-47 所示，因此价格为 $6.00。单击其他单选按钮选项，确认每个选项都能正确更改早餐价格。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_618_0.png)

图 12-47 已选择 Continental 早餐单选按钮的 BreakfastOptionForm

- 9. 关闭所有窗体并关闭 Visual Studio。

## 章节摘要

- Control 类为窗体和按钮等 GUI 对象提供定义。Control 有 26 个直接派生类，这些类还有其他派生类。每个 Control 拥有 80 多个公共属性和 20 个受保护属性。例如，每个 Control 都有 Font 和 ForeColor，用于决定其文本的显示方式，并且每个 Control 都有 Width 和 Height。

- 使用 Visual Studio IDE 设计 GUI 应用程序时，大部分代码会自动生成。

- 你使用 Font 类来更改窗体上打印文本的外观。在窗体上设计标签、按钮或其他控件时，最简单的方法是从属性列表中选择 Font。Font 类包含多个重载构造函数。

- LinkLabel 类似于 Label；它是 Label 的子类，但提供了将用户链接到其他来源（如网页或文件）的附加功能。

- Color 类包含大量可与控件一起使用的预定义颜色。

- CheckBox 对象是用户可以单击以选择或取消选择选项的 GUI 小部件。当窗体包含多个 CheckBox 时，任何数量的 CheckBox 可以同时被选中或取消选中。单选按钮与复选框类似，但当它们放置在窗体上时，一次只能选择一个单选按钮——选择任何单选按钮会自动取消选择其他按钮。CheckBox 和 RadioButton 对象都具有值为 true 或 false 的 Checked 属性。

- PictureBox 是一个控件，你可以在其中显示来自位图、图标、JPEG、GIF 或其他图像文件类型的图形。与按钮或标签一样，你可以通过在 Visual Studio IDE 中将其控件拖动到窗体上来轻松添加 PictureBox。

- ListBox、ComboBox 和 CheckedListBox 对象派生自 ListControl。列表控件使你能够显示用户可以单击选择的项目列表。使用 ListBox 时，你可以通过适当设置 SelectionMode 属性来允许用户进行单个选择或多个选择。ComboBox 与 ListBox 类似，但它显示一个额外的编辑字段，以允许用户从列表中选择或输入新文本。CheckedListBox 也与 ListBox 类似，每个所需项目左侧都带有复选框。

- MonthCalendar 和 DateTimePicker 控件允许你检索日期和时间信息。

- 在 IDE 中将控件放置在窗体上时，你可以将它们拖动到任何位置以实现所需效果。当你将多个控件拖动到窗体上时，会出现蓝色对齐线，帮助你将新控件与已存在的控件对齐。你也可以使用属性列表中的 Location 属性来指定位置。Anchor、Dock 和 Padding 属性有助于确定控件在窗体中的大小和位置。窗体还具有 MinimumSize 属性和 MaximumSize 属性。每个属性都有两个值——Width 和 Height。有多种类型的 ContainerControl 可用于容纳控件。例如，你可以使用 GroupBox 或 Panel 在窗体上对相关控件进行分组。当你移动 GroupBox 或 Panel 时，其所有控件都会作为一个组移动。

- 你在 Windows 环境中使用的许多程序包含一个菜单条，即出现在窗体或窗口标题栏下方的常规选项水平列表。当你单击一个

