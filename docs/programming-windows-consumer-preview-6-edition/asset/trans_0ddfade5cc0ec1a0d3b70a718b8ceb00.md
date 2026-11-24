

红。

项目：XamlCruncher | 文件：BlankPage.xaml.cs (节选)

```
public sealed partial class BlankPage : Page
{
    Brush textBlockBrush, textBoxBrush, errorBrush;

    public BlankPage()
    {
        // Set brushes
        textBlockBrush = Resources["ApplicationTextBrush"] as SolidColorBrush;
        textBoxBrush = Resources["TextBoxTextBrush"] as SolidColorBrush;
        errorBrush = new SolidColorBrush(Colors.Red);
    }

    void OnRefreshAppBarButtonClick(object sender, RoutedEventArgs args)
    {
        ParseText();
        this.BottomAppBar.IsOpen = false;
    }

    void OnEditBoxTextChanged(object sender, RoutedEventArgs e)
    {
        if (appSettings.AutoParsing)
            ParseText();
    }

    void ParseText()
    {
        object result = null;
        try
        {
            result = XamlReader.Load(editBox.Text);
        }
        catch (Exception exc)
        {
            SetErrorText(exc.Message);
            return;
        }
        if (result == null)
        {
            SetErrorText("Null result");
        }
        else if (!(result is UIElement))
        {
            SetErrorText("Result is " + result.GetType().Name);
        }
        else
        {
            resultContainer.Child = result as UIElement;
            SetOkText();
            return;
        }
    }

    void SetErrorText(string text)
    {
        SetStatusText(text, errorBrush, errorBrush);
    }

    void SetOkText()
    {
        SetStatusText("OK", textBlockBrush, textBoxBrush);
    }

    void SetStatusText(string text, Brush statusBrush, Brush editBrush)
    {
        statusText.Text = text;
        statusText.Foreground = statusBrush;
        editBox.Foreground = editBrush;
    }
}
```

一段 XAML 可能成功通过 XamlReader.Load 加载而没有错误，但随后会引发异常。这种情况尤其发生在涉及 XAML 动画时，因为动画直到可视化树加载后才启动。

唯一真正的解决方案是为 Application 对象定义的 UnhandledException 事件安装处理程序，这在 Loaded 处理程序的结尾处完成：

项目：XamlCruncher | 文件：BlankPage.xaml.cs (节选)

```
async void OnLoaded(object sender, RoutedEventArgs args)
{
    ...
    Application.Current.UnhandledException += (excSender, excArgs) =>
    {
        SetErrorText(excArgs.Message);
        excArgs.Handled = true;
    };
};
```

这样做的问题是，你需要确保程序不会出现其他不是由错误 XAML 导致的未处理异常。

另外，当 Visual Studio 在调试器中运行程序时，它希望捕获未处理的异常以便向你报告。使用“调试”菜单中的“异常”对话框，指定你希望 Visual Studio 拦截哪些异常，哪些应留给程序处理。

## XAML 文件的输入与输出

每当我涉及加载和保存文档的代码时，总觉得这会比实际情况更简单。基本问题如下。每当出现“新建”或“打开”命令时，你需要检查当前文档是否在未保存的情况下被修改。如果是这种情况，应显示一个消息框，询问用户是否要保存文件。选项是“保存”、“不保存”和“取消”。

最简单的回答是“取消”。程序不需要做任何进一步的操作。如果用户选择“不保存”选项，当前文档可以被放弃，而“新建”或“打开”命令可以继续执行。

如果用户回答“保存”，则需要在原文件名下保存现有文档。但如果文档不是从磁盘文件加载或之前未保存过，该文件名可能不存在。此时，需要显示“另存为”对话框。但用户也可以从该对话框中选择“取消”，那么“新建”或“打开”操作将结束。否则，现有文件将首先被保存。

首先，让我们看看涉及保存文档的方法。应用程序按钮有“保存”和“另存为”按钮，但如果文档没有文件名，“保存”按钮需要调用“另存为”对话框：

项目：XamlCruncher | 文件：BlankPage.xaml.cs (节选)

```
async void OnSaveAsAppBarButtonClick(object sender, RoutedEventArgs args)
{
    StorageFile storageFile = await GetFileFromSavePicker();

    if (storageFile == null)
        return;

    await SaveXamlToFile(storageFile);
}

async void OnSaveAppBarButtonClick(object sender, RoutedEventArgs args)
{
    Button button = sender as Button;
    button.IsEnabled = false;

    if (loadedStorageFile != null)
    {
        await SaveXamlToFile(loadedStorageFile);
    }
    else
    {
        StorageFile storageFile = await GetFileFromSavePicker();

        if (storageFile != null)
        {
            await SaveXamlToFile(storageFile);
        }
    }

    button.IsEnabled = true;
}

async Task<StorageFile> GetFileFromSavePicker()
{
    FileSavePicker picker = new FileSavePicker();
    picker.DefaultFileExtension = ".xaml";
    picker.FileTypeChoices.Add("XAML", new List<string> { ".xaml" });
    picker.SuggestedSaveFile = loadedStorageFile;
    return await picker.PickSaveFileAsync();
}

async Task SaveXamlToFile(StorageFile storageFile)
{
    loadedStorageFile = storageFile;
    string exception = null;

    try
    {
        await FileIO.WriteTextAsync(storageFile, editBox.Text);
    }
    catch (Exception exc)
    {
        exception = exc.Message;
    }

    if (exception != null)
    {
        string message = String.Format("Could not save file {0}: {1}",
            storageFile.Name, exception);
        MessageDialog msgdlg = new MessageDialog(message, "XAML Cruncher");
        await msgdlg.ShowAsync();
    }
    else
    {
        editBox.IsModified = false;
        filenameText.Text = storageFile.Path;
    }
}
```

对于“保存”按钮，处理程序会先禁用该按钮，并在完成后重新启用它。我担心在文件保存过程中按钮可能会被再次按下，如果在第一次保存未完成时处理程序尝试再次保存，甚至可能出现重入问题。对此问题如何发生的更多研究无疑是必要的。

在最后一个方法中，FileIO.WriteTextAsync 调用位于 try 块中。如果在保存文件时发生异常，程序希望使用 MessageDialog 通知用户。但像 ShowAsync 这样的异步方法不能在 catch 块中调用，因此异常仅被保存以供之后检查。

对于“添加”和“打开”操作，XamlCruncher 需要检查文件是否已被修改。如果是，必须显示一个消息框来通知用户并请求进一步指示。这发生在一个名为 CheckIfOkToTrashFile 的方法中。由于此方法同时适用于“添加”和“打开”按钮，我为此方法提供了一个名为 commandAction 的参数，类型为 Func<Task>，这是一个委托，表示一个无参数且返回 Task 的方法。打开事件的 Click 处理程序将 LoadFileFromOpenPicker 方法作为该参数传递，而“添加”按钮的处理程序使用前述的 SetFaultXamlFile。

项目：XamlCruncher | 文件：BlankPage.xaml.cs (节选)

```
async void OnAddAppBarButtonClick(object sender, RoutedEventArgs args)
{
    Button button = sender as Button;
    button.IsEnabled = false;
    await CheckIfOkToTrashFile(SetFaultXamlFile);
    button.IsEnabled = true;
    this.BottomAppBar.IsOpen = false;
}

async void OnOpenAppBarButtonClick(object sender, RoutedEventArgs args)
{
    Button button = sender as Button;
    button.IsEnabled = false;
    await CheckIfOkToTrashFile(LoadFileFromOpenPicker);
    button.IsEnabled = true;
    this.BottomAppBar.IsOpen = false;
}

async Task CheckIfOkToTrashFile(Func<Task> commandAction)
{
    if (!editBox.IsModified)
    {
        await commandAction();
        return;
    }

    string message =
        String.Format("Do you want to save changes to {0}?",
        loadedStorageFile == null ? "(untitled)" : loadedStorageFile.Name);

    MessageDialog msgdlg = new MessageDialog(message, "XAML Cruncher");
    msgdlg.Commands.Add(new UICommand("Save", null, "save"));
    msgdlg.Commands.Add(new UICommand("Don't Save", null, "dont"));
    msgdlg.Commands.Add(new UICommand("Cancel", null, "cancel"));
    msgdlg.DefaultCommandIndex = 0;
    msgdlg.CancelCommandIndex = 2;
    IUICommand command = await msgdlg.ShowAsync();

    if ((string)command.Id == "cancel")
    {
        return;
    }

    if ((string)command.Id == "dont")
    {
        await commandAction();
        return;
    }
}
```


