```
string s = await AsyncFunction().ConfigureAwait(
    continueOnCapturedContext: true);

// after await, with continueOnCapturedContext true we are back in the UI thread
text1.Text += $"\n{s}\nafter await: {GetThreadId()}";

async Task<string> AsyncFunction()
{
    string result = $"async function: {GetThreadId()}\n";
    await Task.Delay(1000).ConfigureAwait(continueOnCapturedContext: false);
    result += $"\nafter await: {GetThreadId()}";

    try
    {
        text1.Text = "this is a call from the wrong thread";
        return "not reached";
    }
    catch (Exception ex) when (ex.HResult == -2147417842)
    {
        return result;
        // we know it's the wrong thread
        // Don't access UI elements from the previous try block
    }
}
```

> NOTE Exception handling and filtering is explained in Chapter 14.

When you run the application, you can see output similar to the following. In the async local function after the await, a different thread is used. The text “not reached” is never written, because the exception is thrown:

```
UI thread: thread 3
async function: thread 3
async function after await: thread 6
after await: thread 3
```

> WARNING In later UWP chapters in this book, data binding is used instead of directly accessing properties of UI elements. However, with UWP you also can’t write properties that are bound to UI elements from a non UI-thread.

# Switch to the UI Thread

In some scenarios, there’s no effortless way around using a background thread and accessing UI elements. Here, you can switch to the UI thread with the CoreDispatcher object that is returned from the Dispatcher property. The Dispatcher property is defined in the DependencyObject class. DependencyObject is a base class of UI elements. Invoking the RunAsync method of the CoreDispatcher object runs the passed lambda expression again in a UI thread (code file AsyncWindowsApp/MainWindow.xaml.cs):

```
private async void OnStartAsyncWithThreadSwitch(object sender, RoutedEventArgs e)
{
    text1.Text = $"UI thread: {GetThreadId()}";
    string s = await AsyncFunction();
```