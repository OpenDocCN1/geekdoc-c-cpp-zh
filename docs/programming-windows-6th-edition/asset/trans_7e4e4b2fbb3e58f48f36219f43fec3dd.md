

## 应用程序栏

接下来的两个 MetroPad 程序可能代表了创建 Metro 风格记事本应用程序的第一步。这些程序不使用菜单，而是通过应用程序栏公开其命令。为了保持程序适当简短，我省略了一些在真正的记事本类应用程序中可能预期的功能。MetroPad1 和 MetroPad2 功能等效，但使用不同的异步文件 I/O 方法。以下是 MetroPad1 的 BlankPage.xaml 文件：

```
<Page >

<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBox Name="textBox"
             FontSize="24"
             AcceptsReturn="True" />
</Grid>

<Page.BottomAppBar>
    <AppBar Padding="10 0">
        <Grid>
            <StackPanel Orientation="Horizontal"
                        HorizontalAlignment="Left">

                <Button Style="{StaticResource AppBarButtonStyle}"
                        Content="&#xE11E;"
                        AutomationProperties.Name="Wrap options"
                        Click="OnWrapOptionsAppBarButtonClick" />
            </StackPanel>

            <StackPanel Orientation="Horizontal"
                        HorizontalAlignment="Right">

                <Button Style="{StaticResource AppBarButtonStyle}"
                        Content="&#xE184;"
                        AutomationProperties.Name="Open"
                        Click="OnOpenAppBarButtonClick" />

                <Button Style="{StaticResource SaveAppBarButtonStyle}"
                        AutomationProperties.Name="Save As"
                        Click="OnSaveAsAppBarButtonClick" />
            </StackPanel>
        </Grid>
    </AppBar>
</Page.BottomAppBar>
</Page>
```

我给 TextBox 设置了稍大的字体，以便更容易尝试滚动和换行。在代码隐藏文件的构造函数中，Loaded 事件的处理程序会给 TextBox 输入焦点，以便程序准备好接受您的输入：

```
public BlankPage()
{
    this.InitializeComponent();

    Loaded += (sender, args) =>
    {
        textBox.Focus(FocusState.Keyboard);
    };
}
```

如 XAML 文件所示，通过将 Page 的 BottomAppBar 属性拆分为属性元素并将其设置为 AppBar 元素，将应用程序栏添加到页面中。'10 0' 的 Padding 值是标准值，在左右两侧各放置 10 像素的填充，以防止内容靠得太靠近边缘。

通常，应用程序栏左侧有一些按钮，右侧有一些按钮。握持平板电脑时，这些按钮比中间的按钮更方便。您可以用几种 XAML 方式将按钮分配到左右两侧。也许最简单的方法是将两个水平 StackPanel 元素放在单单元格 Grid 中，并分别将其对齐到右侧和左侧。

建议将新建（或添加）按钮放在最右侧，虽然此程序没有新建按钮，但其他与文件相关的按钮也应出现在右侧，因为它们与新建相关。我能够使用预定义的 SaveAppBarButtonStyle，但不得不为其他两个项目指定自己的符号和文本。

运行 MetroPad 时，可能不明显有任何事情发生，因为程序完全由一个具有浅白色背景的 TextBox 组成。但您可以在 TextBox 中输入一些诗歌（或其他文本），当您在屏幕顶部或底部滑动手指时，您将看到以下内容：

![](img/9d61d99743d35bdf4f16b955a5508be2_239_0.png)

使用应用程序栏时，请勿将 RequestedTheme 指定为 Light。无论何种情况，AppBar 都有黑色背景，按钮的深色轮廓和文本将几乎不可见。

AppBar 定义了一个 IsOpen 属性，如果您希望应用程序栏在用户首次运行程序时可见，可以将其初始化为 true。如果程序在用户执行某个命令之前无法使用，这样做可能有意义。

单击其中一个按钮不会自动关闭应用程序栏。必须在代码中通过将 IsOpen 设置为 false 来关闭。但是，用户可以通过两种方式之一手动关闭应用程序栏：再次在顶部或底部滑动手指，或触摸应用程序栏外的任何位置。第一种关闭方式始终有效。第二种称为轻量关闭，您可以通过将 IsSticky 属性设置为 true 来覆盖默认行为。

AppBar 还定义了 Opened 和 Closed 事件，如果您需要在应用程序栏打开时对其进行初始化，或在关闭时保存设置。

## 弹出窗口和对话框

当单击 MetroPad1 应用程序栏中标记为“换行选项”的按钮时，程序会显示一个带有“换行”和“不换行”项的小对话框。此类对话框通常定义为 UserControl，我将其命名为 WrapOptionsDialog。XAML 文件使用 RadioButton 控件表示这两个选项：

```
Project: MetroPad1 | File: WrapOptionsDialog.xaml (excerpt)
<UserControl ... >
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel Name="StackPanel"
        Margin="724">
        <RadioButton Content="Wrap"
            Checked="OnRadioButtonChecked">
            <RadioButton.Tag>
                <TextWrapping>Wrap</TextWrapping>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="No wrap"
            Checked="OnRadioButtonChecked">
            <RadioButton.Tag>
                <TextWrapping>NoWrap</TextWrapping>
            </RadioButton.Tag>
        </RadioButton>
    </StackPanel>
</Grid>
</UserControl>
```

关于颜色的几点说明。您会注意到，此 Grid 具有标准背景画笔。它需要某种画笔，否则背景将是透明的。我之前提到过，在实现应用程序栏时不能将 RequestedTheme 设置为 Light，否则按钮会融入背景。由于此处启用了深色主题，此对话框将具有黑色背景和白色前景。

我在 Metro 风格应用程序中看到的所有对话框都有白色背景和黑色前景。但是，我在尝试翻转对话框中的颜色时遇到了令人沮丧的经历。您可以将 Grid 背景设置为 ApplicationBrush 或明确设置为白色，但在根元素上设置 Foreground 不会传播到 RadioButton 控件，即使在单个控件上明确设置 Foreground（或使用样式）也无法正确地为它们着色。

这意味着，本书中的对话框将具有黑色背景和白色前景，直到控件得到修复或来自上级的更多指导出现为止。

对话框的代码隐藏文件定义了一个名为 TextWrapping 的依赖属性，类型为 TextWrapping。属性更改处理程序在设置此属性时会检查一个 RadioButton，当用户检查一个 RadioButton 时，会设置此属性：

```
Project: MetroPad | File: WrapOptionsDialog.xaml.cs (excerpt)
public sealed partial class WrapOptionsDialog : UserControl
{
    static WrapOptionsDialog()
    {
        TextWrappingProperty = DependencyProperty.Register("TextWrapping",
        typeof(TextWrapping),
        typeof(WrapOptionsDialog),
        new PropertyMetadata(TextWrapping.NoWrap, OnTextWrappingChanged));
    }

    public static DependencyProperty TextWrappingProperty { private set; get; }

    public WrapOptionsDialog()
    {
        this.InitializeComponent();
    }

    public TextWrapping TextWrapping
    {
        set { SetValue(TextWrappingProperty, value); }
        get { return (TextWrapping)GetValue(TextWrappingProperty); }
    }

    static void OnTextWrappingChanged(DependencyObject obj,
        DependencyPropertyChangedEventArgs args)
    {
        (obj as WrapOptionsDialog).OnTextWrappingChanged(args);
    }

    void OnTextWrappingChanged(DependencyPropertyChangedEventArgs args)
    {
        foreach (UIElement child in stackPanel1.Children)
        {
```

