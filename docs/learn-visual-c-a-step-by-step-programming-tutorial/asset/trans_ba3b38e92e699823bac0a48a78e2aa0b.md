

## 从 Visual C# 控件继承

我们在 Widget 示例中看到，可以从现有的小部件类创建新的、增强的小部件。我们可以对现有的 Visual C# 控件做同样的事。也就是说，我们可以基于标准控件设计自己的控件，并添加自定义功能。（实际上，您可以设计不基于现有控件的控件，但这超出了本讨论的范围。）从现有控件继承使我们能够：

- 为属性建立新的默认值。
- 引入新属性。
- 建立常用的事件方法。

例如，请注意每当文本框用于数字输入（如储蓄账户示例）时，我们需要验证按键以确保只提供数字输入。拥有一个带有此“内置”验证的文本框控件不是很棒吗？为了演示从 Visual C# 控件继承，我们将构建这个控件——一个数字文本框。

我们的数字文本框控件将分几个阶段构建，以演示每个步骤。完成后，任何人都可以将此控件添加到他们的 Visual C# 工具箱并在他们的应用程序中使用。我们的数字文本框规格如下：

- 黄色背景色 > 蓝色前景色 > 大小 10，Arial 字体 > 允许数字字符 (0-9) > 允许退格键 > 允许单个小数点（可选） > 允许负号（可选） > 忽略所有其他按键

请注意，有些规格涉及设置和定义属性，而其他规格（按键验证）需要建立常见的控件事件方法。让我们从设置属性开始。

## 构建自定义控件

首先，我们将构建一个带有所需背景色（黄色）、前景色（蓝色）和字体（大小 10，Arial）的文本框控件。启动一个新的 Visual C# 项目。在新建项目窗口中，选择 Visual C#、Windows、经典桌面。选择 Windows 窗体控件库，并将项目命名为 NumericTextBox（将项目放在您选择的文件夹中——这里我们使用 LearnVCS/VCS Code\Class

3):

![](img/da3db8c23c9184c7b36b2733f0aad18a_310_0.png)

默认情况下，当您创建新的 Windows 控件库项目时，会创建一个新的空白用户控件及其相关代码作为起点，并保存为名为 UserControl1.cs 的文件。将此文件重命名为 NumericTextBox.cs。转到解决方案资源管理器窗口，单击显示所有文件按钮，然后删除 NumericTextBox.Designer.cs 文件。

![](img/da3db8c23c9184c7b36b2733f0aad18a_310_1.png)

我们不需要此文件，因为我们的控件没有单独的界面（它使用 TextBox 界面）。

打开 NumericTextBox.cs 文件中的代码窗口并进行高亮更改：namespace NumericTextBox

```
{
public partial class NumericTextBox : System.Windows.Forms.TextBox {
public NumericTextBox()
{
// InitializeComponent();
}
}
}
```

这意味着我们正在创建一个名为 NumericTextBox 的类，它从 TextBox 控件继承。由于没有其他代码，这个新控件将表现得就像一个普通的文本框一样。在我们添加自己的属性和方法之前，不会有任何变化。

我们希望我们的数字文本框具有黄色的默认背景色、蓝色的默认前景色和大小 10、Arial 的默认字体。这些默认属性在控件的默认构造函数中建立。使用高亮行修改 NumericTextBox 类代码以实现此类初始化：public partial class NumericTextBox :

```
System.Windows.Forms.TextBox
{
public NumericTextBox()
{
this.BackColor = Color.Yellow;
this.ForeColor = Color.Blue;
this.Font = new Font("Arial", 10);
}
}
```

我已删除被注释掉的 InitializeComponent() 行。

让我们创建控件并试用一下。首先，将项目保存到所需位置。从 Visual C# 菜单中选择生成，然后单击生成 NumericTextBox。如果您没有错误，新控件的 DLL（动态链接库）将位于 NumericTextBox 项目的 Bin\Release 文件夹中。该文件将命名为 NumericTextBox.dll。如果您愿意，可以检查它是否确实存在。

要试用新控件，请启动一个新的 Windows 应用程序（确保您已保存 NumericTextBox 项目）。我们需要将 NumericTextBox 控件添加到工具箱。为此，请执行以下步骤：

- 从菜单中选择工具。
- 选择选择工具箱项。
- 当选择工具箱项窗口出现时，单击 .NET Framework 组件选项卡。
- 单击浏览按钮。导航到包含 NumericTextBox.dll 文件的目录（NumericTextBox 项目的 Bin\Release 文件夹）。选择该文件。

此时，您应该看到：

![](img/da3db8c23c9184c7b36b2733f0aad18a_312_0.png)

确保 NumericTextBox 控件旁边有复选标记，然后单击确定。

![](img/da3db8c23c9184c7b36b2733f0aad18a_312_1.png)

向下滚动工具箱，您现在应该看到：

试一下。将 NumericTextBox 控件放置在您的窗体上，您应该看到（在将控件稍微变宽并将 Text 属性设置为某个值后）：

![](img/da3db8c23c9184c7b36b2733f0aad18a_312_2.png)

请注意默认颜色和字体很明显。保存此 Windows 项目——我们将回到它。

## 向控件添加新属性

在创建新控件时，很多时候您还想为控件定义新属性。为了使 NumericTextBox 控件尽可能通用，我们希望用户能够确定是否需要小数输入和/或负数输入。

我们将定义两个布尔（bool 类型）属性来允许这些选择。如果属性 HasDecimal 为 True，则输入中允许小数点；如果为 False，则不允许小数点。如果属性 HasNegative 为 True，则允许负号；如果为 False，则不允许输入负号。让我们修改 NumericTextBox 类以允许设置和检索这些属性的值。

返回到 NumericTextBox 项目。打开代码窗口。定义两个局部 bool 类型变量来表示 HasDecimal 和 HasNegative 属性。并建立 get 和 set 方法。将此代码添加到类中以获取/设置属性：private bool hasDecimal;

```
public bool HasDecimal
{
    get
    {
        return hasDecimal;
    }
    set
    {
        hasDecimal = value;
    }
}
private bool hasNegative;
public bool HasNegative
{
    get
    {
        return hasNegative;
    }
    set
    {
        hasNegative = value;
    }
}
```

我们还需要在构造函数代码中初始化这两个新属性（添加两个高亮行）：public NumericTextBox()

```
{
this.BackColor = Color.Blue;
this.ForeColor = Color.Yellow;
this.Font = new Font("Arial", 14);
this.HasDecimal = true;
this.HasNegative = false;
}
```

此时您可以重新生成控件并试用，但您不会注意到任何行为差异。为什么？首先，我们没有使用这两个新属性（HasDecimal 和 HasNegative）。我们将在下一步编写限制可接受按键的代码时使用它们。而且，如果我们将新控件添加到窗体并转到属性窗口，这两个新属性甚至不会出现！让我们修复这个问题。

要将新属性添加到新控件的属性窗口中，您首先需要决定属性应列在哪个类别下（在本课程的大部分时间里，我们使用按字母顺序而不是分类的属性视图）。类别的选择有：外观

- 行为
- 配置
- 数据
- 设计
- 焦点
- 布局
- 杂项
- 窗口样式

然后，在属性声明行前加上此代码：[Category("category")]

添加此内容后，新属性将出现在新控件的属性窗口中。

按如下方式修改 NumericTextBox 类代码中的属性声明行（高亮代码为新代码）：[Category("Behavior")] public bool HasDecimal [Category("Behavior")] public bool HasNegative 重新生成控件（从菜单中选择生成，然后生成解决方案）。

返回到您在其中将 NumericTextBox 控件添加到窗体以查看默认属性的 Windows 应用程序。查看 NumericTextBox 的属性窗口，您现在应该看到

