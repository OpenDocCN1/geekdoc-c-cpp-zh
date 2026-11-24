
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

The event handler for the “Wrap options” application bar button is in the BlankPage code-behind file. The event handler instantiates a WrapOptionsDialog object and initializes its TextWrapping property from the TextWrapping property of the TextBox. It then defines a binding in code between the two TextWrapping properties. This allows the user to see the result of changing this property directly in the TextBox. The WrapOptionsDialog object is then made a child of a new Popup object:

Project: MetroPad | File: BlankPage.xaml.cs (excerpt)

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

As you can see, Popup also has a “light dismiss” mode that lets you dismiss the Popup by tapping anywhere outside it. By default this property is not enabled, but in most cases it should be.

The hard part is positioning the Popup. It has VerticalOffset and HorizontalOffset properties for that purpose, but generally popups such as this are positioned just above the application bar, which means that you need to know the height of the popup, the height of the page, and the height of the application bar to get it right. I’ve found that setting a SizeChanged event on the dialog control is a good way to obtain this information and perform the calculation.

The Click handler concludes by setting the IsOpen property of the Popup to true, and here it is:

![](img/9d61d99743d35bdf4f16b955a5508be2_243_0.png)

The Popup is automatically dismissed when the user taps anywhere outside the Popup, and then the user needs to tap once more to dismiss the application bar. Like AppBar, Popup has Opened and Closed events if you need to perform some initialization or cleanup. For example, it’s possible to install a handler for the Closed event of Popup and use that to set the IsOpen property of the AppBar to false.

## Windows Runtime File I/O

MetroPad1 has Open and Save As buttons. If it were a real application, it would also have New and Save buttons and it would prompt you to save a file if you pressed New or Open without saving your previous work. That logic is coming up in XamlCruncher. The more modest goal here is to introduce you to the Windows Runtime FileOpenPicker and FileSavePicker classes, as well as some rudimentary Windows Runtime file I/O.

If you’re familiar with the .NET System.IO namespace, you can leverage some of what you already know, but the Windows 8 version of System.IO might look a bit emaciated in comparison. Be prepared for plenty of new file I/O classes and concepts. The whole file and stream interface has been revamped, and any method that accesses a disk is asynchronous. Fortunately, C# 5.0 has introduced two new keywords await and async, which make working with asynchronous methods very easy. But first I want to show you how to use these asynchronous methods without await and async.

The FileOpenPicker and FileSavePicker classes are defined in the Windows.Storage.Pickers namespace. These pickers take over the screen from your application and don't return control to the application until they have completed. If this is unacceptable to you, you'll probably want to explore the FolderInformation class in the Windows.Storage.BulkAccess namespace for obtaining files and subdirectories on your own.

The FileOpenPicker and FileSavePicker classes deliver an object of type StorageFile back to your application. StorageFile is defined in the Windows.Storage namespace and represents an unopened file. Calling one of the Open methods on this StorageFile object gives you a stream object represented as an interface such as InputStream or IRandomAccessStream. You can then attach a DataReader or DataWriter object to this stream for reading or writing. The stream classes and interfaces are found in Windows.Storage.Streams. Through extension methods defined in System.IO, it's also possible to create a .NET Stream object from the Windows Runtime object, and then use some familiar .NET objects, such as StreamReader or StreamWriter, for dealing with these files. You might be able to salvage some existing code that uses .NET streams, and you'll also need these .NET stream objects for reading and writing XML files.

The only prerequisite for invoking FileOpenPicker is adding at least one string to the FileTypeFilter collection (for example, ".txt"). You then call the PickSingleFileAsync method.

Notice the last five letters of that method name: Async, short for “asynchronous.” That’s a very important sequence of five letters in the Windows Runtime.

As you know, a Windows Metro program is similar to a Windows Desktop program in being event-driven and structured much like a state machine. Following initialization, a program sits dormant in memory waiting for events. Very often these events signal activity in the user interface. Sometimes they signal systemwide changes, such as a switch in the orientation of the display. Sometimes they signal that a file download has progressed or completed or failed.

It’s important that applications process events as quickly as possible and then return control back to the operating system to wait for more events. If an application does not process events quickly, it could become unresponsive. For this reason, applications should relegate very lengthy jobs to secondary threads of execution. The thread devoted to the user interface should remain free and unencumbered of heavy processing.

But what if a particular method call in the Windows Runtime itself takes a long time? Is an application programmer expected to anticipate that problem and put that call in a secondary thread?

No, that seems unreasonable. For that reason, when the Microsoft developers were designing the Windows Runtime, they attempted to identify any method call that could require more than 50 milliseconds to return control to the application. Approximately 10–15% of the Windows Runtime qualified. These methods were made asynchronous, meaning that the methods themselves spin off secondary threads to do the lengthy processing. They return control back to the application very quickly and later notify the application when they've completed.

These asynchronous methods are all identified with the Async suffix, and they all have similar definition patterns.

The method call in FileOpenPicker class that displays the picker and returns a file selected by the user definitely will not return control to the program in under 50 milliseconds. Consequently, instead of a method call named PickSingleFile, it has a method call named PickSingleFileAsync.

Here's the Click handler for the application bar Open button in MetroPad1 showing the creation and initialization of FileOpenPicker, and the PickSingleFileAsync call:

Project: MetroPad1 | File: BlankPage.xaml.cs (excerpt)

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

PickSingleFileAsync returns quickly, but instead of returning with a StorageFile selected by the user, it returns an object of the generic type IAsyncOperation<StorageFile>. That StorageFile type is important, because that's what the PickSingleFileAsync will eventually deliver to your program but just not right away. For that reason, sometimes an object like IAsyncOperation is called a "future" or a "promise."

IAsyncOperation<T> derives from the IAsyncInfo interface, which defines methods named Cancel and Close and properties named Id, Status, and ErrorCode. The IAsyncOperation<T> interface additionally defines a property named Completed, which you'll notice is set in this code.

This Completed property is a delegate of type AsyncOperationCompletedHandler<T>. Although it's defined as a property, it functions like an event. (The difference is that an event can have multiple handlers but a property can have only one.)

To actually initiate the display of the FileOpenPicker, your program simply sets the Completed property of the IAsyncOperation<StorageFile> object to a method of the required type, named here OnPickSingleFileCompleted.

There is no separate Start method. Setting the Completed property starts it going but perhaps not right away. If your method contains any code after the Completed property is set, that code will be executed first. Only after OnOpenAppBarButtonClick returns control back to the operating system is the
