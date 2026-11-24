```
{
    resultContainer.Child = result as UIElement;
    SetOkText();
    return;
}
```

```
void SetErrorText(string text)
{
    SetStatusText(text, errorBrush, errorBrush);
}
```

```
void SetOkText()
{
    SetStatusText("OK", textBlockBrush, textBoxBrush);
}
```

```
void SetStatusText(string text, Brush statusBrush, Brush editBrush)
{
    statusText.Text = text;
    statusText.Foreground = statusBrush;
    editBox.Foreground = editBrush;
}
```

It could be that a chunk of XAML successfully passes XamlReader.Load with no errors but then raises an exception later on. This can happen particularly when XAML animations are involved because the animation doesn't start up until the visual tree is loaded.

The only real solution is to install a handler for the UnhandledException event defined by the Application object, and that's done in the conclusion of the Loaded handler:

```
Project: XamarinCrunch  File: BlankPage.xaml.cs (exception)
async void OnLoaded(object sender, RoutedEventArgs args)
{
    ...
    Application.Current.UnhandledException += (excSender, excArgs) =>
    {
        SetErrorText(excArgs.Message);
        excArgs.Handled = true;
    };
}
```

The problem with something like this is that you want to make sure that the program isn't going to have some other kind of unhandled exception that isn't a result of some errant XAML.

Also, when Visual Studio is running a program in its debugger, it wants to snag the unhandled exceptions so that it can report them to you. Use the Exceptions dialog from the Debug menu to indicate which exceptions you want Visual Studio to intercept and which should be left to the program.