

Jeden Eintrag auswerten und den Dateiinhalt anzeigen:

```
foreach (var file in args.Files)
{
    ListBox1.Items.Add("Bearbeiten: " + file.Path);
    string inhalt = await FileIO.ReadTextAsync(file);
    ListBox1.Items.Add(inhalt);
}
```

## 注意：请注意异步执行！

## 测试

启动程序以安装它，然后立即关闭。此时，Windows 已经评估了清单文件，并已在系统中注册了 .book 类型的文件关联。

在桌面上创建一个文本文件并将其重命名为 Test.book。随后，文件图标也应该调整，将显示我们应用的图标：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_510_0.png)

右键单击文件，在菜单中选择“用...打开”条目。以下对话框显示关联已正确注册：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_510_1.png)

双击上述文件将显示我们的应用程序，列表中应显示文件名和文件内容：

## 实现文件关联

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_511_0.png)

当然，您也可以创建多个文件，全部选中，然后通过上下文菜单选择“打开”条目。在这种情况下，只启动一个应用程序实例，并将要处理的文件列表传递给它。

## 备注

如果要调试此应用，只需在 OnFileActivated 方法中设置一个断点。现在不要启动调试器，而是在“项目|属性|调试”下选择“首先不启动自己的代码，而是调试”选项。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_511_1.png)

现在启动调试器，起初不应该发生任何事情。现在单击其中一个 .book 文件以触发方法调用或应用程序调用。调试器现在将在所需位置停止。

从另一个 WinRT 应用程序，可以使用以下调用启动当前应用程序：

```
async private void Button_Click(object sender, RoutedEventArgs e)
{
    StorageFile file = await
    KnownFolders.DocumentsLibrary.GetFileAsync("Buchtest.book");
    await Launcher.LaunchFileAsync(file);
}
```

因此，您不是直接调用应用程序，而是实际上打开相关文件。Windows 将为您提供相关应用程序并相应地打开它。

## R163 使用剪贴板

多年来，在应用程序或应用之间交换数据最通用的方法仍然是老式的剪贴板。这无疑将继续保持，因为使用尤其直观简单。每个 TextBox 都可以是文本的发送方和接收方，图像可以在不保存到硬盘的情况下复制，文件列表可以从资源管理器传递给应用程序。

所有这些在商店应用中仍然有效，尽管与以前的编程相比概念有所改变。但最重要的是，剪贴板是在应用程序和桌面应用程序之间交换数据的少数途径之一。

我们的小示例仅限于我们认为最重要的剪贴板格式：

- 文本 (TXT, RTF)
- 图像
- 文件列表

## 界面

创建一个商店应用，并将以下控件添加到起始页：

```
...
<ScrollViewer VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Auto"
    Grid.Row="1" ZoomMode="Disabled">
    <StackPanel Margin="120,50,50,8" Name="MainStack">
        <StackPanel Orientation="Horizontal">
            <StackPanel Orientation="Vertical" VerticalAlignment="Top">
                <StackPanel Orientation="Horizontal" VerticalAlignment="Top">
```

一个用于文本格式数据交换的多行 TextBox：

```
<TextBox Width="300" Height="100" AcceptsReturn="True"
    Text="Beispieltext" Name="TextBox1"/>
<Button VerticalAlignment="Top" Click="Button_Click_2">Copy</Button>
<Button VerticalAlignment="Top" Click="Button_Click_3">Insert</Button>
</StackPanel>
<StackPanel Orientation="Horizontal" >
```

一个用于 RTF 格式数据交换的 RichEditBox：

```
<RichEditBox Width="300" Height="200" AcceptsReturn="True"
Name="RichEditBox1" />
<Button VerticalAlignment="Top" Click="Button_Click_4">Copy</Button>
<Button VerticalAlignment="Top">Insert</Button>
</StackPanel>
</StackPanel>
<StackPanel Orientation="Horizontal" Margin="0,40,0,0">
<StackPanel Orientation="Horizontal">
<ScrollViewer Width="300" Height="300"
VerticalScrollBarVisibility="Visible"
HorizontalScrollBarVisibility="Visible">
```

我们在 Image 中显示图像：

```
<Image Name="Image1" Source="monster.png" />
<ScrollViewer>
<Button Click="Button_Click_6">Copy</Button>
<Button Click="Button_Click_5">Insert</Button>
</StackPanel>
<StackPanel Orientation="Horizontal">
```

最后，我们还想复制或粘贴文件选择：

```
<ListBox Width="300" Height="300" Name="ListBox1">
<Button Click="Button_Click_7">Copy</Button>
<Button Click="Button_Click_8">Insert</Button>
</StackPanel>
</StackPanel>
<StackPanel>
<!-- : HIER STEHT IHR CODE -->
</ScrollViewer>
```

...

## 源代码

通过命名空间 Windows.ApplicationModel.DataTransfer，您可以使用静态类 Clipboard。第一次使用时，您会想念 SetText 或 ContainsText 等方法。这里讨论的类结构更通用，所有操作都通过 SetContent 和 GetContent 方法进行。前者期望一个 DataPackage 作为参数，后者返回一个 DataPackageView 作为返回值。

插入其他命名空间：

```
...
using Windows.ApplicationModel.DataTransfer;
```

```
using Windows.UI.Xaml.Media.Imaging;
using Windows.Storage;
using Windows.Storage.Pickers;
using Windows.Storage.Streams;

namespace Zwischenablage
{
    public sealed partial class BasicPage1 : Zwischenablage.Common.LayoutAwarePage
    {
    }
}
```

不幸的是，图像数据交换有些问题。一旦图像位于 Image 中 (BitmapImage)，您就无法再读取图像数据。出于这个原因，我们将相关的 RandomAccessStreamReference 集中保存，以便以后可以用于复制图像数据：

```
RandomAccessStreamReference imgdata;
```

加载页面时，我们首先将应用程序目录中的 RTF 文件加载到 RichEditBox：

```
private async void pageRoot_Loaded_1(object sender, RoutedEventArgs e)
{
}
```

应用程序文件夹：

```
StorageFolder installlocFolder =
    Windows.ApplicationModel.Package.Current.InstalledLocation;
```

打开文件：

```
var file = await installlocFolder.GetFileAsync("BeispielText.rtf");
```

为 RTF 数据创建流：

```
Windows.Storage.Streams.IRandomAccessStream randAccStream = await
    file.OpenAsync(Windows.Storage.FileAccessMode.Read);
```

加载 RTF 文本：

```
RichEditBox1.Document.LoadFromStream(Windows.UI.Text.TextSetOptions.FormatRtf,
    randAccStream);
```

我们还为图像数据保存一个 RandomAccessStreamReference（图像已位于 Image 中）：

```
imgdata = RandomAccessStreamReference.CreateFromUri(
    new Uri("ms-appx:///monster.png"));
}
```

复制纯文本非常简单：

```
private void Button_Click_2(object sender, RoutedEventArgs e)
{
}
```

我们创建一个 DataPackage

```
DataPackage datapackage = new DataPackage();
```

并用文本填充它：

```
datapackage.SetText(TextBox1.Text); // alternativ SelectedText
```

现在将此 DataPackage 传递给剪贴板对象：

```
Clipboard.SetContent(datapackage);
```

粘贴时的反向过程：

```
private async void Button_Click_3(object sender, RoutedEventArgs e)
{
}
```

从剪贴板数据创建一个 DataPackageView：

```
DataPackageView dpv = Clipboard.GetContent();
```

粘贴数据时，应首先通过 DataPackageView 对象确定可用格式（Contains 方法）：

```
if (dpv.Contains(StandardDataFormats.Text))
TextBox1.Text = await dpv.GetTextAsync();
}
```

**注意：** 剪贴板可以包含多个数据格式，如果不确定，粘贴时应让用户选择，或根据相应上下文决定反应。

```
private void Button_Click_4(object sender, RoutedEventArgs e)
{
DataPackage datapackage = new DataPackage();
}
```

复制 RTF 数据原则上与文本数据相同，但在这种情况下，我们首先需要处理 RTF 数据：

```
string rtfText;
RichEditBox1.Document.GetText(Windows.UI.Text.TextGetOptions.FormatRtf, out rtfText);
datapackage.SetRtf(rtfText);
Clipboard.SetContent(datapackage);
}
```

粘贴 RTF 数据也不太复杂：

```
private async void Button_Click_9(object sender, RoutedEventArgs e)
{
DataPackageView dpv = Clipboard.GetContent();
if (dpv.Contains(StandardDataFormats.Rtf))
RichEditBox1.Document.SetText(Windows.UI.Text.TextSetOptions.FormatRtf,
await dpv.GetTextAsync());
}
```

