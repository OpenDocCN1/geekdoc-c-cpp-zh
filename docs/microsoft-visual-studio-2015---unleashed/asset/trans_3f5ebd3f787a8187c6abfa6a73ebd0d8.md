
请参阅图 21.15，了解当窗口大小调整得更小时，WrapPanel 如何自动调整一系列按钮。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1047_0.png)

**图 21.15 WrapPanel。**

## 样式和模板

在 WPF 中，能够自定义控件的外观而不丢失任何内置功能，是 WPF 带给开发场景的巨大优势之一。请考虑图 21.16 中的两个滑块控件。顶部是默认样式，底部表示重新设置样式的滑块。功能相同。我们只是更改了控件的外观。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1047_1.png)

**图 21.16 标准滑块（顶部）和重新设置样式的滑块（底部）。**

Style 是一个实际的类（在 System.Windows 命名空间中），用于与控件关联；它将属性值分组在一起，使您作为开发人员可以一次性设置它们，并将其批量应用于控件，而不是在每个控件实例上单独设置。例如，假设您的应用程序为按钮背景使用了漂亮的灰度渐变。此外，每个按钮都有白色边框，并使用 Segoe UI 字体呈现其文本。我们可以使用 Button 属性来操纵这些方面中的每一个，但对每个按钮都这样做很快就会变得繁琐。Style 类使我们能够一次性设置所有这些属性，然后通过将样式分配给按钮来引用每个 Button 控件的这些属性。

以下是在 XAML 中在窗口内定义的 Style 类。

单击此处查看代码图像

```
<Window.Resources>
<Style x:Key="GradientButton" TargetType="Button">
<Setter Property="Margin" Value="2"/>
<Setter Property="BorderBrush" Value="White" />
<Setter Property="FontFamily" Value="Segoe UI" />
<Setter Property="FontSize" Value="12px"/>
<Setter Property="FontWeight" Value="Bold"/>
<Setter Property="Foreground" Value="White" />
<Setter Property="Background" >
    <Setter.Value>
        <LinearGradientBrush StartPoint="0,0"
EndPoint="0,1">
            <GradientStop Color="Gray"
Offset="0.2"/>
            <GradientStop Color="DarkGray"
Offset="0.85"/>
            <GradientStop Color="Gray" Offset="1"/>
        </LinearGradientBrush>
    </Setter.Value>
</Setter>
</Style>
</Window.Resources>
```

将此样式分配给窗口中的任何按钮，只需这样做：

单击此处查看代码图像

```
<Button Style="{StaticResource GradientButton}"
Height="38" Name="button1"
Width="100">OK</Button>
```

这对于简化属性设置非常有效。但是，当我们想要自定义未作为属性公开的属性时会发生什么呢？继续讨论我们的 Button 控件，如果我们想要椭圆形而不是标准矩形怎么办？因为 Button 类不公开可用于更改背景形状的属性，我们似乎走投无路了。

引入模板的概念。模板使您能够完全替换任何控件的可视化树，从而完全控制控件用户界面的每个方面。WPF 中的可视化树是继承自 Visual 类的控件层次结构，它提供了控件的最终呈现外观。您可以在 http://www.msdn.microsoft.com 上找到有关 WPF 可视化树和逻辑树的良好概述。搜索文章“WPF 中的树”。

> **注意**
> 
> 此前我们提到过 WPF 中的控件是“无外观”的；模板正是这一事实的证明。控件的功能与其可视化树是分开存在的。所有控件的默认外观都通过一系列模板提供，每个 Windows 主题对应一个模板。这意味着 WPF 控件可以自动参与您正在运行的任何操作系统 (OS) 主题。

模板是通过 ControlTemplate 类创建的。在此类（或元素，如果您在 XAML 中实现模板）内，您需要绘制代表按钮的可视效果。WPF 中的 Rectangle 类可用于绘制我们的基本背景形状。通过调整 RadiusX 和 RadiusY 属性，我们可以将正常的 90 度角柔化为所需的椭圆形。

单击此处查看代码图像

```
<Rectangle RadiusX="25" RadiusY="25" Width="100"
Height="50"
Stroke="Black" StrokeThickness="1" />
```

我们还可以添加一些更具吸引力的可视效果，例如渐变填充，
到按钮中。

单击此处查看代码图像

```
<Rectangle.Fill>
<LinearGradientBrush>
<LinearGradientBrush.GradientStops>
<GradientStop Offset="0" Color="Gray" />
<GradientStop Offset="1" Color="LightGray" />
</LinearGradientBrush.GradientStops>
</LinearGradientBrush>
</Rectangle.Fill>
```

### 提示

要测试到目前为止的外观和手感，请将您的“形状” XAML 输入
XAML 编辑器，并按需进行调整。当您满意时，
可以将 XAML 复制并粘贴到模板中。设计用户界面的更好工具是
Microsoft Blend for Visual Studio，
但手工编写 XAML 或依赖 Visual Studio 的设计器
对于简单的设计场景应该足够了。

按钮内的文本可以使用 TextBlock 对象轻松呈现。

单击此处查看代码图像

```
<TextBlock Canvas.Top="5" Height="40" Width="100"
FontSize="20"
TextAlignment="Center">OK</TextBlock>
```

一旦我们对外观和手感感到满意，就可以通过将所有内容嵌套在 ControlTemplate 元素中来将此外观“模板化”。
因为我们需要稍后引用此模板，因此我们将其与一个键关联。

单击此处查看代码图像

```
<ControlTemplate x:Key="OvalButtonTemplate">
```

最后，我们将整个内容作为资源嵌入。资源只是一个 .NET
对象（用 XAML 或代码编写），旨在通过其键在其他对象之间共享。在此特定情况下，我们希望能够将此模板
与任何我们想要的按钮一起使用。资源可以在 WPF 项目中的任何级别声明。我们可以声明属于整个窗口或窗口中任何
元素（例如 Grid 面板）的资源，或者可以将所有资源存储在称为 ResourceDictionary 的内容中，并允许它们
从项目中的任何类引用。对于此示例，我们坚持使用在父窗口中定义的简单资源。（供参考，这是您在以下代码中看到的
Window.Resources 元素。）

清单 21.2 将所有内容汇集在一起，图 21.17 显示了生成的按钮。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1050_0.png)

**图 21.17 分配给按钮的自定义按钮模板。**

**清单 21.2 替换按钮的模板**

单击此处查看代码图像

```
<Window x:Class="ContosoAvalon.CustomLook"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/x:"
    Title="CustomLook" Height="300" Width="300"
    Background="#F8F8F8">
<Window.Resources>
<ControlTemplate x:Key="OvalButtonTemplate">
<Canvas Width="100" Height="25" Margin="2">
<Rectangle x:Name="BaseRectangle"
Canvas.Top="0" RadiusX="25"
RadiusY="25" Width="100" Height="40"
Stroke="DarkGray"
StrokeThickness="1">
<Rectangle.Fill>
<LinearGradientBrush>
<LinearGradientBrush.GradientStops>
<GradientStop Color="Gray" />
<GradientStop Offset="1"
Color="LightGray" />
</LinearGradientBrush.GradientStops>
</LinearGradientBrush>
</Rectangle.Fill>
</Rectangle>
<TextBlock Canvas.Top="5" Height="40"
Width="100" FontSize="20"
TextAlignment="Center">OK</TextBlock>
</Canvas>
</ControlTemplate>
</Window.Resources>
<Canvas>
<Button Canvas.Left="49" Canvas.Top="44"
Height="38" Name="button1"
Width="93" Template="{StaticResource
OvalButtonTemplate}" />
</Canvas>
</Window>
```

## 调试可视化树

虽然通过模板和样式替换可视化树部分的功能是一项强大的功能，但它确实有一个缺点。取决于可视化树的深度以及模板在各个级别重写的属性和特性的数量，实际上理解和调试树中某个位置可能出现的问题可能会变得指数级困难。

请考虑一个模板，它重写了按钮上的几个属性，然后是一系列其他模板，这些模板重写了基础按钮和其他模板本身上的不同属性。仅通过查看 XAML 来尝试解开这些依赖关系可能很困难，甚至不可能。例如，仅仅定位所有 XAML 可能是一项挑战，因为模板可能存在于项目中的多个位置。其次，给定模板中的任何错误可能不会产生易于识别的异常或堆栈跟踪来讲述整个故事。

引入实时可视化树窗口，这是 Visual Studio 2015 的全新功能。顾名思义，实时可视化树是运行中的 XAML 应用程序及其所有元素的层次视图。“实时”这一名称源于这样一个事实：它会对应用程序运行时可视化树中的更改做出反应。

您可以在“调试”>“Windows”菜单下访问可视化树窗口。图 21.18 显示了与清单 21.2 关联的可视化树。您会注意到，实时可视化树窗口提供可视化树中每个元素的信息，包括每个元素的子项计数。您还可以单击任何元素，如果可能，IDE 将立即导航到实现该元素的 XAML。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1051_0.png)

**图 21.18 实时可视化树窗口。**

如果您右键单击元素并选择“显示属性”，您将看到实时属性资源管理器。实时属性资源管理器作为实时可视化树的配套窗口。它提供运行中应用程序内任何给定元素的当前属性信息。此窗口具有几个属性，使其对于调试运行中的 WPF 应用程序非常有用。首先，它显示按设置属性的范围分组的元素属性。此窗口还允许您更改元素上的
