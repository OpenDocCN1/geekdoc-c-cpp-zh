

## 清单 5-2 (续)

```xml
xmlns:de="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
d:DesignHeight="600"
d:DesignWidth="800"
<Grid.Resources>
<ResourceDictionary.MergedDictionaries>
<ResourceDictionary Source='/Microsoft.VisualStudio.Shell.StartPage;
component/Styles/startpageresources.xaml' />
</ResourceDictionary.MergedDictionaries>
</Grid.Resources>
<Grid x:Name="LayoutRoot"
Background="{DynamicResource StartPage.OuterGridStyle}">
<!--- Grid definition omitted --->
</Grid>
```

代码文件 [StartPage.xaml] 可在 Wrox.com 下载

该清单中最引人注目的是，其根元素是 Grid，而不是 Window、Page 或 UserControl 元素。这个 Grid 是一个容器，用于保存资源并定义启动页的布局。从开头 Grid 标签的属性可以看出，它为引用程序集所使用的几个命名空间定义了 xmlns 标签（这些命名空间在表 5-4 中汇总），还为 SimpleStartPageControl 程序集定义了一个标签。

启动页使用 Visual Studio 资源程序集中定义的资源。<Grid.Resources> 元素使这些资源可供页面使用。

名为 LayoutRoot 的嵌套 Grid 定义了启动页的内容。Visual Studio 将此 UIElement 嵌套到启动页中。你可以看到 VsBrushes 类（定义在 Microsoft.VisualStudio.Shell 10.0 程序集中）的 StartPageBackgroundKey 属性是如何用于设置网格背景颜色的。

> Visual Studio 将大量 System.Windows.Media.Brush 实例放入 Application.Current.Resources 集合中。VsBrushes 类包含引用这些资源的键（超过 100 个）。

LayoutRoot Grid 包含超过 200 行用于定义页面 UI 的代码。值得查看此 XAML 代码的几个细节，因为这将帮助你理解启动页是如何组成的。

## 命令按钮定义

Visual Studio 2010 Ultimate Edition 的启动页在徽标下方的左上角包含三个命令按钮，如图 5-29 所示。

这些按钮是使用清单 5-3 中所示的 XAML 代码片段定义的。

![](img/82380937858cf194794c233587bd3c1e_210_0.png)

图 5-29: 启动页上的命令按钮

```xml
<Grid x:Name="commandButtonsGrid" MinWidth="270" Grid.Row="0"
    Margin="0,15,0,30" HorizontalAlignment="Left">
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="3" />
        <RowDefinition Height="Auto" />
        <RowDefinition Height="3" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>

    <vs:ImageButton
        x:Uid="ConnectToTFSButton"
        Margin="15,2,15,2"
        Width="Auto"
        Content="Connect To Team Foundation Server"
        Visibility="{Binding Path=TeamFoundationClientSupported,
            Converter={StaticResource boolToVisibilityConverter}}"
        Style="{DynamicResource StartPage.ProjectCommand.ButtonStyle}"
        Command="{x:Static sp:VSCommands.ExecuteCommand}"
        CommandParameter="Team.ConnectToTeamFoundationServer"
        ImageNormal=".../ConnectToTFS.png"
        ImageHovered=".../ConnectToFSMouseOver.png"
        ImagePressed=".../ConnectToFSMouseDown.png">
    </vs:ImageButton>

    <vs:ImageButton
        Grid.Row="2"
        x:Uid="NewProjectButton"
        Margin="15,2,0,2"
        Width="Auto"
        Content="New Project..."
        Style="{DynamicResource StartPage.ProjectCommand.ButtonStyle}"
        Command="{x:Static sp:VSCommands.ExecuteCommand}"
        CommandParameter="File.NewProject"
        ImageNormal=".../NewProject.png"
        ImageHovered=".../NewProjectMouseOver.png"
        ImagePressed=".../NewProjectMouseDown.png">
    </vs:ImageButton>

    <vs:ImageButton
        Grid.Row="4"
        x:Uid="OpenProject.Button"
        Margin="15,2,0,2"
        Width="Auto"
        Content="Open Project..."
        Style="{DynamicResource StartPage.ProjectCommand.ButtonStyle}"
        Command="{x:Static sp:VSCommands.ExecuteCommand}"
        CommandParameter="File.OpenProject"
        ImageNormal="..\OpenProject.png"
        ImageHovered="..\OpenProjectMouseOver.png"
        ImagePressed="..\OpenProjectMouseDown.png">
    </vs:ImageButton>
</Grid>
```

代码文件 [StartPage.xaml] 可在 Wrox.com 下载

每个命令按钮由 vs:ImageButton 类型定义（该类型在 Microsoft.VisualStudio.Shell.10.0 程序集中实现，包含一些影响其外观和行为的属性。ImageNormal、ImageHovered 和 ImagePressed 属性命名了要为命令按钮的特定状态显示的图像资源。在清单 5-3 中，仅指示了部分路径。请在原始 StartPage.xaml 文件中查找完整的资源 URI。

x:Uid 属性定义了按钮的唯一标识符，可用于以编程方式访问它们。它们关联的 Command 已定义，以便执行由 CommandParameter 属性中的名称标识的 Visual Studio IDE Shell 命令。此处使用的名称与你可以在命令窗口（视图 ➤ 其他窗口 命令窗口）中使用的名称完全相同。

如你所见，启动页的上下文包含用于检查某些 Visual Studio 功能可用性的属性。例如，连接到 Team Foundation Server 按钮为其 Visibility 属性包含以下绑定：

```xml
Visibility="{Binding Path=TeamFoundationClientSupported,
    Converter={StaticResource boolToVisibilityConverter}}"
```

这里，TeamFoundationClientSupported 绑定标志允许根据加载的 Visual Studio 版本是否支持 Team Foundation 集成来显示或隐藏此命令按钮。

## 最近项目定义

启动页在命令按钮定义下方显示最近项目列表，如图 5-30 所示。

此列表定义了图 5-30 中所示的上下文菜单。启动页的这部分由清单 5-4 中所示的 XAML 定义。

![](img/82380937858cf194794c233587bd3c1e_211_0.png)

图 5-30: 最近项目列表

## 清单 5-4: StartPage.xaml (最近项目列表定义)

```xml
<StackPanel Grid.Row="0" Margin="0,0,10,0" Orientation="Horizontal">
    <TextBlock Text="Recent Projects" VerticalAlignment="Top"
        Style="{DynamicResource StartPage.HeadingTextStyle}"
        x:Uid="RecentProjects" />
    <Path VerticalAlignment="Center" Margin="6,0,0,-4" Width="Auto"
        Height="1" Stretch="Fill" StrokeThickness="1" StrokeLineJoin="Round"
        Stroke="{DynamicResource {x:Static vsfx:VsBrushes.StartPageSeparatorKey}}"
        Data="M 0 0.5,0.5 199.5,0.5 0" />
    <StackPanel>
        <mru:MruListBox ... />
        ...
    </StackPanel>
</StackPanel>
```

mru:MruListBox WPF 控件实现了图 5-30 所示的行为。它只是将列表绑定到启动页上下文的 RecentProjects.Items 属性。

## MyControl 用户控件

自定义启动页模板向启动页添加了一个简单的自定义点——即你在图 5-27 中看到的 MyControl 选项卡。StartPage.xaml 文件将此选项卡作为 TabControl 的一个简单选项卡添加到定义中，显示“入门”、“指南...”和其他选项卡：

```xml
<Grid Grid.Row="1" Margin="0,-35,15,15">
    <TabControl Style="{DynamicResource StartPage.TabControlStyle}"
        SelectedIndex="{Binding SelectedStartTabItemIndex, Mode=TwoWay}">
        <TabItem Header="Get Started" Height="Auto" ...>
            ...
        </TabItem>
        <TabItem Header="Guidance and Resources" Height="Auto" ...>
            ...
        </TabItem>
        <TabItem Header="Latest News" ...>
            ...
        </TabItem>
        <TabItem Header="MyControl" Style="{DynamicResource StartPage.TabItemStyle}">
            ...
        </TabItem>
    </TabControl>
</Grid>
```

MyControl 选项卡项与其他选项卡项一样使用 StartPage.TabItemStyle 动态资源来提供预定义的外观。此选项卡的内容设置为在 SimpleStartPageControl 项目中定义的 MyControl WPF 用户控件的一个实例。

MyControl.xaml 文件定义了用户控件的外观，如清单 5-5 所示。

## 清单 5-5: MyControl.xaml

```xml
<UserControl x:Class="SimpleStartPageControl.MyControl"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:vsfx="clr-namespace:Microsoft.VisualStudio.Shell;"
assembly="Microsoft.VisualStudio.Shell.10.0"
mc:Ignorable="d"
d:DesignHeight="300" d:DesignWidth="300">
<Grid Background="{DynamicResource {x:Static
vsfx:VsBrushes.StartPageBackgroundKey}}">
<Border Margin="20" CornerRadius="10" BorderThickness="3"
BorderBrush="{DynamicResource {x:Static
vsfx:VsBrushes.StartPageSeparatorKey}}">
<StackPanel HorizontalAlignment="Center"
VerticalAlignment="Center">
<TextBlock Foreground="{DynamicResource {x:Static
vsfx:VsBrushes.StartPageTextBodyKey}}">
<TextBlock Text="{Binding Path=DTE.Name}" FontSize="18"
HorizontalAlignment="Center" />
<TextBlock Text="{Binding Path=DTE.Name}" FontSize="12"
HorizontalAlignment="Center" />
</StackPanel>
</Border>
</Grid>
</UserControl>
```

如你从清单中所见，用户控件定义大量使用 VsBrushes 类定义的资源键来定义外观属性。用户控件封装了两个 TextBlock 元素，第二个显示应用程序的名称（Microsoft Visual Studio）。此名称通过数据绑定获取。显示启动页的工具窗口创建一个数据上下文，其中通过 DTE 属性传递了一个 DTE 对象（Visual Studio 运行时对象模型的根对象，可从宏、加载项或 VSPackages 等扩展中使用）。因此，DTE.Name 绑定路径检索应用程序名称。

