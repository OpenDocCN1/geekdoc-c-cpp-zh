

```
RadioButton radioButton = child as RadioButton;
    radioButton.IsChecked = (TextWrapping)radioButton.Tag == (TextWrapping)args.NewValue;
}
```

```
void OnRadioButtonChecked(object sender, RoutedEventArgs args)
{
    this.TextWrapping = (TextWrapping)(sender as RadioButton).Tag;
}
```

“Wrap options”应用栏按钮的事件处理程序位于 BlankPage 代码隐藏文件中。该事件处理程序实例化一个 WrapOptionsDialog 对象，并从 TextBox 的 TextWrapping 属性初始化其 TextWrapping 属性。然后它在代码中定义两个 TextWrapping 属性之间的绑定。这允许用户直接在 TextBox 中查看更改此属性的结果。然后将 WrapOptionsDialog 对象设为新 Popup 对象的子级：

项目：MetroPad | 文件：BlankPage.xaml.cs (节选)

```
void OnWrapOptionsAppBarButtonClick(object sender, RoutedEventArgs args)
{
    // Create dialog
    WrapOptionsDialog wrapOptionsDialog = new WrapOptionsDialog
    {
        TextWrapping = txtbox.TextWrapping
    };

    // Bind dialog to TextBox
    Binding binding = new Binding
    {
        Source = wrapOptionsDialog,
        Path = new PropertyPath("TextWrapping"),
        Mode = BindingMode.TwoWay
    };
    txtbox.SetBinding(TextBox.TextWrappingProperty, binding);

    // Create popup
    Popup popup = new Popup
    {
        Child = wrapOptionsDialog,
        IsLightDismissEnabled = true
    };

    // Adjust location based on content size
    wrapOptionsDialog.SizeChanged += (dialogSender, dialogArgs) =>
    {
        popup.VerticalOffset = this.ActualHeight - wrapOptionsDialog.ActualHeight -
                               this.BottomAppBar.ActualHeight - 48;
        popup.HorizontalOffset = 48;
    };

    // Open the popup
    popup.IsOpen = true;
}
```

如您所见，Popup 还具有“轻量级关闭”模式，允许您通过点击弹出窗口外部任意位置来关闭它。默认情况下未启用此属性，但在大多数情况下应启用它。

难点在于定位 Popup。它具有 VerticalOffset 和 HorizontalOffset 属性用于此目的，但通常此类弹出窗口位于应用栏正上方，这意味着您需要知道弹出窗口的高度、页面的高度和应用栏的高度才能正确定位。我发现，在对话框控件上设置 SizeChanged 事件是获取此信息并执行计算的好方法。

Click 处理程序通过将 Popup 的 IsOpen 属性设置为 true 来结束，如下所示：

![](img/9d61d99743d35bdf4f16b955a5508be2_243_0.png)

当用户点击 Popup 外部任意位置时，Popup 会自动关闭，然后用户需要再次点击以关闭应用栏。与 AppBar 类似，Popup 具有 Opened 和 Closed 事件，如果您需要执行某些初始化或清理操作。例如，可以为 Popup 的 Closed 事件安装处理程序，并使用它将 AppBar 的 IsOpen 属性设置为 false。

## Windows 运行时文件 I/O

MetroPad1 具有“打开”和“另存为”按钮。如果它是真实应用程序，还将具有“新建”和“保存”按钮，并且如果您在未保存先前工作的情况下按下“新建”或“打开”，它会提示您保存文件。该逻辑将在 XamlCruncher 中介绍。此处更谦逊的目标是向您介绍 Windows 运行时 FileOpenPicker 和 FileSavePicker 类，以及一些基本的 Windows 运行时文件 I/O。

如果您熟悉 .NET System.IO 命名空间，可以利用已有的知识，但与之相比，Windows 8 版本的 System.IO 可能看起来有些“瘦削”。请做好准备，迎接大量新的文件 I/O 类和概念。整个文件和流接口已被重新设计，任何访问磁盘的方法都是异步的。幸运的是，C# 5.0 引入了两个新关键字 await 和 async，这使得使用异步方法非常容易。但首先，我想向您展示如何在不使用 await 和 async 的情况下使用这些异步方法。

FileOpenPicker 和 FileSavePicker 类定义在 Windows.Storage.Pickers 命名空间中。这些选择器会接管应用程序的屏幕，并在完成之前不将控制权返回给应用程序。如果这对您来说不可接受，您可能需要探索 Windows.Storage.BulkAccess 命名空间中的 FolderInformation 类，以自行获取文件和子目录。

FileOpenPicker 和 FileSavePicker 类会将 StorageFile 类型的对象返回给您的应用程序。StorageFile 定义在 Windows.Storage 命名空间中，表示一个未打开的文件。在此 StorageFile 对象上调用 Open 方法之一，会为您提供一个表示为 InputStream 或 IRandomAccessStream 等接口的流对象。然后，您可以将 DataReader 或 DataWriter 对象附加到此流上以进行读取或写入。流类和接口位于 Windows.Storage.Streams 中。通过 System.IO 中定义的扩展方法，还可以从 Windows 运行时对象创建 .NET Stream 对象，然后使用一些熟悉的 .NET 对象（例如 StreamReader 或 StreamWriter）来处理这些文件。您可能能够挽救一些使用 .NET 流的现有代码，并且还需要这些 .NET 流对象来读取和写入 XML 文件。

调用 FileOpenPicker 的唯一先决条件是向 FileTypeFilter 集合添加至少一个字符串（例如 ".txt"）。然后调用 PickSingleFileAsync 方法。

请注意该方法名称的最后五个字母：Async，即“asynchronous”的缩写。这是 Windows 运行时中非常重要的五个字母序列。

如您所知，Windows Metro 程序与 Windows 桌面程序类似，都是事件驱动的，并且结构很像状态机。初始化后，程序会在内存中处于休眠状态，等待事件。这些事件通常表示用户界面中的活动。有时它们表示系统范围的更改，例如显示方向的切换。有时它们表示文件下载已进度、完成或失败。

应用程序尽快处理事件，然后将控制权返回给操作系统以等待更多事件，这一点很重要。如果应用程序不能快速处理事件，可能会变得无响应。出于此原因，应用程序应将非常耗时的工作交给次要执行线程。专用于用户界面的线程应保持空闲，不承担重型处理。

但是，如果 Windows 运行时本身中的某个特定方法调用耗时较长怎么办？应用程序程序员是否需要预料到该问题并将该调用放在次要线程中？

不，这似乎不合理。出于此原因，当 Microsoft 开发人员设计 Windows 运行时时，他们试图识别任何可能需要超过 50 毫秒才能将控制权返回给应用程序的方法调用。大约 10–15% 的 Windows 运行时符合条件。这些方法被设为异步，这意味着这些方法本身会分派次要线程来执行耗时处理。它们会非常快地将控制权返回给应用程序，并在完成后稍后通知应用程序。

这些异步方法都带有 Async 后缀，并且都具有相似的定义模式。

FileOpenPicker 类中显示选择器并返回用户所选文件的方法调用肯定不会在 50 毫秒以内将控制权返回给程序。因此，它没有名为 PickSingleFile 的方法调用，而是有一个名为 PickSingleFileAsync 的方法调用。

以下是 MetroPad1 中应用栏“打开”按钮的 Click 处理程序，展示了 FileOpenPicker 的创建和初始化，以及 PickSingleFileAsync 调用：

项目：MetroPad1 | 文件：BlankPage.xaml.cs (节选)

```
void OnOpenAppBarButtonClick(object sender, RoutedEventArgs args)
{
    FileOpenPicker picker = new FileOpenPicker();
    picker.FileTypeFilter.Add(".txt");

    IAsyncOperation<StorageFile> asyncOp = picker.PickSingleFileAsync();
    asyncOp.Completed = OnPickSingleFileCompleted;
}

void OnPickSingleFileCompleted(IAsyncOperation<StorageFile> asyncInfo, AsyncStatus asyncStatus)
{
    ...
}
```

PickSingleFileAsync 会快速返回，但它不是返回用户所选的 StorageFile，而是返回泛型类型 IAsyncOperation<StorageFile> 的对象。该 StorageFile 类型很重要，因为 PickSingleFileAsync 最终会将其交付给您的程序，只是不会立即交付。出于此原因，像 IAsyncOperation 这样的对象有时被称为 "future" 或 "promise"。

IAsyncOperation<T> 派生自 IAsyncInfo 接口，该接口定义了名为 Cancel 和 Close 的方法，以及名为 Id、Status 和 ErrorCode 的属性。IAsyncOperation<T> 接口还定义了一个名为 Completed 的属性，您会注意到在本代码中对其进行了设置。

此 Completed 属性是 AsyncOperationCompletedHandler<T> 类型的委托。尽管它定义为属性，但其功能类似于事件。（区别在于，事件可以有多个处理程序，但属性只能有一个。）

要实际启动 FileOpenPicker 的显示，您的程序只需将 IAsyncOperation<StorageFile> 对象的 Completed 属性设置为所需类型的方法，此处名为 OnPickSingleFileCompleted。

没有单独的 Start 方法。设置 Completed 属性会启动它，但可能不会立即启动。如果您的方法在设置 Completed 属性后包含任何代码，则会先执行该代码。只有在 OnOpenAppBarButtonClick 将控制权返回给操作系统之后，才是 the

