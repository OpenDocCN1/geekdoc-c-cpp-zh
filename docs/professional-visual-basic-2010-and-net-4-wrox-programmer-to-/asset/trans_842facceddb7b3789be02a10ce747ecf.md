

![](img/855329d412afe94041d9d66af91073f1_689_0.png)

## 图 17-12

在项目第 2 步中，该按钮“方便地”位于自定义标题栏中。当你查看图 17-12 的黑白副本时，可能不太明显的是，控件的背景实际上被 ButtonBrowse 覆盖。ButtonBrowse 现在需要位于控件内部，目标是仍然避免其覆盖图像可用的屏幕空间。虽然听起来很奇怪，将按钮放在整个控件显示区域上方，可以通过用图像覆盖它并移除其明确的视觉存在来最小化其显示影响。当你查看以下更新的 XAML 时，关键要点是 Image 控件现在是按钮的内容：

```
<UserControl x:Class="ImageRotator"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="300"
    <UserControl.Resources>
    <EllipseGeometry x:Key="RoundPanel" Center="36, 36"
    RadiusX="34" RadiusY="34"></EllipseGeometry>
    </UserControl.Resources>
    <Grid Name="Grid1" MinWidth="100" MinHeight="100"
    <Button Name="BrowseButton" ...
    Width="{Binding ElementName=ImageName, Path=Width}" Name="ButtonBrowse" >
    <Image Margin="0,0,0,0" Name="Image1" Stretch="Uniform" />
    </Button>
    <StackPanel Background="Transparent" VerticalAlignment="Center"
    Margin="0,0,0,25" Height="75" Name="StackPanelNext">
    HorizontalAlignment="Right" Width="75"
    Clip="(StaticResource EllipseClipGeometry)"
    VerticalAlignment="Center" HorizontalAlignment="Stretch"
    Height="75" Width="75" Visibility="Hidden"
    <Image Margin="0,0,0,0" Stretch="Fill"
    Source="/Resources/RightArrow.jpg"/></Image>
    </StackPanel>
    <StackPanel Background="Transparent" VerticalAlignment="Center"
    Margin="25,0,0,0" Height="75" Name="StackPanelPrev"
    HorizontalAlignment="Left" Width="75"
    Clip="(StaticResource EllipseClipGeometry)"
    Button HorizontalAlignment="Left"
    VerticalAlignment="Center" Name="ButtonPrev"
    Height="75" Width="75" Visibility="Hidden"
    <Image Margin="0,0,0,0" Stretch="Fill"
    Source="/Resources/LeftArrow.jpg"/></Image>
    </StackPanel>
    </Grid>
    </UserControl>
```

ImageRotator.xaml 的代码片段

前面的 XAML 应该看起来很熟悉。与上次作为 MainWindow 类一部分查看此代码时相比，主要区别在于与用户控件声明和 ButtonBrowse 相关的更改。

就 UserControl 而言，它有几个在类和命名空间定义方面非常熟悉的属性。一个可能不熟悉的是标记为 mc 并与标记兼容性相关的属性。此库也用于用户控件声明中的属性。mc:Ignorable="d" 表示在处理此 XAML 时，可以忽略在 "d" 命名空间内的属性值。

DesignHeight 和 DesignWidth 是两个带 d: 前缀的属性。在此上下文中，发生的事情应该相对清晰。我们引入了这样一个概念：在设计此用户控件时，拥有一个可见的设计界面很有用。但是，在部署时，此用户控件应根据包含对象的需求进行大小调整。由于设计界面没有包含对象，这可能会导致问题，因为设计宽度将默认为 0。防止这种情况的唯一方法是引入一个元素来强制用户控件的大小，当然，这会延续到部署并影响控件的使用。

mc:Ignorable 提供了一种在 XAML 中描述特定于设计时的 UI 方面的方法。这样，在运行时就不需要记住删除这些属性；相反，它们会被忽略。

除了用于定义新用户控件类的元素之外，另一个值得关注的更改涉及 ButtonBrowse。如前所述，ButtonBrowse 现在与图像位于同一显示区域中。你会注意到，按钮的高度和宽度现在已进行数据绑定，如稍后详细说明。

在讨论数据绑定并放弃此 XAML 的大部分内容之前，请注意图像是如何作为按钮的内容放置的。将图像放入按钮的内容中，允许代码利用 WPF 的内置命令路由。当有人单击图像时，图像不会处理 Click 事件。因此，该事件会传递给图像下方分层的 UI 元素，即按钮。按钮当然会处理 Click 事件。因此，不同于 Windows Forms 时代（那时你会将图像附加到了解如何将图像用作其表面的按钮上），在 WPF 中，按钮浑然不知图像正在充当其内容。然而，这种将图像与按钮解耦的做法在按钮大小调整方面留下了一个空白，这就是将按钮的高度和宽度与图像的高度和宽度进行数据绑定的用武之地。

## WPF 中的数据绑定

WPF 对绑定提供了大量支持，无论是控件之间还是到数据源。绑定到源是一种非常声明式的方法，用于将外部值与控件关联。因为你指定了绑定的内容，如果绑定项发生更改，WPF 就会知道自动在控件中反映该更改。因此，你不需要管理状态并尝试跟踪更改；这成为“管道”的一部分，你只需期望它正常工作即可。

为了管理数据绑定的一些复杂性，本章将探讨控件之间的绑定、依赖属性的使用，然后是绑定到外部数据源。

## WPF 控件之间的绑定

如前所述，在 ImageRotator 控件的更新 XAML 中，ButtonBrowse 的大小已绑定到控件 Image1 的大小。控件 Image1 正好是 ButtonBrowse 的内容，当你仔细想想，这会创建一个有趣的依赖关系。然而，图像的大小受控件显示区域内可用空间以及所显示图像的缩放限制。因此，如果控件大小为 300x300 并加载了图像，控件将根据可用空间计算其缩放比例。对于高度大于宽度的图像，这可能是 250x300。请注意，所有这些都会自动处理。

在过去，你的下一步将是检测 Image 控件的大小是否发生变化，并将此大小变化通知给按钮，以使其保持在图像后面“隐藏”。代码还需要捕获加载新图像的情况，因为这会导致图像大小调整并向按钮发送另一条通知。此外，每次调整控件大小时还需要另一条通知，等等。换句话说，你将试图确保你的管道捕获 Image 控件大小的每一次变化。

使用 WPF，你可以简单地将按钮的高度与 Image 控件用于其高度的同一值关联起来，然后就可以不管了。无论 Image 控件如何或何时更改大小，当高度发生变化时，两个控件的高度都会发生变化。Width 属性也是如此；就这样，无需自定义代码，无需自定义事件——什么都不需要。

ButtonBrowse 控件中使用的形式可以称为绑定的内联格式：

```
<Button Height="{Binding ElementName=Image1, Path=Height}"
Width="{Binding ElementName=Image1, Path=Height}" Name="ButtonBrowse" >
```

请注意，Height 和 Width 属性仍然作为 Button XML 节点的属性保留。当你只有几个属性需要绑定时，此方法很方便。本章后面将讨论第二种绑定方法。

当然，控件之间的绑定不是唯一的绑定形式；你也不局限于仅绑定到另一个命名控件。事实上，在某些情况下，绑定到命名控件并不现实。例如，如果你正在使用数据网格，你会想要绑定到当前行，这意味着关联绑定。在这种情况下，你想要使用 RelationalSource 绑定，以便指示数据网格中与你的控件关联的行是你要绑定的行。该行没有名称，只有直接的父级关系。请记住，此示例仅显示一组绑定参数；还有几种其他参数可用，以支持不同需求的不同要求。

就限制而言，你可以绑定到任何继承自 DependencyObject 的对象。此类位于 System.Windows.Controls 命名空间中所有控件的类层次结构中。它也可以位于你自己的自定义类的类层次结构中。然而，你的属性也需要实现为依赖属性，这是下一节的主题。

## 依赖属性

并非所有属性都是依赖属性，但任何在设计允许数据绑定的地方使用的属性通常都实现为依赖属性。出于本章的目的，只需要

