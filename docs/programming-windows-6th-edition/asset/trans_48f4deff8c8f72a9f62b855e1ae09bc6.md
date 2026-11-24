

页面外观预览。

你也可以跳过所有输入，直接从 Visual Studio 工具箱拖放一个 TextBlock，然后在属性表中设置属性，但我在这本书中不会那样做。我将相反地描述这些程序的创建过程，仿佛你和我真的像程序员一样输入代码和标记。

按 F5 编译并运行此程序，或从“调试”菜单中选择“开始调试”。即使对于像这样的简单程序，最好也在 Visual Studio 调试器下运行程序。如果一切顺利，你将看到：

![](img/9d61d99743d35bdf4f16b955a5508be2_19_0.png)

TextBlock 上的 HorizontalAlignment 和 VerticalAlignment 属性已导致文本居中，显然无需你作为程序员显式确定视频显示的大小和呈现文本的大小。你也可以将 HorizontalAlignment 设置为 Left 或 Right，并将 VerticalAlignment 设置为 Top 或 Bottom，以将 TextBlock 定位在 Grid 的九个位置之一。如你在第 4 章“使用面板进行呈现”中将看到的，Windows 运行时提供对可视对象的精确像素定位，但通常你会希望依赖内置的布局功能。

TextBlock 具有 Width 和 Height 属性，但通常你不需要费心去设置它们。事实上，如果你在这个特定的 TextBlock 上设置 Width 和 Height 属性，可能会导致部分文本被裁剪，或干扰页面上文本的居中。TextBlock 比你更清楚它应该有多大。

你可能正在运行一个响应方向变化的设备上的此程序，例如平板电脑。如果是这样，你会注意到页面内容会动态适应方向和宽高比的变化，表面上无需程序任何交互。Grid、TextBlock 和 Windows 8 布局系统正在完成大部分工作。

要终止 Hello 程序，请在 Visual Studio 中按 Shift+F5，或从“调试”菜单中选择“停止调试”。你会注意到该程序不仅仅是被执行，而是已实际部署到 Windows 8，现在可以从开始屏幕执行。图标不太好看，但程序的图标都存储在项目的 Assets 目录中，如果你愿意，可以对它们进行美化。你可以直接从 Windows 8 开始屏幕在 Visual Studio 调试器之外再次运行该程序。

## 图形问候

传统的“hello”程序以文本形式显示问候语，但这并非唯一方法。HelloImage 项目使用一小段 XAML 从我的网站访问位图：

```
Project: HelloImage | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Image Source="http://www.charlespetzold.com/pwc/PetzoldJersey.jpg" />
</Grid>
```

Image 元素定义在 Windows.UI.Xaml.Controls 命名空间中，它是在 Windows 运行时程序中显示位图的标准方式。默认情况下，位图会拉伸以适应可用空间，同时保持原始宽高比：

![](img/9d61d99743d35bdf4f16b955a5508be2_20_0.png)

如果你缩小页面——例如通过更改方向或调用 snapped 视图——图像将改变大小以适应页面的新大小。

你可以通过使用 Image 定义的 Stretch 属性来替换此位图的默认显示。默认值是枚举成员 Stretch.Uniform。尝试将其设置为 Fill：

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Image Source="http://www.charlespetzold.com/pwc/PetzoldJersey.jpg" Stretch="Fill" />
</Grid>
```

现在忽略宽高比，位图填充容器：

![](img/9d61d99743d35bdf4f16b955a5508be2_21_0.png)

将 Stretch 属性设置为 None 以按像素尺寸（320 x 400）显示图像：

![](img/9d61d99743d35bdf4f16b955a5508be2_21_1.png)

你可以使用与 TextBlock 相同的 HorizontalAlignment 和 VerticalAlignment 属性来控制图像在页面上的位置。

Stretch 属性的第四个选项是 UniformToFill，它保持宽高比但无论如何都会填充容器。它通过唯一可能的方式实现这一壮举：裁剪图像。图像的哪部分被裁剪取决于 HorizontalAlignment 和 VerticalAlignment 属性。

通过 Internet 访问位图依赖于网络连接，即使如此也可能需要一些时间。更好的保证是将位图绑定到应用程序本身，以便图像立即可用。

你可以直接在 Windows 画图中创建简单的位图。让我们运行画图，并使用“文件属性”选项设置 480 x 320（例如）的大小。使用鼠标、手指或触控笔，你可以创建自己的个性化问候：

![](img/9d61d99743d35bdf4f16b955a5508be2_22_0.png)

Windows 运行时支持流行的 BMP、JPEG、PNG 和 GIF 格式，以及几种不太常见的格式。对于像上面这样的图像，PNG 很常见，因此请将其保存为类似 Greeting.png 的名称。

现在创建一个新项目，例如 HelloLocalImage。将项目使用的位图存储在名为 Images 的目录中是常见的做法。在“解决方案资源管理器”中，右键单击项目名称，然后选择“添加” > “新建文件夹”。（或者，如果在“解决方案资源管理器”中选中了项目，则从“项目”菜单中选择“新建文件夹”。）为文件夹命名，例如 Images。

现在右键单击 Images 文件夹，然后选择“添加” > “现有项”。导航到你保存的 Greeting.png 文件并单击“添加”按钮。文件添加到项目后，你需要右键单击 Greeting.png 文件名并选择“属性”。在“属性”面板中，确保“生成操作”设置为“内容”。你希望此图像成为应用程序内容的一部分。

引用此图像的 XAML 文件与访问 Web 上图像的文件非常相似：

```
Project: HelloLocalImage | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Image Source="Images/Greeting.png"
           Stretch="None" />
</Grid>
```

请注意，Source 属性设置为文件夹和文件名。它的外观如下：

![](img/9d61d99743d35bdf4f16b955a5508be2_23_0.png)

有时程序员更喜欢将存储应用程序位图的文件夹命名为 Assets。你会注意到，标准项目已经包含一个存储程序图标的 Assets 文件夹。你可以使用同一文件夹存储其他图像，而不是创建单独的文件夹。

## 文本变体

你可能会诱惑将 Grid、TextBlock 和 Image 称为“控件”，也许是基于这些类位于 Windows.UI.Xaml.Controls 命名空间中的知识。然而，严格来说，它们不是控件。Windows 运行时确实定义了一个名为 Control 的类，但这三个类都不继承自 Control。下面是迄今所遇到的类的 Windows 运行时类层次结构的一小部分：

- Object
  - DependencyObject
    - UIElement
      - FrameworkElement
        - TextBlock
        - Image
        - Panel

Page 继承自 Control，但 TextBlock 和 Image 不继承。TextBlock 和 Image 相反地继承自 UIElement 和 FrameworkElement。因此，TextBlock 和 Image 更准确地被称为“元素”，这个词通常用于描述出现在 XAML 文件中的项目。

元素与控件之间的区别并不总是显而易见。从视觉上看，控件是由元素构建的，控件的视觉外观可以通过模板进行自定义。但尽管如此，这种区别仍然有用。Grid 也是一个元素，但它更常被称为“面板”，而这（正如你将看到的）是一个非常有用的区别。

试试这个：在原始 Hello 程序中，将 Foreground 属性和所有与字体相关的属性从 TextBlock 元素移动到 Page。整个 BlankPage.xaml 文件现在如下所示：

```
<Page
x:Class="Hello.BlankPage"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:local="using:Hello"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
mc:Ignorable="d"
FontFamily="Times New Roman"
FontSize="26"
FontStyle="Italic"
Foreground="Yellow">
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<TextBlock Text="Hello, Windows 8!"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
</Grid>
</Page>
```

你会发现结果完全相同。当这些属性在 Page 元素上设置时，它们适用于该页面上的所有内容。

现在尝试将 TextBlock 的 Foreground 属性设置为红色：

```
<TextBlock Text="Hello, Windows 8!"
Foreground="Red"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
```

本地红色设置会覆盖 Page 上的黄色设置。

Page、Grid 和 TextBlock 构成了所谓的元素“可视树”，只不过在 XAML 文件中这棵树是倒置的。Page 是树的干枝，其后代（Grid 和

