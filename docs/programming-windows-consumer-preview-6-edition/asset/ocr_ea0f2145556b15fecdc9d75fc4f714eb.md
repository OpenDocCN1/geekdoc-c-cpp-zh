method to conclude. The FileIO.WriteTextAsync method doesn't return anything, and nothing else in the Click handler is dependent on its conclusion. That await operator can be removed in this case and the program will work the same:

```
FileIO.WriteTextAsync(storageFile, textbox.Text);
```

You'll get a warning message from the compiler, but it's OK. The await operator is crucial only when you need a return value from the asynchronous method or when the method must complete before program logic continues.

Here's the Click handler for the Open button now using the static FileIO.ReadTextAsync shortcut method:

```
Project: MetroPad | File: BlankPage.xaml.cs (excerpt)

async void OnOpenAppBarButtonClick(object sender, RoutedEventArgs args)
{
    FileOpenPicker picker = new FileOpenPicker();
    picker.FileTypeFilter.Add(".txt");

    // Asynchronous call!
    StorageFile storageFile = await picker.PickSingleFileAsync();

    if (storageFile == null)
    {
        return;
    }

    // Asynchronous call!
    textbox.Text = await FileIO.ReadTextAsync(storageFile);
}
```

Prior to await, calling asynchronous operations in C# always seemed to me to violate the imperative structure of the language. The await operator brings back that imperative structure and turns asynchronous calls into what appears to be a series of sequential normal method calls. Moreover, everything in those Click handlers now runs in the UI thread, so you don't have to worry about accessing user interface objects. But despite the ease of await, you'll probably want to keep in mind that a method in which await appears is actually chopped up into pieces behind the scenes.

There are some restrictions on the await operator. It cannot appear in the catch or finally clause of an exception handler. However, it can appear in the try clause, and this is how you'll trap errors that occur in the asynchronous method. There are also ways to cancel operations, and some asynchronous methods report progress as well. More details in the later chapter devoted to asynchronous operations.

The method in which the await operator appears must be flagged as async, but the async keyword doesn't do much of anything. In earlier versions of C#, await was not a keyword, so programmers could use the word for variable names or property names or whatever. Adding a new await keyword to C# 5.0 would break this code, but restricting await to methods flagged with async avoids that problem. The async modifier does not change the signature of the method—the method above is still a valid Click handler. But you can't use async (and hence await) with methods that serve as entry points, such as Main or class constructors.