

## 演示者

使用 PresentersPage 时，会用到一些演示者控件——Border 和 Viewbox。Border 用于将两个 TextBox 元素分组。因为 Border 元素只能包含一个子元素，所以在 Border 元素内使用了 StackPanel。Border 指定了 Background、BorderBrush 和 BorderThickness。

以下代码片段中的两个 Viewbox 控件用于拉伸 Button 控件。第一个 Viewbox 使用 Fill 模式拉伸，以完全填充 Viewbox 内的按钮，而第二个 Viewbox 使用 Uniform 模式拉伸。使用 Uniform 时，会保持宽高比（代码文件 ControlsSamples/View/PresentersPage.xaml）：

```xml
<Border Background="LightSeaGreen" BorderBrush="DarkGreen" BorderThickness="12"
        Margin="12" Padding="8">
    <StackPanel Orientation="Vertical">
        <TextBox Header="Title" x:Name="Title" FontSize="34" />
        <TextBox Header="Publisher" x:Name="Publisher" FontSize="34" />
    </StackPanel>
</Border>
<Viewbox Grid.Row="0" Stretch="Fill" StretchDirection="Both">
    <Button Margin="4" FontSize="14">Button with fill stretch</Button>
</Viewbox>
<Viewbox Grid.Row="2" Stretch="Uniform" StretchDirection="Both">
    <Button Margin="4" FontSize="14">Button with uniform stretch</Button>
</Viewbox>
```

图 33-7 显示了运行中的应用的演示者页面。在这里，你可以看到 TextBox 控件是如何被包围的，以及按钮在两种不同的 Viewbox 配置下的显示效果。

![](img/f39ef1cbdb002552be11a83e02969baf_1176_0.png)

图 33-7

> 注意 派生自控件的类具有隐式边框，可以使用 BorderThickness 和 BorderBrush 属性进行自定义。

## 视差

ParallaxView 提供视差效果。使用视差效果，你可以在前景显示列表，在背景显示图片。背景中的图片移动速度比前景慢，从而产生三维效果，即视差效果。

示例应用程序 ParallaxViewSample 演示了此效果，你可以使用滑块来增加或减少该效果。

示例应用中显示的是 LunchMenu 对象的简单模型（代码文件 ParallaxViewSample/Models/LunchMenu.cs）：

```csharp
public class LunchMenu
{
    public int MenuId { get; set; }
    public string Text { get; set; }
    public string ImageUrl { get; set; }
}
```

ParallaxView 控件将 Image 定义为子元素。你也可以为背景创建其他形状。ParallaxView 的 Source 属性绑定到 ListView 控件。ListView 控件显示项目列表，并绑定到 LunchMenu 对象列表。要使用 ParallaxView 定义效果，需要设置 HorizontalShift 和 VerticalShift 属性。如所示的源代码中，ListView 垂直滚动，因此我们来讨论垂直移动。当 VerticalShift 设置为 0 时，没有视差效果。将值设置为 100 表示 ParallaxView 配置为比 ListView 小 100 像素，因此 ListView 滚动速度更快。以下代码片段将 HorizontalShift 和 VerticalShift 属性绑定到滑块，因此你可以在应用运行时配置该效果（代码文件 ParallaxViewSample/MainPage.xaml）：

```xml
<StackPanel Orientation="Vertical">
    <Slider x:Name="HorizontalSlider" Header="Horizontal Shift" Minimum="0"
        Maximum="1000" Value="0" />
    <Slider x:Name="VerticalSlider" Header="Vertical Shift" Minimum="0"
        Maximum="1000" Value="0" />
</StackPanel>

<ParallaxView Source="{x:Bind MenuItems}" Grid.Row="1"
    HorizontalShift="{x:Bind HorizontalSlider.Value, Mode=OneWay}"
    VerticalShift="{x:Bind VerticalSlider.Value, Mode=OneWay}">
    <Image Source="https://kantinen01.blob.core.windows.net/menuiimages/"
        + "Hirschragout_1024" />
    <Image>
    </Image>
</ParallaxView>

<ListView HorizontalAlignment="Center" x:Name="MenuItems"
    ItemsSource="{x:Bind MenuItems, Mode=OneWay}" SelectionMode="None" Grid.Row="1">
    <ListView.ItemTemplate>
        <DataTemplate x:DataType="local:LunchMenu">
            <Grid Margin="12">
                <Image Width="300" Source="{x:Bind ImageUrl, Mode=OneWay}" />
                <TextBlock Margin="12" VerticalAlignment="Bottom"
                    HorizontalAlignment="Center" Text="{x:Bind Text, Mode=OneWay}"
                    Style="{StaticResource SubtitleTextBlockStyle}" FontWeight="Bold" />
            </Grid>
        </DataTemplate>
    </ListView.ItemTemplate>
</ListView>
```

> 注意 数据绑定将在本章后面的“数据绑定”部分中详细说明。

运行应用时，你可以看到背景图片与前景以不同速度移动，如图 33-8 所示。

![](img/f39ef1cbdb002552be11a83e02969baf_1178_0.png)

图 33-8

要查看水平模式下的视差效果，可以将 ListView 更改为水平滚动。为此，可以按照以下代码片段所示更改 ListView 的 ItemsPanel。在可下载的代码示例中，需要取消注释此 ListView 配置以使其生效（代码文件 ParallaxViewSample/MainPage.xaml）：

```xml
<ListView HorizontalAlignment="Center" x:Name="MenuItems"
    ItemsSource="{x:Bind MenuItems, Mode=OneWay}" SelectionMode="None"
    ScrollViewer.VerticalScrollBarVisibility="Disabled"
    ScrollViewer.VerticalScrollMode="Disabled" Grid.Row="1"
    ScrollViewer.HorizontalScrollBarVisibility="Auto"
    ScrollViewer.HorizontalScrollMode="Enabled"
    IsItemClickEnabled="True">
    <ItemsPanel.Panel>
        <ItemsPanelTemplate>
            <StackPanel Orientation="Horizontal" />
        </ItemsPanelTemplate>
    </ItemsPanel.Panel>
    <ListView.ItemTemplate>
        <DataTemplate x:DataType="model:LunchMenu">
            <Grid Margin="12">
                <ColumnDefinition Width="120" />
                <RowDefinition Height="100" />
                <Image Source="{x:Bind ImageUrl, Mode=OneWay}" />
                <Border VerticalAlignment="Stretch" HorizontalAlignment="Stretch">
                    <TextBlock TextAlignment="Center" Text="{x:Bind Text, Mode=OneWay}"
                        Style="{StaticResource SubtitleTextBlockStyle}" FontWeight="Bold" />
                </Border>
            </Grid>
        </DataTemplate>
    </ListView.ItemTemplate>
</ListView>
```

图 33-9 显示了 ParallaxViewSample 的水平版本。

![](img/f39ef1cbdb002552be11a83e02969baf_1179_0.png)

图 33-9

## 派生自控件的控件

直接从基类 Control 派生的控件属于此类别。以下表格描述了其中一些控件。

| 控件 | 说明 |
|---|---|
| TextBox | 此控件用于显示简单的非格式化文本。此控件可用于用户输入。Text 属性包含用户输入。PlaceholderText 允许向用户提供有关在输入字段中输入什么的信息。通常会在附近显示一些关于输入文本内容的信息。这可以直接使用 Reader 属性完成。 |
| RichEditBox | 与 TextBox 控件相反，RichEditBox 允许格式化文本、超链接和图像。Document 属性使用文本对象模型 (TOM)。第 36 章将详细介绍使用此控件。你可以使用 Microsoft Word 创建可读入 RichEditBox 的 RTF 文件。 |
| PasswordBox | 此控件用于输入密码。它具有专用于密码输入的属性，例如 PasswordChar 用于定义用户输入密码时应显示的字符。输入的密码可以使用 Password 属性检索。此控件还具有与 TextBox 控件类似的 Header 和 PlaceholderText 属性。 |
| ProgressRing | 此控件指示操作正在进行中。它显示为环形“旋转器”。另一个用于显示正在进行操作的控件是 ProgressBar，但它属于范围控件。 |
| DatePicker CalendarDatePicker CalendarView | DatePicker 和 CalendarDatePicker 控件用于允许用户选择日期。当用户知道日期且显示日历无帮助时，DatePicker 很有用。CalendarDatePicker 内部使用 CalendarView。如果日历需要始终可见，或者需要选择多个日期，可以使用 CalendarView。请注意，还有一个 DatePickerFlyout（派生自 Flyout 的控件），它允许用户在新打开的窗口中选择日期。 |
| TimePicker | TimePicker 允许用户输入时间。与 DatePicker 类似，使用 TimePicker 时也可以使用 TimePickerFlyout。 |
| AppBarSeparator | AppBarSeparator 控件可用作 CommandBar 内的分隔符。 |
| ColorPicker | ColorPicker 允许用户选择颜色。 |
| Hub HubSection | Hub 控件允许在平移视图中对内容进行分组。此控件中的内容在多个 HubSection 控件中定义。许多应用使用 Hub 控件来使用“Hero”图片布局应用的主视图。此控件将在“导航”部分中稍后讨论。 |
| UserControl | UserControl 是一种可用于重用并简化页面 XAML 代码的控件。用户控件可以添加到页面中，你将在本章和下一章中使用用户控件。 |
| Page | Page 类本身派生自 UserControl，因此它也是一个 UserControl。页面用于从 Frame 中导航。导航将在“导航”部分中稍后讨论，并在第 34 章“XAML 应用的模式”中与 MVVM 模式一起讨论。 |

