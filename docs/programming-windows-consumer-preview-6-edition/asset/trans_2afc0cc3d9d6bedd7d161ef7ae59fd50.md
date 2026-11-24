

string settingsXml = null;

using (StringWriter stringWriter = new StringWriter())
{
    XmlSerializer xmlSerializer = new XmlSerializer(typeof(AppSettings));
    xmlSerializer.Serialize(stringWriter, this);
    settingsXml = stringWriter.ToString();
}

StorageFolder storageFolder = ApplicationData.Current.LocalFolder;
StorageFile storageFile = null;

try
{
    storageFile = await storageFolder.CreateFileAsync(FILENAME,
                                                    CreationCollisionOption.ReplaceExisting);
}
catch (Exception)
{
    // TODO: This shouldn't happen, but it might
}

await FileIO.WriteTextAsync(storageFile, settingsXml);
}

当程序首次运行时，AppSettings.LoadAsync 尝试访问设置文件，但该文件不存在。会抛出一个异常，相反，该方法只是实例化 AppSettings。该实例将具有所有默认值。

## XamlCruncher 页面

现在已创建足够的部件，可以开始组装此应用程序。以下是 BlankPage.xaml：

项目：XamlCruncher | 文件：BlankPage.xaml（摘录）

```
<Page ... >
    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
            <RowDefinition Height="Auto" />
        </Grid.RowDefinitions>

        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="*" />
            <ColumnDefinition Width="Auto" />
        </Grid.ColumnDefinitions>

        <TextBlock Name="filenameText"
                   Grid.Row="0"
                   Grid.Column="0"
                   Grid.ColumnSpan="2"
                   FontSize="18"
                   TextTrimming="WordEllipsis" />
<local:SplitContainer x:Name="splitContainer"
    Orientation="{Binding Orientation}"
    SwapChildren="{Binding SwapEditAndDisplay}"
    MinimumSize="200"
    Grid.Row="1"
    Grid.Column="0"
    Grid.ColumnSpan="2">
<local:SplitContainer.Child1>
<local:TabbableTextBox x:Name="editBox"
    AcceptsReturn="True"
    FontSize="{Binding FontSize}"
    TabSpaces="{Binding TabSpaces}"
    TextChanged="OneEditBoxTextChanged"
    SelectionChanged="OneEditBoxSelectionChanged"/>
</local:SplitContainer.Child1>
<local:SplitContainer.Child2>
<local:RulerContainer x:Name="resultContainer"
    ShowRuler="{Binding ShowRuler}"
    ShowGridLines="{Binding ShowGridLines}" />
</local:SplitContainer.Child2>
</local:SplitContainer>
```

```
<TextBlock Name="statusText"
    Text="OK"
    Grid.Row="2"
    Grid.Column="0"
    FontSize="18"
    TextWrapping="Wrap" />
<TextBlock Name="lineColText"
    Grid.Row="2"
    Grid.Column="1"
    FontSize="18" />
</Grid>
```

```
<Page.BottomAppBar>
<AppBar Padding="0 10">
<c:StackPanel Orientation="Horizontal" HorizontalAlignment="Left">
<StackPanel Orientation="Horizontal" HorizontalAlignment="Left">
<Button Style="{StaticResource RefreshAppBarButtonStyle}"
    Click="OnRefreshAppBarButtonClick" />
<Button Style="{StaticResource AppBarButtonStyle}"
    Content="&#xE115;"
    AutomationProperties.Name="Options"
    Click="OnOptionsAppBarButtonClick" />
</StackPanel>
<StackPanel Orientation="Horizontal" HorizontalAlignment="Right">
<Button Style="{StaticResource AppBarButtonStyle}"
       Content="&#xE184;"
       AutomationProperties.Name="Open"
       Click="OnOpenAppBarButtonClick" />
<Button Style="{StaticResource SaveAppBarButtonStyle}"
       AutomationProperties.Name="Save As"
       Click="OnSaveAsAppBarButtonClick" />
<Button Style="{StaticResource AppBarButtonStyle}"
       Content="&#xE159;"
       AutomationProperties.Name="Save"
       Click="OnSaveAppBarButtonClick" />
<Button Style="{StaticResource AddAppBarButtonStyle}"
       Click="OnAddAppBarButtonClick" />
</StackPanel>
</Grid>
</Page.BottomAppBar>
</Page>
```

主 Grid 包含三行：

- 用于加载的文件名（名为 "filenameText" 的 TextBlock），
- SplitContainer，
- 以及底部的状态栏。

状态栏由两个名为“statusText”（用于指示可能的 XAML 解析错误）和“lineColText”（用于 TabbableTextBox 的行和列）的 TextBlock 元素组成。Grid 进一步划分为两列，用于该状态栏的两个组件。

页面的大部分由 SplitContainer 占据，你会发现它包含绑定到 AppSettings 的 Orientation 和 SwapEditAndDisplay 属性。SplitContainer 包含一个 TabbableTextBox（绑定到 AppSettings 的 FontSize 和 TabSpaces 属性）和一个 RulerContainer（绑定到 ShowRuler 和 ShowGridLines）。所有这些绑定强烈表明 BlankPage 的 DataContext 设置为 AppSettings 的一个实例。

XAML 文件底部包含应用栏的 Button 定义。

如你所料，代码隐藏文件是项目中最长的文件，但我将分若干模块化章节进行讨论，以免讨论过于令人难以承受。以下是构造函数、Loaded 处理程序和一些简单方法：

项目：XamlCruncher | 文件：BlankPage.xaml.cs（摘录）

```
public sealed partial class BlankPage : Page
{
    ...
    AppSettings appSettings;

StorageFile loadedStorageFile;

public BlankPage()
{
    this.InitializeComponent();

    --

    // Why aren't these set in the generated C# files?
    editBox = splitContainer.Child1 as TabbableTextBox;
    resultContainer = splitContainer.Child2 as RulerContainer;

    // Set a fixed-pitch font for the TextBox
    Language language = new Language();
    LanguageFontGroup languageFontGroup = new LanguageFontGroup(language.LanguageTag);
    LanguageFont languageFont = languageFontGroup.FixedWidthTextFont;
    editBox.FontFamily = new FontFamily(languageFont.FontFamily);

    Loaded += OnLoaded;
}
```

```
async void OnLoaded(object sender, RoutedEventArgs args)
{
    // Load AppSettings and set to DataContext
    appSettings = await AppSettings.LoadAsync();
    this.DataContext = appSettings;

    // Other initialization
    await SetDefaultXamlFile();
    ParseText();
    editBox.Focus(FocusState.Keyboard);
    DisplayLineAndColumn();
}
```

```
async Task SetDefaultXamlFile()
{
    editBox.Text =
        "<?xml xmlns=\"http://schemas.microsoft.com/winfx/2006/xaml/presentation\"\r\n" +
        "    xmlns:x=\"http://schemas.microsoft.com/winfx/2006/xaml\"\r\n" +
        "<TextBlock Text=\"Hello, Windows 8!\"\r\n" +
        "    FontSize=\"48\" />\r\n\r\n" +
        "</Page>";

    editBox.IsModified = false;
    loadedStorageFile = null;
    filenameText.Text = "";
}
```

```
void OnEditBoxSelectionChanged(object sender, RoutedEventArgs args)
{
    DisplayLineAndColumn();
}
```

```
void DisplayLineAndColumn()
{
    int line, col;
    editBox.GetPositionFromIndex(editBox.SelectionStart, out line, out col);
    LineColText.Text = String.Format("Line {0} Col {1}", line + 1, col + 1);

    if (editBox.SelectionLength > 0)
    {
        editBox.GetPositionFromIndex(editBox.SelectionStart + editBox.SelectionLength - 1,
                                     out line, out col);
        LineColText.Text += String.Format(" - Line {0} Col {1}", line + 1, col + 1);
    }
    ...
}
```

构造函数首先修复一个涉及 editBox 和 resultContainer 字段的小错误。XAML 解析器在编译期间肯定会创建这些字段，但运行时它们不会由 InitializeComponent 调用设置。

构造函数的其余部分根据 LanguageFontGroup 类提供的预定义字体，在 TabbableTextBox 中设置等宽字体。这显然是从 Windows Runtime 获取实际字体系列名称的唯一方法。

其余的初始化在 Loaded 事件处理程序中进行，因为它需要调用 AppSettings.LoadAsync 异步方法，而异步方法不能在构造函数中调用。页面的 DataContext 设置为 AppSettings 实例，这可能与你从 BlankPage.xaml 文件中的数据绑定所预期的一样。

OnLoaded 方法首先在 TabbableTextBox 中设置一段默认 XAML 并调用 ParseText 来解析它。（你很快就会看到它是如何工作的。）TabbableTextBox 被分配键盘输入焦点，OnLoaded 最后显示初始行和列，之后每当 TextBox 选择更改时都会更新。

你可能会好奇，为什么 SetDefaultXamlFile 被定义为 async 并返回 Task，而它实际上不包含任何异步代码。稍后你会发现，此方法被用作文件 I/O 逻辑中另一个方法的参数，这就是我不得不这样奇怪定义它的唯一原因。编译器会生成一条警告消息，因为它不包含任何 await 逻辑。

## 解析 XAML

XamlCruncher 的主要工作是将一段 XAML 传递给 XmlReader.Load 并获取一个对象。AppSettings 类中名为 AutoParsing 的属性允许每次按键时都发生这种情况，或者它会等待直到你按下应用栏上的刷新按钮。

如果 XmlReader.Load 遇到错误，它会引发异常，程序随后会在底部状态栏中以红色显示该错误，并为 TabbableTextBox 中的文本着色。

