

## Bemerkungen

- 现在，为按钮配备比我们在此演示的更重要的新属性、方法和事件，对您来说应该不再困难。

- 您只能重写那些自身拥有此类事件的控件的 OnPaint 事件（例如 TextBox 就不可能）。

## R55 开发颜色选择组件

在本示例中，我们将展示在 Visual Studio 中开发自定义控件并将其添加到工具箱是多么简单。

以我们已熟悉的 ComboBox 为例，对其进行修改，以便以后无需额外编程即可显示 16 种基本颜色，并通过 SelectedColor 属性进行查询。或者，这些信息也可以通过 SelectedColorChange 事件提供。

## 准备工作

打开一个新的 Windows 控件库项目，并将其命名为 ColorComboBox。在新创建的项目中删除已有的用户控件，并通过“项目 | 添加新项”创建一个名为 ColorComboBox.cs 的新“自定义控件”。

## 源代码

切换到代码视图：

```
using System.Text;
using System.Windows.Forms;

namespace ColorComboBox
{
    public partial class ColorComboBox : Control
    {
        ...
    }
}
```

创建成品组件的第一步通常是从已有的控件派生。因此，请按如下方式修改第一行：

```
public partial class ColorComboBox : ComboBox
```

首先，为新事件提供的信息创建另一个类：

```
public class ColorChangeEventArgs : EventArgs
{
    public ColorChangeEventArgs() {}
    private Color fColor;
    public Color SelectedColor // Eigenschaft
    {
        get { return fColor; }
        set { fColor = value; }
    }
}
```

现在我们可以声明事件委托：

```
public delegate void ColorChangeEventHandler(object sender, ColorChangeEventArgs e);
```

现在回到实际类 ColorComboBox 的主体中：

```
public class ColorComboBox : ComboBox
{
```

我们的新事件 SelectedColorChange 必须是上面声明的委托 ColorChangeEventHandler 类型：

```
public event ColorChangeEventHandler SelectedColorChange;
```

已存在一个构造函数：

```
public ColorComboBox()
{
    InitializeComponent();
}
```

只读属性 SelectedColor 通过 ComboBox 中的选定索引来确定：

```
public Color SelectedColor
{
    get
    {
        switch (this.SelectedIndex)
        {
            case 0 : return Color.Blue;
            case 1 : return Color.Red;
            case 2 : return Color.Green;
            ...
            case 15 : return Color.Black;
            default : return Color.White;
        }
    }
}
```

我们本打算在构造函数中为 ComboBox 生成 16 个条目，但 IDE 却让我们计划落空。当从工具箱插入控件时，构造函数也会被执行，因此会生成 16 个条目。这本身没问题，但 IDE 过于“贴心”，在窗体构造函数中就保存了这 16 个条目，并在运行时再次生成。加上控件本身的 16 个条目，总数就变成了 32 个，这显然不是设计者的本意。

更好的解决方案是在稍后生成这些项。即使已有项存在，也会使用 Clear 可靠地将其删除。因此，请重写 InitLayout 方法：

```
protected override void InitLayout()
{
    base.InitLayout();
    this.Items.Clear();
    for (int i=0; i<16; i++)
        this.Items.Add("1");
}
```

为了绘制各个条目，我们重写 OnDrawItem 方法：

```
protected override void OnDrawItem(DrawItemEventArgs e)
{
    base.OnDrawItem(e);
    switch (e.Index)
    {
        case 0 : e.Graphics.FillRectangle(Brushes.Blue, e.Bounds); break;
        case 1 : e.Graphics.FillRectangle(Brushes.Red, e.Bounds); break;
        case 2 : e.Graphics.FillRectangle(Brushes.Green, e.Bounds); break;
        ...
        case 15 : e.Graphics.FillRectangle(Brushes.Black, e.Bounds); break;
    }
}
```

最后只剩下触发 SelectedColorChange 事件：

```
protected override void OnSelectedIndexChanged(EventArgs e)
```

如果已分配事件处理程序：

```
if(SelectedColorChange!=null)
{
```

...我们创建并参数化 ColorChangeEventArgs 类的新实例：

```
ColorChangeEventArgs args = new ColorChangeEventArgs();
args.SelectedColor = this.SelectedColor;
```

通过简单调用它来触发事件：

```
SelectedColorChange(this, args);
    }
}
```

## 创建新控件

通过“生成 | 生成 ColorComboBox”菜单编译项目。

选择“工具 | 选择工具箱项...”菜单，然后在“.NET Framework 组件”页面中，单击“浏览”按钮，选择刚刚生成的程序集 ColorComboBox.dll（位于项目文件夹的 \bin\Debug 子目录中）。

您的新控件最初会出现在工具箱的最上方：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_171_0.png)

## 测试程序

打开一个新的普通 Windows 窗体应用程序项目，并将 ColorComboBox 放置在窗体上。为 SelectedColorChange 事件添加以下代码：

```
private void colorComboBox1_SelectedColorChange(object sender,
    ColorComboBox.ColorChangeEventArgs e)
{
    this.BackColor = e.SelectedColor;
}
```

现在您可以验证新组件的功能，并随意给窗体上色：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_172_0.png)

## R56 编程数字显示组件

在某些程序中，人们希望用于输出数值的显示能给人一种“技术感”。例如，可以用 7 段数码管代替标签。

我们开发一个用于显示最多十位整数值的 7 段数码管组件。段数可以自由设定。无需调整组件大小，因为尺寸由段数决定。

实现方式有两种主要方案：

- 显示不同的位图（数字 0 ... 9）
- 通过 Line 或 Polyline 命令绘制图形

第一种方案在工作量上要简单得多，而方案 2 的优势在于允许缩放控件。

我们出于一贯的方便选择了方案 1，但对实现第二种方案感兴趣的人，使用现有的控件框架也能相当快地达到目标。

应实现以下属性：

| 属性 | 描述 / 示例 |
|---|---|
| Digits | ... 位数（1 ... 10）。 |
| DisplayOn | ...（true/false）决定是仅显示黑色背景还是当前值。 |
| Value | ... 要显示的值（整数）。 |

此控件不需要方法和事件。

由于前一个示例 R55 已经描述了开发自定义控件的基本步骤，以下内容将仅限于要点。

## 界面

实际上，“界面”这个称呼并不完全准确，因为这仅仅是关于创建所需的位图。此外，您还可以为工具栏设计一个新图标。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_173_0.png)

将各个段状态的位图保存在文件 0.bmp ... 9.bmp 以及文件 leer.bmp 中。使用最后一张位图来初始化或清除显示。

将文件从资源管理器直接拖入解决方案资源管理器。随后，为所有位图设置 BuildAction 属性为“嵌入式资源”。

> 注意：在此方面，请务必仔细注意文件名的拼写，因为在后续调用中会区分大小写。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_173_1.png)

