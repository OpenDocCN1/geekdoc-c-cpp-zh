

## 实例化选择器

```csharp
FileOpenPicker fileopen = new FileOpenPicker();
```

## 设置筛选器

```csharp
fileopen.FileTypeFilter.Add("*");
```

## 打开对话框

```csharp
StorageFile file = await fileopen.PickSingleFileAsync();
```

## 评估

```csharp
if (file != null)
{
    ListBox1.Items.Add("Auswahl: " + file.Path);
    await file.CopyAsync(ApplicationData.Current.LocalFolder);
}
```

除了上一示例中已显示的列表视图外，FileOpenPicker 还允许使用缩略图视图。你可以通过代码（ViewMode 属性）在这两种视图之间进行选择，但用户稍后无法再更改。

```csharp
fileopen.FileTypeFilter.Clear();
```

## 设置筛选器

```csharp
fileopen.FileTypeFilter.Add(".jpg");
```

## 启用缩略图视图

```csharp
fileopen.ViewMode = PickerViewMode.Thumbnail;
```

## 起始目录选择

```csharp
fileopen.SuggestedStartLocation = PickerLocationId.PicturesLibrary;
```

## 打开按钮说明

```csharp
fileopen.CommitButtonText = "Diese Datei in die ewigen Jagdgründe befördern";
```

## 文件选择

```csharp
var files = await fileopen.PickMultipleFilesAsync();
```

## 显示

```csharp
if (files != null)
{
    foreach (var file1 in files)
    {
        ListBox1.Items.Add("Auswahl: " + file1.Path);
    }
}
```

**注意：** 文件不仅可以在一个位置中选择，在选择文件后，用户还可以切换到其他目录并在那里选择文件。因此，请做好从多个来源处理文件的准备。

`FileSavePicker` 的基本操作过程与 `OpenFilePicker` 相同，只是在此情况下，你必须通过 `FileTypeChoices` 预先指定可能的文件扩展名。使用 `DefaultFileExtension` 确定文件扩展名的默认选择，可使用 `SuggestedFileName` 预先指定一个可能的文件名。对话框的显示通过 `PickSaveFileAsync` 进行。

```csharp
private async void Button_Click_3(object sender, RoutedEventArgs e)
{
    // Instanz erzeugen:
    FileSavePicker filesave = new FileSavePicker();
    // Dateitypauswahl festlegen (diese filtern auch die Ansicht):
    filesave.FileTypeChoices.Add("Vektorgrafik",
    new List<string>() { ".wmf", ".emf" });
    filesave.FileTypeChoices.Add("Pixelgrafik",
    new List<string>() { ".jpg", ".png" });
    // Die Standard-Extension festlegen:
    filesave.DefaultFileExtension = ".wmf";
    // Einen Dateinamen vorgeben (dieser kann editiert werden):
    filesave.SuggestedFileName = "Karte.wmf";
    // Dialog anzeigen:
    StorageFile file = await filesave.PickSaveFileAsync();
    // Rückgabe auswerten:
    if (file != null)
    {
        ListBox1.Items.Add("Auswahl: " + file.Path);
        await FileIO.AppendTextAsync(file, "Mal etwas Text schreiben ... \r\n");
    }
}
```

除了文件选择，WinRT 还提供目录选择，你可以使用它来获取任意目录的有效 `StorageFolder` 对象。随后，你的应用对该目录拥有完全访问权限。

**注意：** 完全访问还意味着，你的应用现在可以删除实际上不在应用访问范围内的文件。

```csharp
private async void Button_Click_4(object sender, RoutedEventArgs e)
{
```

## 实例化

```csharp
FolderPicker folderpic = new FolderPicker();
```

## 显示所有文件

```csharp
folderpic.FileTypeFilter.Add("*");
```

## 选择列表视图

```csharp
folderpic.ViewMode = PickerViewMode.List;
```

## 我们在图片库中启动

```csharp
folderpic.SuggestedStartLocation = PickerLocationId.PicturesLibrary;
```

## 显示对话框

```csharp
StorageFolder folder = await folderpic.PickSingleFolderAsync();
```

## 评估对话框

```csharp
if (folder != null)
{
```

## 在所选目录中创建文件

```csharp
StorageFile file = await folder.CreateFileAsync("daten.txt",
CreationCollisionOption.OpenIfExists);
```

## 我们用无意义的内容填充文件

```csharp
await FileIO.AppendTextAsync(file, "Mal etwas Text schreiben ... \r\n");
await FileIO.AppendTextAsync(file, "Mal etwas Text schreiben ... \r\n");
await FileIO.AppendTextAsync(file, "Mal etwas Text schreiben ... \r\n");
```

## 显示此目录中的所有文件

```csharp
foreach (var f in await folder.GetFilesAsync())
{
    ListBox1.Items.Add(f.Path);
```

## 现在也可以这样做 – 删除文件

```csharp
if (f.Name == "test.txt")
    await f.DeleteAsync();
}
}
...
```

一旦你选择了文件，也就获得了对它们的完全访问权。原则上，只要你持有相应的 StorageFile 对象实例，此权限就一直有效。如果以后需要这些文件，StorageApplicationPermissions.FutureAccessList 将提供帮助。

## 测试

启动应用并测试各个例程。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_538_0.png)

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_538_1.png)

如你所见，所有选择器都有所有应用程序的那个“令人不快”的特性：它们以全屏模式打开。在 10 英寸平板电脑上这还可以理解，但在 27 英寸显示器上，乐趣就到头了，你会突然被一大堆令人困惑的图标和信息淹没。

## R167 从 MessageBox 到 MessageDialog

谁不喜欢那古老的 MessageBox 呢？不幸的是，在切换到商店应用时，你不得不部分告别它，并与新类 MessageDialog 交朋友，该类具有类似的功能。

### 界面

一个带有一些按钮和一个用于输出的 ListBox 的简单应用：

```xaml
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition/><ColumnDefinition/>
        <ColumnDefinition/><ColumnDefinition/>
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <StackPanel Grid.Row="0">
            <Button Click="Button_Click_2">MessageDialog simpel</Button>
            <Button Click="Button_Click_3">MessageDialog Auswahl, Auswertung per CommandId/Button</Button>
            <Button Click="Button_Click_4">MessageDialog Auswahl, Auswertung mit Lambda-Ausdruck/Button</Button>
            <Button Click="Button_Click_5">MessageDialog Auswahl, Auswertung mit Callback/Button</Button>
            <Button Click="Button_Click_6">MessageDialog ganz einfach</Button>
        </StackPanel>
        <ListBox Grid.Column="1" Name="ListBox1" />
    </Grid.RowDefinitions>
</Grid>
```

### 源代码与测试

在下面的示例中，我们将立即向你展示相应的 MessageDialog，这样你对流程的理解肯定会更深入：

```csharp
using Windows.UI.Popups;
...
```

模态状态消息的最简单变体：

```csharp
async private void Button_Click_2(object sender, RoutedEventArgs e)
{
```

在构造函数中，你已经传递了新对话框的消息文本和标题，该对话框的行为类似于模态弹出窗口。或者，你也可以通过 `Title` 和 `Content` 属性设置这两个值。调用通过 `ShowAsync` 进行，即使应用界面在下方，也无论如何无法被否定。

```csharp
MessageDialog msgDlg = new MessageDialog("Hallo Welt!", "Wichtige Meldung");
var res = await msgDlg.ShowAsync();
}
```

显示的对话框：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_540_0.png)

大多数情况下，不仅仅是一条简单的消息，通常还需要提供多个选项供选择。由此便产生了一系列问题：

- 如何创建更多按钮？
- 如何在使用 ESC/Enter 键时分配默认行为？
- 如何评估所选按钮？

下面的示例将回答这些问题。

```csharp
async private void Button_Click_3(object sender, RoutedEventArgs e)
{
```

创建对话框：

```csharp
MessageDialog msgDlg = new MessageDialog("Wählen Sie eine der Tasten",
"Die Qual der Wahl");
```

我们定义自己的按钮（标签、处理程序、CommandId）：

```csharp
msgDlg.Commands.Add(new UICommand("Taste 1", null, "t1"));
msgDlg.Commands.Add(new UICommand("Taste 2", null, "t2"));
```

将按钮 1 与 Enter 键关联：

```csharp
msgDlg.DefaultCommandIndex = 0;
```
