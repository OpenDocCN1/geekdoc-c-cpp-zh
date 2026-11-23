

在 Windows 10 build 16299 之前，你需要手动使用 SplitView、汉堡按钮以及在窗格中显示的菜单列表来构建用户界面。你可以从此书上一版《Professional C# 6 and .NET Core 1.0》的代码下载中获取此示例；如果你需要支持 build 16299 之前的 Windows 10 版本，则有必要这样做。自 build 16299 起，NavigationView 控件可用。NavigationView 将所有这些行为整合到一个控件中。图 33-31 显示了 NavigationView 的窗格已打开。单击汉堡按钮或缩小应用会将窗格更改为紧凑模式，如图 33-32 所示。进一步减小应用大小会将 NavigationView 的左侧部分减小为汉堡按钮，如图 33-33 所示。

![](img/f39ef1cbdb002552be11a83e02969baf_1210_0.png)

图 33-31

让我们深入了解 NavigationView 的功能。图 33-34 突出显示了 NavigationView 的不同部分。NavigationView 中定义的第一部分是 MenuItems 列表。此列表包含 NavigationViewItem 对象。这些项目中的每一个都包含 Icon、Content 和 Tag。Tag 可以以编程方式用于使用此信息进行导航。对于其中一些项目，使用预定义图标。标记为 home 的 NavigationViewItem 使用带有 Unicode 编号 E10F 的 FontIcon。要分隔菜单项，可以使用 NavigationViewSeparator。使用 NavigationViewItemHeader，可以为一组项目指定标题内容。请注意，当窗格处于紧凑模式时不要截断此内容。使用代码片段，如果窗格未完全打开，则隐藏 NavigationViewItemHeader（代码文件 NavigationViewSample/MainPage.xaml）：

```xml
<NavigationView x:Name="NavigationView"
    Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
    <NavigationView.MenuItems>
        <NavigationViewItem Content="Home" Tag="home">
            <FontIcon Glyph="&#xE80F;" />
        </NavigationViewItem>
    </NavigationView.MenuItems>
    <NavigationView.PaneHeader>
        <AutoSuggestBox Content="Main Tools"
            Visibility="{x:Bind NavigationView.IsPaneOpen, Mode=OneWay}"/>
        <NavigationViewItem Icon="AllApps" Content="Apps" Tag="apps"/>
        <NavigationViewItem Icon="Video" Content="Games" Tag="games"/>
        <NavigationViewItem Icon="Audio" Content="Music" Tag="music"/>
    </NavigationView.PaneHeader>
    <!-- ... -->
</NavigationView>
```

![](img/f39ef1cbdb002552be11a83e02969baf_1211_0.png)

图 33-32

NavigationView 的 AutoSuggestBox 属性允许向导航添加 AutoSuggestBox 控件。这显示在菜单项上方。AutoSuggestBox 在第 36 章中介绍（代码文件 NavigationViewSample/MainPage.xaml）：

```xml
<NavigationView.AutoSuggestBox>
    <AutoSuggestBox x:Name="AutoSuggest" QueryIcon="Find"/>
</NavigationView.AutoSuggestBox>
```

使用 HeaderTemplate，可以自定义应用的顶部。代码片段定义了一个带有 Grid、TextBlock 和 CommandBar 的标题模板（代码文件 NavigationViewSample/MainPage.xaml）：

```xml
<NavigationView.HeaderTemplate>
    <DataTemplate>
        <Grid Margin="8, 0, 0">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="Auto"/>
                <ColumnDefinition Width="*"/>
            </Grid.ColumnDefinitions>
            <Grid.RowDefinitions>
                <TextBlock Style="{StaticResource TitleTextBlockStyle}"
                           FontSize="28"
                           VerticalAlignment="Center"
                           Text="{Binding}"
                           Grid.Column="0"/>
                <CommandBar
                    DefaultLabelPosition="Right"
                    Background="{ThemeResource SystemControlBackgroundAltHighBrush}">
                    <AppBarButton Label="Refresh" Icon="Refresh"/>
                    <AppBarButton Label="Import" Icon="Import"/>
                </CommandBar>
            </Grid>
        </DataTemplate>
    </NavigationView.HeaderTemplate>
```

PaneFooter 定义了窗格的下半部分。在页脚下方，默认显示一个用于设置的菜单项；许多应用使用的此菜单默认包含（代码文件 NavigationViewSample/MainPage.xaml）：

```xml
<NavigationView.PaneFooter>
    <HyperlinkButton x:Name="MoreInfoBtn"
        Content="More info"
        Margin="12, 0"/>
</NavigationView.PaneFooter>
```

最后，NavigationPane 的内容由 Frame 控件覆盖。此控件用于导航到页面。NavigationPane 围绕页面内容（代码文件 NavigationViewSample/MainPage.xaml）：

```xml
<Frame x:Name="ContentFrame" Margin="24">
    <Frame.ContentTransitions>
        <TransitionCollection>
            <NavigationThemeTransition/>
        </TransitionCollection>
    </Frame.ContentTransitions>
</Frame>
```

![](img/f39ef1cbdb002552be11a83e02969baf_1213_0.png)

图 33-34

## 布局面板

前一节讨论的 NavigationView 控件是组织用户界面布局的重要控件。在许多新的 Windows 10 应用中，你可以看到此控件用于主布局。还有几个其他控件用于定义布局。本节演示了 VariableSizedWrapGrid（用于在自动换行的网格中排列多个项目）、RelativePanel（用于将项目相互或相对于父级排列）以及自适应触发器（用于根据窗口大小重新排列布局）。

### StackPanel

如果需要向仅支持一个控件的控件添加多个元素，最简单的方法是使用 StackPanel。StackPanel 是一个简单的面板，它按顺序显示一个元素。StackPanel 的方向可以是水平或垂直。

在以下代码片段中，页面包含一个垂直排列各种控件的 StackPanel。在第一个 ListBoxItem 中的 ListBox 包含一个水平排列的 StackPanel（代码文件 LayoutSamples/View/StackPanelPage.xaml）：

```xml
<Grid Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
    <StackPanel Orientation="Vertical">
        <TextBox Text="TextBox" />
        <CheckBox Content="Checkbox" />
        <CheckBox Content="Checkbox" />
        <ListBox>
            <ListBoxItem>
                <StackPanel Orientation="Horizontal">
                    <TextBlock Text="One A" />
                    <TextBlock Text="One B" />
                </StackPanel>
            </ListBoxItem>
            <ListBoxItem Content="Two" />
            <Button Content="Button" />
        </ListBox>
    </StackPanel>
</Grid>
```

图 33-35 显示了垂直排列的 StackPanel 的子控件。

![](img/f39ef1cbdb002552be11a83e02969baf_1214_0.png)

图 33-35

### Canvas

Canvas 是一个面板，可让你显式定位控件。Canvas 定义了附加属性 Left、Right、Top、Bottom，子元素可使用这些属性在面板内定位（代码文件 LayoutSamples/Views/CanvasPage.xaml）：

图 33-36 显示了带有定位子元素 TextBlock、TextBox 和 Button 的 Canvas 面板的输出。

```xml
<Canvas Background="LightBlue">
    <TextBlock Canvas.Top="30" Canvas.Left="20">Enter here:</TextBlock>
    <TextBox Canvas.Top="70" Canvas.Left="120" Width="100" />
    <Button Canvas.Top="70" Canvas.Left="230" Content="Click Me!" Padding="4" />
</Canvas>
```

![](img/f39ef1cbdb002552be11a83e02969baf_1215_0.png)

图 33-36

> 注意 Canvas 控件最适合用于图形元素的布局，例如第 35 章中所示的 Shape 控件。

### Grid

Grid 是一个重要的面板。使用 Grid，你可以使用行和列排列控件。对于每个列，你可以指定列定义。对于每个行，你可以指定行定义。以下示例代码列出了两列和三行。对于每个列或行，你可以指定宽度或高度。ColumnDefinition 具有一个宽度依赖属性。RowDefinition 具有一个高度依赖属性。你可以使用与设备无关的像素定义宽度和高度，也可以将其设置为 Auto 以基于内容设置大小。Grid 还支持共享行和列，行和列的大小根据可用空间以及相对于其他行和列的大小。在为列提供可用空间时，你可以将宽度属性设置为 *。要使另一列的大小加倍，请指定 2*。定义两列和三行的示例代码对列使用星号大小（这是默认值），第一行具有固定大小，第二行和第三行再次使用星号大小。使用此高度计算，可用高度会减少第一行的 200 像素。剩余区域按 1.5:1 的比例在行 2 和行 3 之间分配。

