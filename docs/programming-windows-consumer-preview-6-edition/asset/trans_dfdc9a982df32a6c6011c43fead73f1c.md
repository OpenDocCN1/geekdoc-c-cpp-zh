

文件选择器已显示。用户随后与其交互。

当用户从选择器中选择文件并按下确定（或按下取消）时，Windows 准备将文件交还给你的程序。你的程序中的 Completed 回调方法（此处称为 OnPickSingleFileCompleted）将被调用，其第一个参数与 PickSingleFileAsync 返回的对象相同，但我给它起了一个略有不同的名称（asyncInfo），因为现在它实际上为我们提供了一些信息。

如果发生错误（在这种情况下不太可能），则此 asyncInfo 参数的 ErrorCode 属性不为 null，并且等于描述问题的 Exception 对象。（在大部分情况下，我将忽略这个小练习中的错误。）否则，Completed 处理程序会在 IAsyncOperation<StorageFile> 对象上调用 GetResults。这将返回一个 StorageFile 类型的对象，指示用户选择的文件。但是，如果 GetResults 返回 null，则用户通过按下取消关闭了文件选择器，无需进一步操作。目前为止的代码如下：

Project: MetroPad | File: BlankPage.xaml.cs (excerpt)

```csharp
void OnPickSingleFileCompleted(IAsyncOperation<StorageFile> asyncInfo, AsyncStatus asyncStatus)
{
    if (asyncInfo.ErrorCode != null)
        return;

    StorageFile storageFile = asyncInfo.GetResults();

    if (storageFile == null)
        return;

    IAsyncOperation<IRandomAccessStreamWithContentType> asyncOp = storageFile.OpenReadAsync();
    asyncOp.Completed = OnFileOpenReadCompleted;
}
```

```csharp
void OnFileOpenReadCompleted(IAsyncOperation<IRandomAccessStreamWithContentType> asyncInfo,
                             AsyncStatus asyncStatus)
{
    ...
}
```

要打开该 StorageFile 对象以进行读取，可以在其上调用 OpenReadAsync。哦不！这又是一个异步操作！当然，打开文件是异步的也是合理的，因为该调用必须访问磁盘，这可能需要超过 50 毫秒。因此，与第一种情况类似，OpenReadAsync 返回一个类型为（屏住呼吸）IAsyncOperation<IRandomAccessStreamWithContentType> 的对象。再次，设置 Completed 处理程序以启动操作。

以下是带有 OpenReadAsync 的 Completed 事件处理程序的完整 OnPickSingleFileCompleted 处理程序：

Project: MetroPad | File: BlankPage.xaml.cs (excerpt)

```csharp
DataReader dataReader;
...
void OnFileOpenReadCompleted(IAsyncOperation<IRandomAccessStreamWithContentType> asyncInfo,
                             AsyncStatus asyncStatus)
{
    if (asyncInfo.ErrorCode != null)
        return;

    using (IRandomAccessStreamWithContentType stream = asyncInfo.GetResults())
    {
        using (dataReader = new DataReader(stream))
        {
            uint length = (uint)stream.Size;
            DataReaderLoadOperation asyncOp = dataReader.LoadAsync(length);
            asyncOp.Completed = OnDataReaderLoadCompleted;
        }
    }
}
void OnDataReaderLoadCompleted(IAsyncOperation<uint> asyncInfo, AsyncStatus asyncStatus)
{
    ...
}
```

当调用 OnFileOpenReadCompleted 时，文件已打开并准备好进行读取，asyncInfo 参数的 GetResults 方法返回一个 IRandomAccessStreamWithContentType 类型的对象。你基于此流创建一个 DataReader 对象，下一步是调用 LoadAsync 以实际将文件内容读入内部缓冲区。另一个异步操作需要另一个 Completed 处理程序：

IRandomAccessStreamWithContentType 和 DataReader 都实现 IClosable（与 .NET IDisposable 相同），因此它们出现在 using 语句中，以便在不再需要对象时自动关闭和释放对象。还要注意，DataReader 被保存为字段。

对 OnDataReaderLoadCompleted 处理程序的调用表明文件现在已存在内存中，因此可以将内容传输到 TextBox。

别急！

当你为类似 LoadAsync 的方法设置 Completed 属性时，DataReader 类会创建一个辅助执行线程，该线程负责访问文件并将其读入内存。

随后，你代码中的 Completed 处理程序将被调用，并且在该辅助线程中运行。你不能从该线程访问用户界面对象。

对于任何特定窗口，只能有一个应用程序线程来处理用户输入并显示与该输入交互的图形。这个“UI 线程”（如其称呼）因此对 Windows 应用程序非常重要且非常特殊，因为所有与用户的交互都必须通过此线程进行。

这一禁令可以推广：DependencyObject 不是线程安全的。基于从 DependencyObject 派生的类的任何对象只能由创建该对象的线程访问。

在我们遇到的特定问题中，将文本传输到 TextBox 的代码必须在 UI 线程中运行。幸运的是，有一种方法可以做到这一点。为了补偿其非线程安全的事实，DependencyObject 有一个名为 Dispatcher 的属性，该属性返回 CoreDispatcher 类型的对象。CoreDispatcher 的 HasThreadAccess 属性可让你知道是否可以从正在运行代码的线程访问此特定 DependencyObject。如果不能（即使可以），你可以将一段代码放入队列，由创建该对象的线程执行。你可以通过调用引用你代码中将在正确线程中运行的方法的 Invoke 方法来实现这一点。

以下是 OnDataReaderLoadCompleted 方法在页面的 Dispatcher 属性上调用 Invoke。你使用哪个 CoreDispatcher 对象无关紧要；因为所有用户界面对象都在同一个 UI 线程中创建，因此它们的工作方式完全相同。传递给 Invoke 的最后一个参数将作为事件参数的 Context 属性传递给处理程序：

Project: MetroPad | File: BlankPage.xaml.cs (excerpt)

```csharp
void OnDataReaderLoadCompleted(IAsyncOperation<uint> asyncInfo, AsyncStatus asyncStatus)
{
    if (asyncInfo.ErrorCode != null)
        return;

    uint length = asyncInfo.GetResults();
    string text = dataReader.ReadString(length);

    this.Dispatcher.Invoke(CoreDispatcherPriority.Normal,
    SetTextBoxText, this, text);
}
```

```csharp
void SetTextBoxText(object sender, InvokedHandlerArgs args)
{
    string text = args.Context as string;
    textbox.Text = text;
}
```

SetTextBoxText 方法在 UI 线程中运行，因此可以安全地将文件中的文本设置到 TextBox 中。

非常常见的是，要在 UI 线程中执行的方法作为匿名方法传递给 Invoke，如下所示：

```csharp
this.Dispatcher.Invoke(CoreDispatcherPriority.Normal, (sender, args) =>
{
    textbox.Text = text;
},
this, null);
```

确实，所有 Completed 方法都可以定义为匿名方法，而我正是为 MetroPad1 中保存文件的逻辑这样做的。

即便如此，保存到文件可能比打开文件更复杂，因为涉及四个异步操作：FileSavePicker 上的 PickSaveFileAsync、StorageFile 上的 OpenAsync 以获取用于创建 DataWriter 的流，然后在对该 DataWriter 调用 WriteString 之后，调用 StoreAsync 和 FlushAsync。但是，有一些捷径。Windows.Storage 中的 FileIO 类包含静态方法，可以一次性读取和写入整个 StorageFile 对象。

总之，在实现“另存为”按钮时，我对文件 I/O 使用了捷径方法，对 Completed 处理程序和 Invoke 方法使用了匿名方法。所有内容都放在按钮的 Click 处理程序中：

Project: MetroPad1 - File: BlankPage.xaml.cs (excerpt)

```csharp
void OnSaveAsAppBarButtonClick(object sender, RoutedEventArgs args)
{
    FileSavePicker picker = new FileSavePicker();
    picker.DefaultFileExtension = ".txt";
    picker.FileTypeChoices.Add("Text", new List<string> { ".txt" });

    picker.PickSaveFileAsync().Completed = (asyncInfo, asyncStatus) =>
    {
        if (asyncInfo.ErrorCode != null)
        return;

        StorageFile storageFile = asyncInfo.GetResults();

        if (storageFile == null)
        return;

        string text = null;

        this.Dispatcher.Invoke(CoreDispatcherPriority.Normal,
        (dispatcherSender, dispatcherArgs) =>
        {
            text = textbox.Text;
        },
        this, null);

        FileIO.WriteTextAsync(storageFile, text).Completed = (asyncInfo2, asyncStatus2) =>
        {
        });
    }
}
```

这其实还不错，但随着嵌套匿名处理程序数量的增加，结构

