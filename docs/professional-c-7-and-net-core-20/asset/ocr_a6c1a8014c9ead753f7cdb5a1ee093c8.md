```
<Button Content="Start Async with Config" Click="OnStartAsyncConfigureAwait"
            Margin="4" />
<Button Content="Start Async with Thread Switch"
            Click="OnStartAsyncWithThreadSwitch" Margin="4" />
<Button Content="Use IAsyncOperation" Click="OnAsyncOperation" Margin="4" />
<Button Content="Deadlock" Click="OnStartDeadlock" Margin="4" />
<TextBlock x:Name="Text1" Margin="4" />
</StackPanel>
```

> NOTE Programming UWP apps are covered in detail in Chapters 33 to 36.

In the OnStartAsync method, the thread ID of the UI thread is written to the TextBlock element. Next the asynchronous method Task.Delay, which does not block the UI thread, is invoked, and after this method completed the thread ID is written to the TextBlock again (code file AsyncWindowsApp/MainPage.xaml.cs):

```
private async void OnStartAsync(object sender, RoutedEventArgs e)
{
    text1.Text = $@"UI thread: {GetThreadId()}";
    await Task.Delay(1000);
    text1.Text += $@" after await: {GetThreadId()}";
}
```

For accessing the thread ID, you use the Environment class. With UWP apps, the Thread class is not available—at least not until build 15063:

```
private string GetThreadId() => $"Environment.CurrentManagedThreadId";
```

When you run the application, you can see similar output in the text element. Contrary to console applications, with UWP apps defining a synchronization context, after the await you can see the same thread as before. This allows direct access to UI elements:

```
UI thread: thread 3
after await: thread 3
```

# Configure Await

In case you don't need access to UI elements, you can configure await to not use the synchronization context. The following code snippet demonstrates the configuration and also shows why you shouldn't access UI elements from a background thread.

With the method OnStartAsyncConfigureAwait, after writing the ID of the UI thread to the text information, the local function AsyncFunction is invoked. In this local function, the starting thread is written before the asynchronous method Task.Delay is invoked. Using the task returned from this method, the ConfigureAwait is invoked. With this method, the task is configured by passing the continuation. CapturedContext argument set to false. With this configuration, you see that the thread after the await is different from the UI thread. Unfortunately, the result to the same UI thread is not okay. What you shouldn't do is shown in the try block: accessing UI elements from a background thread. The exception you get contains the HRESULT value as shown in the when clause. Just this exception is caught in the catch: the result is returned to the caller. With the caller, ConfigureAwait is invoked as well, but this time the continueOnCapturedContext is set to true. Here, both before and after the await, the method is running on the UI thread (code file AsyncWindowsApp/MainWindow.xaml.cs):

```
private async void OnStartAsyncConfigureAwait(object sender, RoutedEventArgs e)
{
    text1.Text = $@"UI thread: {GetThreadId()}";
```