
## 用户界面

用户界面需要包含：

- AutoCompleteBox：AutoCompleteBox 将用于协助用户搜索相关食物并将其添加到食物日志中。请记住，为了便于快速数据输入操作，要求指出应让用户仅输入食物名称，并从 AutoCompleteBox 中进行选择。

- GlobalCalendar：这为用户提供了查看过去和未来食物日志日期的手段。

- DataGrid 控件：这些控件不仅负责显示任何食物日志条目，还负责为用户提供更新份量信息的手段。如果用户需要更改份数，则需要在创建新条目后进行。虽然在以前版本的 Silverlight 中，DataGrid 控件中的页面内编辑可能具有挑战性，但现在轻而易举，尤其是在后端结合 WCF RIA Services 时。每当用户从控件中进行选择时，DataGrid 控件中显示的数据都应刷新。DataGrid 还包含一个右键菜单，让用户能够删除任何选定的条目。

- DataForm：用户界面还将包含一个按钮，单击后应显示一个模态 DataForm，用户可在其中输入自定义食物信息并保存到数据库。

与其一次性给你大量 XAML 代码，不如我分别介绍用户界面的各个区域。首先是屏幕的整体布局。到现在，你应该已经很熟悉 DockPanel 控件的工作原理了，而且，正如你可能已经注意到的，你将依赖此控件来控制网站上大多数页面的布局。在以下代码中，除了包含所有页面内容的主 DockPanel 控件外，还有一个内部面板，用于容纳页面标题和 ProgressBar 控件。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_222_0.png)

```xml
<!--These are located in App.xaml since they are shared across food, exercise, and measurement log pages -->
<Style x:Key="HeaderDockPanelStyle" TargetType="toolkit:DockPanel">
    <Setter Property="LastChildFill" Value="False" />
    <Setter Property="toolkit:DockPanel.Dock" Value="Top" />
</Style>

<Style x:Key="CalendarPanelStyle" TargetType="StackPanel">
    <Setter Property="Margin" Value="0,10,0,0" />
    <Setter Property="toolkit:DockPanel.Dock" Value="Right" />
</Style>

<Style x:Key="LogPanelStyle" TargetType="StackPanel">
    <Setter Property="Margin" Value="10,5,10,0" />
    <Setter Property="MaxWidth" Value="600" />
</Style>

<toolkit:DockPanel Style="{StaticResource LogDockPanelStyle}">
    <toolkit:DockPanel Style="{StaticResource HeaderPanelStyle}">
        <!-- Header and Progress Bar go here -->
    </toolkit:DockPanel>

    Progress bar right aligned-->
    <toolkit:DockPanel>
        <StackPanel Style="{StaticResource CalendarPanelStyle}">
            <!-- Global Calendar will go here-->
        </StackPanel>

        <StackPanel Style="{StaticResource LogPanelStyle}">
            <StackPanel Style="{StaticResource FoodEntryStackPanelStyle}">
                <!-- AutoCompleteBox and Custom Food controls -->
                <StackPanel>
                    <!-- DataGrid for food log entries goes here -->
                </StackPanel>
            </StackPanel>
        </StackPanel>
    </toolkit:DockPanel>
</toolkit:DockPanel>
```

代码片段 FoodLog.xaml

请注意，多个样式在多个日志页面之间共享，尽管它们在此代码片段中显示，但实际样式位于 App.xaml 中，以便运动和测量日志页面也能利用这些通用样式。完成页面布局后，你需要添加标题文本和 ProgressBar。标题文本将只是页面的标题，在此例中为“Food Log”。ProgressBar 是用户界面的一个很好的补充，每当存在可能耗时的异步操作时，你都可以使其可见。你不一定需要知道服务器操作需要多长时间，因此你要展示的并不是真正的进度显示。你希望通过 ProgressBar 实现的只是向用户显示后台有事情正在进行。通过将 IsIndeterminate 属性设置为 true，ProgressBar 在可见时将只显示一个动画。以下是标题文本和 ProgressBar 的 XAML 声明。

```xml
<!-- ProgressBar Style, HeaderTextBaseStyle, and HeaderTextStyle are all in App.xaml -->
<Style x:Key="ProgressBarStyle" TargetType="ProgressBar">
    <Setter Property="Margin" Value="10,0,10,0" />
    <Setter Property="HorizontalAlignment" Value="Right" />
    <Setter Property="IsIndeterminate" Value="True" />
    <Setter Property="Height" Value="20" />
    <Setter Property="Width" Value="300" />
    <Setter Property="Visibility" Value="Collapsed" />
</Style>

<Style x:Key="HeaderTextBaseStyle" TargetType="TextBlock">
    <Setter Property="FontSize" Value="14" />
    <Setter Property="Foreground" Value="#FF000000" />
</Style>

<Style x:Key="HeaderTextStyle" TargetType="TextBlock"
    BasedOn="{StaticResource HeaderTextBaseStyle}">
    <Setter Property="Margin" Value="10,0,0,0" />
    <Setter Property="toolkit:DockPanel.Dock" Value="Left" />
</Style>

<Style x:Key="FoodLogHeaderStyle" BasedOn="{StaticResource HeaderTextStyle}">
    <Setter Property="Text" Value="Today's Food Log" />
</Style>

<TextBlock Style="{StaticResource FoodLogHeaderStyle}" />
<TextBlock x:Name="SelectedDate" Style="{StaticResource SelectedDateTextStyle}" />
<ProgressBar x:Name="ProgressBar" Style="{StaticResource ProgressBarStyle}" />
```

代码片段 FoodLog.xaml

接下来是 AutoCompleteBox 控件。AutoCompleteBox 控件在最新版本的 Silverlight Toolkit 中得到了显著改进，将为你提供在食物搜索过程中协助用户所需的一切。对于此应用程序，你需要关注几个属性，包括 FilterMode、MinimumPopulateDelay、MinimumPrefixLength 和 IsTextCompletionEnabled。要开始使用该控件，你需要在页面命名空间列表中添加以下命名空间：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_224_0.png)

```xml
xmlns:controls:input="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Controls.Input"
```

代码片段 FoodLog.xaml

以下是食物日志页面中使用的 AutoCompleteBox 的 XAML 代码：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_224_1.png)

```xml
<Style x:Key="AutoCompleteBoxStyle" TargetType="controls_input:AutoCompleteBox">
    <Setter Property="FilterMode" Value="Custom" />
    <Setter Property="IsTextCompletionEnabled" Value="False" />
    <Setter Property="Margin" Value="10,0,0,0" />
    <Setter Property="Width" Value="320" />
    <Setter Property="MaxWidth" Value="320" />
    <Setter Property="MinimumPopulateDelay" Value="500" />
    <Setter Property="MinimumPrefixLength" Value="3" />
</Style>
<Style x:Key="FoodSearchingTextStyle" BasedOn="{StaticResource LogPanelSearchingTextStyle}" TargetType="TextBlock">
    <Setter Property="Text" Value="Searching Foods..." />
</Style>
<TextBlock Text="Search" Style="{StaticResource LogPanelLabelStyle}" />
<controls_input:AutoCompleteBox x:Name="AutoComplete" Style="{StaticResource AutoCompleteBoxStyle}">
    <controls_input:AutoCompleteBox.ItemTemplate>
        <DataTemplate>
            <StackPanel>
                <ContentPresenter Content="{Binding name}" />
            </StackPanel>
        </DataTemplate>
    </controls_input:AutoCompleteBox.ItemTemplate>
</controls_input:AutoCompleteBox>
<TextBlock x:Name="SearchingText" Style="{StaticResource FoodSearchingTextStyle}" />
```

代码片段 FoodLog.xaml

AutoCompleteBox 声明的 XAML 中包含一个充当标签的 TextBlock，以便用户知道这是一个搜索框。还包含另一个 TextBlock 控件，在用户在控件中键入时显示“Searching Foods ...”消息。这只是为界面增加了一点清晰度，以便用户知道在控件中键入食物名称时确实有事情正在发生。至于 AutoCompleteBox 本身，你正在将 FilterMode、IsTextCompletionEnabled、MinimumPopulateDelay 和 MinimumPrefixLength 属性设置为表 5-3 中显示的值。

表 5-3: AutoCompleteBox 属性

| 属性 | 值 | 用途 |
| :--- | :--- | :--- |
| FilterMode | Custom<br>可能的值包括 StartsWith、Contains、None、Custom | 你将使用 String.Contains 逻辑，但不返回所有可能的食物并在客户端运行逻辑，而是在服务器上执行筛选，因此需要 Custom。 |
| IsTextCompletionEnabled | False | 你希望用户自行选择，因此将此设置为 false。否则，控件将默认自动进行最接近的匹配。 |
| MinimumPopulateDelay | 3 | 此值基本上确保在实际数据库查询发生之前，用户至少有三秒钟开始键入。 |
| MinimumPrefixLength | 3 | 控件使用此值来确定在执行查询之前需要输入的最小字符数。 |

