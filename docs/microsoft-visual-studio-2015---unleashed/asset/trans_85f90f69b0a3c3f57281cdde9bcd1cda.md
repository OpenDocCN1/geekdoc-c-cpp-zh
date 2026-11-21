

点击此处查看代码图像

```csharp
[Export(typeof(IWpfTextViewCreationListener))]
[ContentType("text")]
[TextViewRole(PredefinedTextViewRoles.Document)]
internal sealed class TextAdornment1Factory :
IWpfTextViewCreationListener
{
    /// <summary>
    /// Defines the adornment layer for the adornment.
    /// This layer is ordered
    /// after the selection layer in the Z-order
    /// </summary>
    [Export(typeof(AdornmentLayerDefinition))]
    [Name("TextAdornment1")]
    [Order(After =
    PredefinedAdornmentLayers.Selection,
    Before = PredefinedAdornmentLayers.Text)]
    [TextViewRole(PredefinedTextViewRoles.Document)]
    public AdornmentLayerDefinition
    editorAdornmentLayer = null;

    /// <summary>
    /// Instantiates a TextAdornment1 manager when a
    /// textView is created.
    /// </summary>
    /// <param name="textView">The <see
    /// cref="IWpfTextView"/> upon which the
    /// adornment should be placed</param>
    public void TextViewCreated(IWpfTextView textView)
    {
        new TextAdornment1(textView);
    }
}
```

现在，这里是视口饰品工厂。

点击此处查看代码图像

```csharp
[Export(typeof(IWpfTextViewCreationListener))]
[ContentType("text")]
[TextViewRole(PredefinedTextViewRoles.Document)]
internal sealed class PurpleBoxAdornmentFactory :
IWpfTextViewCreationListener
{
    /// <summary>
    /// Defines the adornment layer for the scarlet
    /// adornment. This layer is ordered
    /// after the selection layer in the Z-order
    /// </summary>
    [Export(typeof(AdornmentLayerDefinition))]
    [Name("ViewportAdornment1")]
    [Order(After = PredefinedAdornmentLayers.Caret)]
    [TextViewRole(PredefinedTextViewRoles.Document)]
    public AdornmentLayerDefinition
    editorAdornmentLayer = null;

    /// <summary>
    /// Instantiates a ViewportAdornment1 manager when
    /// a textView is created.
    /// </summary>
    /// <param name="textView">The <see
    /// cref="IWpfTextView"/> upon which the
    /// adornment should be placed</param>
    public void TextViewCreated(IWpfTextView textView)
    {
        new ViewportAdornment1(textView);
    }
}
```

注意各自通过 Order 特性定义的不同层顺序（[Order(After = PredefinedAdornmentLayers.Caret)] 与 [Order(After = PredefinedAdornmentLayers.Selection, Before = PredefinedAdornmentLayers.Text)] 相比）。

## 管理扩展和更新

在详细介绍编辑器扩展点之前，我们简要提及了扩展和更新窗口。该对话框通过“工具”菜单中的“扩展和更新”启动。扩展管理器使用的用户界面（UI）简洁明了（参见图 16.6）。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_727_0.png)

图 16.6 Visual Studio 扩展和更新管理器。

您可以管理已安装的扩展，浏览可在线获取的扩展，或查看当前已安装扩展的可用更新。左窗格用于选择要管理的扩展或更新的位置/类别。中间窗格提供相应扩展列表；在此处，您可以禁用或启用扩展，以及安装或卸载扩展。在图 16.6 中，您可以清楚地看到运行四个不同扩展模板项目后安装的所有扩展。右窗格提供当前选定扩展的常规信息。在左窗格中选择“联机”可让您浏览和安装托管在线的扩展（参见图 16.7）。您也可以通过访问 http://visualstudiogallery.msdn.microsoft.com/ 将自己的扩展发布到联机库。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_728_0.png)

图 16.7 在线查找扩展。

### 注意

Visual Studio 库和 Visual Studio 仅完全支持使用 VSIX 打包的扩展。基于 MSI 的扩展可以在此查看和安装，但 Visual Studio 无法通过此 UI 启用或禁用它们。基于 VSI 的扩展完全不受“扩展和更新”窗口支持。

## 创建您自己的基于 MEF 的编辑器扩展

您现在已掌握构建自定义扩展所需的所有要素。让我们通过一个简单的示例，从头到尾构建一个扩展，该扩展在编辑器角落的一个窗口中显示一些基本代码度量。从功能上讲，您需要完成以下任务：

- 通过解析当前加载的代码文件来计算所需的代码统计信息
- 在 WPF 用户控件上公开一组属性以保存这些度量值（并且这些属性也会显示这些度量值）
- 将 WPF 用户控件显示为编辑器视口饰品

由于这涉及创建与编辑器视口关联的新饰品，您可以很幸运地从视口饰品模板为我们生成的代码开始。

使用 VSIX 项目模板创建名为 CodeMetricAdornment 的新项目。然后向项目中添加一个名为 CodeMetricViewportAdornment 的新编辑器视口饰品项。最后，添加一个名为 CodeMetricDisplayControl 的 WPF 用户控件。（如果您不熟悉 WPF 或 XAML 开发，可能需要阅读第 21 章“构建 WPF 应用程序”的部分内容。）

您的基准项目结构应如图 16.8 所示。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_729_0.png)

图 16.8 创建新饰品项目。

现在打开 CodeMetricViewportAdornment 类本身。在类中，添加一个字段来保存 WPF 用户控件对象，并删除模板代码使用的当前 Image 字段。

点击此处查看代码图像

```csharp
private CodeMetricDisplayControl _displayControl = new CodeMetricDisplayControl();
```

我们稍后将介绍代码计数算法。首先，让我们专注于在用户控件（CodeMetricDisplayControl）中创建内容。我们需要在控件中显示三个度量值及其三个标签；使用网格非常合适。

由于网格已默认作为控件的根布局元素包含在内，您只需稍微调整其显示即可。向网格添加三行和两列。

点击此处查看代码图像

```xml
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="auto" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition />
        <RowDefinition />
        <RowDefinition />
    </Grid.RowDefinitions>
</Grid>
```

在网格中，添加六个 TextBlock 对象——三个用于保存标签，三个用于保存实际计数。

点击此处查看代码图像

```xml
<TextBlock Grid.Column="0" Grid.Row="0"
    VerticalAlignment="Center"
    x:Name="TextBlockLOC"
    Padding="5">Total Lines of Code:
</TextBlock>
<TextBlock Grid.Column="0" Grid.Row="1"
    x:Name="TextBlockComments"
    VerticalAlignment="Center"
    Padding="5">Comment Lines:</TextBlock>
<TextBlock Grid.Column="0" Grid.Row="2"
    x:Name="TextBlockWhitespace"
    VerticalAlignment="Center"
    Padding="5">Whitespace Lines:</TextBlock>
<TextBlock Grid.Column="1" Grid.Row="0"
    VerticalAlignment="Center">0</TextBlock>
<TextBlock Grid.Column="1" Grid.Row="1"
    VerticalAlignment="Center">0</TextBlock>
<TextBlock Grid.Column="1" Grid.Row="2"
    VerticalAlignment="Center">0</TextBlock>
```

在 CodeMetricDisplayControl 类中，还要为这些整数中的每一个添加一个属性。

点击此处查看代码图像

```csharp
public partial class CodeMetricDisplayControl :
    UserControl
{
    private int _loc = 0; //total lines of code
    private int _whitespace = 0; //whitespace (empty) lines
    private int _comments = 0; //total lines that are comments

    public int LinesOfCode
    {
        get { return _loc; }
        set { _loc = value; Refresh(); }
    }

    public int CommentLines
    {
        get { return _comments; }
        set { _comments = value; Refresh(); }
    }

    public int WhitespaceLines
    {
        get { return _whitespace; }
        set { _whitespace = value; Refresh(); }
    }
}
```

