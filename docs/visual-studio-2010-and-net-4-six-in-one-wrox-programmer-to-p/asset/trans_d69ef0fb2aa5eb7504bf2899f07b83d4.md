

但是，运行代码后的屏幕显示相当令人失望，如图 8-21 所示。

发生了什么？ListBox 不知道为每个 Author 显示什么，因此它（通过 ContentPresenter 控件）为每个 Author 对象调用了 ToString() 方法，并将所有结果逐个显示在下方。要显示 Author 本身，必须定义 ItemTemplate。

![](img/82380937858cf194794c233587bd3c1e_379_0.png)

### 图 8-21：首次尝试将 ListBox 绑定

清单 8-14 展示了一种实现方法。

### 清单 8-14: DatabindingTemplates.xaml

```xml
<UserControl x:Class="TemplateDemos.DatabindingTemplates"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <UserControl.Resources>
        <DataTemplate x:Key="AuthorTemplate">
            <StackPanel Width="100">
                <TextBlock Text="{Binding Name}" x:Name="tbName" />
                <TextBlock Text="{Binding Chapters}" TextTrimming="WordEllipsis" />
            </StackPanel>
        </DataTemplate>
    </UserControl.Resources>
    <Grid x:Name="LayoutRoot" Background="White">
        <ListBox x:Name="myListBox" Height="160" Margin="8,8,8,0"
            VerticalAlignment="Top"
            ItemTemplate="{StaticResource AuthorTemplate}" />
    </Grid>
</UserControl>
```

代码文件 [DatabindingTemplates.xaml] 可在 Wrox.com 下载。

与 ControlTemplate 的情况一样，DataTemplate 内定义了可视化树。在此示例中，一个宽度为 100 像素的 StackPanel 承载两个 TextBlock，一个用于 Name，另一个用于 Chapter 属性。ListBox 中的每个项都会创建此可视化树，DataTemplate 的 DataContext 设置为当前 Author。现在运行代码可获得稍好一点的结果，如图 8-22 所示。

![](img/82380937858cf194794c233587bd3c1e_379_1.png)

### 图 8-22：在 ListBox 中使用 DataTemplate

现在项看起来还可以，但它们仍然垂直排列。这时 ItemsPanelTemplate 就派上用场了。如果未定义任何内容，ListBox 将使用 VirtualizingStackPanel 来排列其项。VirtualizingStackPanel 类似于 StackPanel，不同之处在于它在高项数场景下性能更好，因为它仅为当前滚动窗口中可见的项创建可视化树。通过重新定义 ItemsPanelTemplate，默认的 VirtualizingStackPanel 可以替换为任何容器项——例如 WrapPanel，甚至是将项按圆形排列的 RadialPanel。但是，对于本示例，使用具有水平布局的 StackPanel 即可。

```xml
<UserControl.Resources>
    <DataTemplate x:Key="AuthorTemplate">
        <StackPanel Width="100">
            <TextBlock Text="{Binding Name}" x:Name="tbName" />
            <TextBlock Text="{Binding Chapters}" TextTrimming="WordEllipsis" />
        </StackPanel>
    </DataTemplate>
    <ItemsPanelTemplate x:Key="ItemsPanelTemplate">
        <StackPanel Orientation="Horizontal"/>
    </ItemsPanelTemplate>
</UserControl.Resources>
```

要引用新创建的 ItemsPanelTemplate，ListBox 的声明更改为以下内容：

```xml
<ListBox x:Name="myListBox" Height="160" Margin="8,8,8,0" VerticalAlignment="Top"
    ItemTemplate="{StaticResource AuthorTemplate}"
    ItemsPanel="{StaticResource ItemsPanelTemplate}"/>
```

结果如图 8-23 所示。

选定的项仍然保留默认的选择边框。这时 ItemsContainer 样式就登场了。默认样式定义了以下 VisualStateGroups：

- CommonStates 用于鼠标悬停和禁用
- FocusStates 用于聚焦/未聚焦外观
- LayoutStates 用于在加载或卸载项（即移除项）时添加花哨的过渡效果
- removalStates 用于处理选择

演示 ItemContainerStyle 的示例会将选定的项旋转 180 度，并带有一点弹跳效果。这很有趣，但不适合在业务应用程序中使用。清单 8-15 展示了说明 ItemTemplate、ItemsPanelTemplate 和 ItemContainerStyle 的最终 XAML。

![](img/82380937858cf194794c233587bd3c1e_380_0.png)

### 清单 8-15: DatabindingTemplates.xaml

```xml
<UserControl x:Class="TemplateDemos.DatabindingTemplates"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:dc="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <UserControl.Resources>
        <DataTemplate x:Key="AuthorTemplate">
            <StackPanel Width="100">
                <TextBlock Text="{Binding Name}" x:Name="tbName" />
                <TextBlock Text="{Binding Chapters}" TextTrimming="WordEllipsis" />
            </StackPanel>
        </DataTemplate>
        <ItemsPanelTemplate x:Key="ItemsPanelTemplate">
            <StackPanel Orientation="Horizontal" />
        </ItemsPanelTemplate>
        <Style x:Key="ListBoxStyle1" TargetType="ListBoxItem">
            <Setter Property="Padding" Value="7" />
            <Setter Property="HorizontalContentAlignment" Value="Left" />
            <Setter Property="VerticalContentAlignment" Value="Top" />
            <Setter Property="Background" Value="Transparent" />
            <Setter Property="BorderThickness" Value="1" />
            <Setter Property="TabNavigation" Value="Local" />
            <Setter Property="Template">
                <Setter.Value>
                    <ControlTemplate TargetType="ListBoxItem">
                        <Grid Background="{TemplateBinding Background}">
                            <VisualStateManager.VisualStateGroups>
                                <VisualStateGroup x:Name="SelectionStates">
                                    <VisualStateGroup.Transitions>
                                        <VisualTransition GeneratedDuration="0:0:0.5">
                                            <ElasticEase EasingMode="EaseOut" />
                                        </VisualTransition>
                                    </VisualStateGroup.Transitions>
                                    <VisualState x:Name="Unselected" />
                                    <VisualState x:Name="Selected">
                                        <Storyboard>
                                            <DoubleAnimationUsingKeyFrames Storyboard.TargetProperty="
(UIElement.RenderTransform).(TransformGroup.Children)[2].
(RotateTransform.Angle)"
                                                Storyboard.TargetName="Presenter">
                                                <DiscreteDoubleKeyFrame KeyTime="0" Value="180" />
                                            </DoubleAnimationUsingKeyFrames>
                                        </Storyboard>
                                    </VisualState>
                                </VisualStateGroup>
                            </VisualStateManager.VisualStateGroups>
                        </Grid>
                    </ControlTemplate>
                </Setter.Value>
            </Setter>
            <VisualStateManager>
                <VisualStateGroup x:Name="ContentPresenter">
                    <ContentPresenter x:Name="contentPresenter"
                        ContentTemplate="{TemplateBinding ContentTemplate}"
                        Content="{TemplateBinding Content}"
                        HorizontalAlignment="{TemplateBinding HorizontalContentAlignment}"
                        Margin="{TemplateBinding Padding}"
                        RenderTransformOrigin="0.5,0.5">
                        <ContentPresenter.RenderTransform>
                            <TransformGroup>
                                <ScaleTransform />
                                <SkewTransform />
                                <RotateTransform />
                                <TranslateTransform />
                            </TransformGroup>
                        </ContentPresenter.RenderTransform>
                    </ContentPresenter>
                </VisualStateGroup>
            </VisualStateManager>
        </Style>
    </UserControl.Resources>
    <Grid x:Name="LayoutRoot" Background="White">
        <ListBox x:Name="myListBox" Height="55" Margin="8,8,8,0"
            VerticalAlignment="Top" ItemTemplate="{StaticResource AuthorTemplate}"
            ItemsPanel="{StaticResource ItemsPanelTemplate}"
            ItemContainerStyle="{StaticResource ListBoxStyle1}"/>
    </Grid>
</UserControl>
```

代码文件 [DatabindingTemplates.xaml] 可在 Wrox.com 下载。

运行中的应用程序如图 8-24 所示。请注意，代码隐藏文件保持不变，但应用程序的外观和感觉已完全改变。

![](img/82380937858cf194794c233587bd3c1e_382_0.png)

### 图 8-24：选定的项现在显示为倒置

## 动画

虽然动画常被视为无用的花哨效果和不必要的炫目装饰，但当由专业人士以克制的方式设计时，动画在提升产品整体用户体验方面发挥着至关重要的作用。在现实世界中，过渡并非瞬间完成（少数例外情况除外，例如打开台灯）。它们具有速度、加速度和减速度。动画和过渡还可以帮助引导用户注意力，解释事情发生的原因。（例如，当你将窗口最小化到任务栏时，简短的动画会显示窗口消失到了哪里），并通常通过使虚拟体验更接近现实世界，使其感觉更流畅、更好。

在 Silverlight 中，动画从技术上讲只不过是属性随时间逐渐变化。Silverlight（和 WPF）的动画是基于时间的，而不是基于帧的。这意味着，如果动画设置为持续 2 秒，则它将正好花费 2 秒，即使计算机非常繁忙，在动画运行期间只能显示几帧。除了基于时间的动画更具可预测性这一事实之外，它还允许 Silverlight 运行时通过跳过或插值动画帧来持续适应计算机的性能。

