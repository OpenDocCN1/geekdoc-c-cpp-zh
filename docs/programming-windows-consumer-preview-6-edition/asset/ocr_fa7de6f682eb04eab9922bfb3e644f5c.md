can become quite awkward and particularly messy to trace program flow or implement a simple return statement.

Another solution is desperately needed. Fortunately, it exists.

# Await and Async

The C# 5.0 keyword await allows us to work with asynchronous operations as if they were relatively normal method calls. The MetroPad2 program is the same as MetroPad1 except for the processing of the Open and Save As buttons on the application bar. Here's the Click handler for the Save As button:

```
Project: MetroPad2 — File: BlankPage.xaml.cs (excerpt)

async void OnSaveAsAppBarButtonClick(object sender, RoutedEventArgs args)
{
    FileSavePicker picker = new FileSavePicker();
    picker.DefaultFileExtension = ".txt";
    picker.FileTypeChoices.Add("Text", new List<string> { ".txt" });

    // Asynchronous call!
    StorageFile storageFile = await picker.PickSaveFileAsync();

    if (storageFile == null)
        return;

    // Asynchronous call!
    await FileIO.WriteTextAsync(storageFile, textbox.Text);
}
```

Notice the two occurrences of await preceded with comments. PickSaveFileAsync actually returns an IAsyncOperation on which you must normally set a Completed handler and then call GetResults in the Completed callback to get a StorageFile object. The await operator seems to bypass all the messy stuff and simply return the StorageFile directly. And that's exactly what it does, except not quite right away.

It looks like magic, but much of the messy implementation details are now hidden. The C# compiler generates the callback and the GetResults call. But what the await operator also does is turn the method in which it's used into a state machine. The OnSaveAsAppBarButtonClick method begins executing normally, until PickSaveFileAsync is called and the first await appears.

Despite its name, that await does not wait until the operation completes. Instead, the Click handler is exited at that point. Control returns back to Windows. Other code on the program's user interface thread can then run, as can the file-picker itself. When the file-picker is dismissed, and a result is ready, and the UI thread is ready to run some code, execution of the Click handler continues with the assignment to the storageFile variable and then continues until the next await operator. And so forth with as many await operators as you like until the method completes.

The last line in this Click handler calls the static FileIO.WriteTextAsync method. Strictly speaking, the await operator is not needed here because the conclusion of the Click handler doesn't need to wait for this