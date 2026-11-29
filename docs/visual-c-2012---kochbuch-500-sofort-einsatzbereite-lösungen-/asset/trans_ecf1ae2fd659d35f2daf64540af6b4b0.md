
}

以下事件由 Charms bar 中的“共享”功能触发：

```
async void DataRequested(DataTransferManager sender, DataRequestedEventArgs args) {
}
```

即使您的应用程序原则上支持 DataRequested 事件，也有可能您的应用程序尚未准备好进行数据传输（数据尚未加载、正忙于其他事务等）。在这种情况下，您应显示相应的消息：

```
if (CheckBox1.IsChecked == true)
{
 args.Request.FailWithDisplayText("Bitte gedulden Sie sich noch etwas ...");
 return;
}
```

我们无需自己关心 DataPackage，它将通过参数直接传递：

```
DataPackage datapackage = args.Request.Data;
```

我们设置一个简短标题（将在 Flyout 中显示）：

```
datapackage.Properties.Title = "Beispiel-App";
```

可选：您还可以显示更长的描述：

```
datapackage.Properties.Description = "Daten aus der Beispiel-App";
```

如果共享图像数据，您还可以分配一张缩略图，目标应用可以在实际图像可用之前显示它：

```
datapackage.Properties.Thumbnail = RandomAccessStreamReference.CreateFromUri(
 new Uri("ms-appx:///Bulbon.png"));
```

共享文本：

```
datapackage.SetText(TextBox1.Text);
```

我们还会一并复制一张位图：

```
datapackage.SetBitmap(RandomAccessStreamReference.CreateFromUri(
 new Uri("ms-appx:///bulboff.png")));
```

或者，您也可以共享 StorageFiles：

```
datapackage.SetBitmap(RandomAccessStreamReference.CreateFromUri(
 new Uri("ms-appx:///bulboff.png")));
```

传递 Package：

```
datapackage.SetStorageItems(items);
}
```

并非在所有情况下都应依赖用户的知识（调用 Charms bar，点击“共享”功能等）。您也可以直接从应用中激活共享功能，只需调用 ShowShareUI 方法即可：

```
private void Button_Click_0(object sender, RoutedEventArgs e)
{
    DataTransferManager.ShowShareUI();
}
...
```

## 测试

调用应用后，打开 Charms bar 并点击“共享”功能。随后，根据复选框（共享已激活）的设置，应会出现以下 Flyout：当前不支持共享：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_523_0.png)

现在可以共享了：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_523_1.png)

如您所见，将显示您应用的设置属性以及一系列可以处理所提供数据的目标应用。

我们的示例实际上除了文本还共享了一个文件和一张图形。但是，目标应用如何处理这“海量信息”完全取决于您。例如，如果您选择邮件应用，它只会插入关联的文件，而忽略文本和图像数据。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_524_0.png)

但是，如果您仅发送文本，邮件应用会将其插入消息正文中。这里显然还有很大的改进空间。

### 备注

您肯定也注意到，潜在目标的列表相当有限。您可以通过让自己的应用支持“共享协议”来自行解决这个问题。具体工作原理，请参阅以下配方：

- R165 从其他应用消耗数据

## R165 从其他应用消耗数据

除了共享数据之外，对某些类型的应用来说，消耗共享数据也很有趣。最突出的示例是邮件应用，它会将传递的数据（文本、图像或文件）集成到新电子邮件中。您只需填写地址数据，即可发送电子邮件。成功集成所需的步骤如下：

1. 将应用注册为共享目标
2. 定义支持的数据/文件格式
3. 实现入口点 OnShareTargetActivated
4. 定义用于显示和接收数据的页面
5. 评估数据

这看起来比剪贴板要复杂一些，但这里涉及的也是一个更广泛的方法。

我们的示例程序应能够：

- 文件列表，
- 文本
- 和位图数据

从其他应用接收并“处理”。示例中，我们将把传递的文本作为文本文件保存在应用程序目录中。文件列表将在应用中稍后显示，文件可以查看。

> 注意：新闻应用等可以作为数据源。

### 界面

创建一个新应用并添加两个页面。BasicPage1.xaml 是应用显示的默认页面，即正常启动应用时看到的页面。

```
...
<ScrollViewer VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Auto"
    Grid.Row="1" ZoomMode="Disabled">
    <StackPanel Margin="120,8,0,8">
...
</ScrollViewer>
...
```

我们的文件查看器及文件列表显示的简单框架如下：

```
<TextBlock Style="{StaticResource BasicTextStyle}">
    Gespeicherte Texte:</TextBlock>
<ListBox Name="ListBox" Height="390"
    SelectionChanged="ListBox_SelectionChanged">
    <TextBox Name="TextBox" AcceptsReturn="True" Height="200" IsReadOnly="True" />
    <Image Name="Image"/>
</ListBox>
</StackPanel>
```

InsertPage.xaml 同样简单，它是稍后在共享 Flyout 中出现的操作界面。这里我们首先使用 ListBox 和 Image 控件显示传递的数据，可选地，用户可以保存文件：

```
<common:LayoutAwarePage
    x:Name="pageRoot"
    d:ExtensionType="ShareTarget"
    ...
    mc:Ignorable="d">
...
<ScrollViewer VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Auto"
    Margin="9,50,0,0"
    Grid.Row="0" ZoomMode="Disabled">
    <StackPanel>
In der ListView zeigen wir die übergebenen Daten an:
<ListView Name="ListBox1" Height="200"/>
Das Image zeigt mögliche Bilddaten:
<Image Name="Image1" Height="200" />
Mit der Schaltfläche kann der Nutzer die Texte abspeichern und gleichzeitig die Share-Operation beenden:
<Button Click="Button_Click_2" Name="Button1">Text speichern</Button>
</StackPanel>
</ScrollViewer>
```

注意：请设置页面布局，以适应显示应用的较窄 Flyout 窗口，这里您例外情况下无法独占整个屏幕（示例请参见下图）。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_526_0.png)

接下来，更大的工作量落在您身上，即评估数据。

注意：在此处不要吝啬错误处理，因为所提供的数据是否正确，只有在这里才能查明。

### 将应用注册为共享目标

要将您的应用标记为数据接收方，首先必须向清单文件 Package.appxmanifest 添加“目标共享”声明。在左侧列表中选择相应条目，然后单击“添加”。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_527_0.png)

在上述输入面板中，您还可以立即添加应用支持的文件格式。只有当共享的数据与上述数据类型匹配时，您的应用才会在 Charms bar 中显示。

如果还要交换文件（数据类型 StorageItems），则还必须定义此操作允许哪些文件类型。您可以逐个列出类型，也可以在“支持所有文件类型”旁打勾。

这样一来，您的应用就可以从 WinRT 的角度充当文件共享的目标。您的应用现在也会作为目标显示出来。但是，仍缺少应用的实际入口点，即与共享操作相关并在您的应用中被调用的方法。
