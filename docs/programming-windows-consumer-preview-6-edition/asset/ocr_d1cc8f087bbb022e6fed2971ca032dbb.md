qualified. These methods were made asynchronous, meaning that the methods themselves spin off secondary threads to do the lengthy processing. They return control back to the application very quickly and later notify the application when they've completed.

These asynchronous methods are all identified with the Async suffix, and they all have similar definition patterns.

The method call in FileOpenPicker class that displays the picker and returns a file selected by the user definitely will not return control to the program in under 50 milliseconds. Consequently, instead of a method call named PickSingleFile, it has a method call named PickSingleFileAsync.

Here's the Click handler for the application bar Open button in MetroPad1 showing the creation and initialization of FileOpenPicker, and the PickSingleFileAsync call:

```
Project: MetroPad1 | File: BlankPage.xaml.cs (excerpt)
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

PickSingleFileAsync returns quickly, but instead of returning with a StorageFile selected by the user, it returns an object of the generic type IAsyncOperation<StorageFile>. That StorageFile type is important, because that's what the PickSingleFileAsync will eventually deliver to your program but just not right away. For that reason, sometimes an object like IAsyncOperation is called a “future” or a “promise.”

IAsyncOperation<T> derives from the IAsyncInfo interface, which defines methods named Cancel and Close and properties named Id, Status, and ErrorCode. The IAsyncOperation<T> interface additionally defines a property named Completed, which you'll notice is set in this code.

This Completed property is a delegate of type AsyncOperationCompletedHandler<T>. Although it's defined as a property, it functions like an event. (The difference is that an event can have multiple handlers but a property can have only one.)

To actually initiate the display of the FileOpenPicker, your program simply sets the Completed property of the IAsyncOperation<StorageFile> object to a method of the required type, named here OnPickSingleFileCompleted.

There is no separate Start method. Setting the Completed property starts it going but perhaps not right away. If your method contains any code after the Completed property is set, that code will be executed first. Only after OnOpenAppBarButtonClick returns control back to the operating system is the