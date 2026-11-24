
file picker displayed. The user then interacts with it.

When the user selects a file from the picker and presses OK (or presses Cancel), Windows is ready to deliver a file back to your program. The Completed callback method in your program (here called OnPickSingleFileCompleted) is called with a first argument that is the same object that PickSingleFileAsync returned, but I've given it a somewhat different name (asyncInfo) because now it actually has some information for us.

If an error occurred—which is unlikely in this case—the ErrorCode property of this asyncInfo argument is non-null and equals an Exception object that describes the problem. (For the most part I will be ignoring errors in this little exercise.) Otherwise, the Completed handler calls GetResults on the IAsyncOperation<StorageFile> object. This returns an object of type StorageFile indicating the file selected by the user. However, if GetResults returns null, the user dismissed the file picker by pressing Cancel, and there's nothing further to do. Here's the code so far:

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

To open that StorageFile object for reading, you can call OpenReadAsync on it. Oh no! That's another asynchronous operation! Of course, it makes sense that opening a file is asynchronous because the call must access the disk, and that could take longer than 50 milliseconds. So, similar to the first case, OpenReadAsync returns an object of type (hold your breath) IAsyncOperation<IRandomAccessStreamWithContentType>. Once again, set the Completed handler to start the operation going.

Here's the complete OnPickSingleFileCompleted handler with the handler for the Completed event of OpenReadAsync:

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

When OnFileOpenReadCompleted is called, the file has been opened and is ready for reading and the GetResults method of the asyncInfo argument returns an object of type IRandomAccessStreamWithContentType. You create a DataReader object based on this stream, and the next step is to call LoadAsync to actually read the contents of the file into an internal buffer. Another asynchronous operation requires another Completed handler:

Both IRandomAccessStreamWithContentType and DataReader implement IClosable (which is the same as the .NET IDisposable), so they appear in using statements to automatically close and dispose of the object when it's no longer needed. Also notice that the DataReader is saved as a field.

A call to the OnDataReaderLoadCompleted handler indicates that the file is now present in memory, so the contents can be transferred to the TextBox.

Not so fast!

When you set the Completed property of a method like LoadAsync, the DataReader class creates a secondary thread of execution that performs the job of accessing the file and reading it into memory.

The Completed handler in your code is then called, and it runs in that secondary thread. You cannot access user interface objects from that thread.

For any particular window, there can be only one application thread that handles user input and displays graphics that interact with this input. This “UI thread” (as it’s called) is consequently very important and very special to Windows applications because all interaction with the user must occur through this thread.

This prohibition can be generalized: DependencyObject is not thread safe. Any object based on a class that derives from DependencyObject can only be accessed by the thread that creates that object.

In the particular problem we’ve encountered, the code that transfers text into a TextBox must run in the UI thread. Fortunately, there’s a way to do it. To compensate for the fact that it’s not thread safe, DependencyObject has a property named Dispatcher that returns an object of type CoreDispatcher. The HasThreadAccess property of CoreDispatcher lets you know if you can access this particular DependencyObject from the thread in which the code is running. If you can’t (and even if you can), you can put a chunk of code on a queue for execution by the thread that created the object. You do this by calling the Invoke method referencing a method in your code that will run in the proper thread.

Here’s the OnDataReaderLoadCompleted method calling Invoke on the Dispatcher property of the page. It doesn’t matter which CoreDispatcher object you use; because all the user interface objects were created in the same UI thread, they all work identically. The last argument passed to Invoke is passed to the handler as the Context property of the event arguments:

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

The SetTextBoxText method runs in the UI thread so that it can safely set the text from the file into the TextBox.

Very often, the method to be executed in the UI thread is passed as an anonymous method to Invoke, like this:

```csharp
this.Dispatcher.Invoke(CoreDispatcherPriority.Normal, (sender, args) =>
{
    textbox.Text = text;
},
this, null);
```

Indeed, all the Completed methods can be defined as anonymous methods, and that's what I've done for the logic to save a file in MetroPad1.

Even so, saving to a file is potentially more involved that opening a file because four asynchronous operations are involved: PickSaveFileAsync on the FileSavePicker, OpenAsync on the StorageFile to get a stream from which to create a DataWriter, and then, after calling WriteString on this DataWriter, calling StoreAsync and FlushAsync. However, there are some shortcuts. The FileIO class in Windows.Storage contains static methods that can read and write entire StorageFile objects in one big gulp.

In summary, in implementing the Save As button, I've used the shortcut methods for the file I/O and anonymous methods for the Completed handler and Invoke method. Everything goes in the Click handler for the button:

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

This actually isn't too bad, but as the number of nested anonymous handlers builds up, the structure
