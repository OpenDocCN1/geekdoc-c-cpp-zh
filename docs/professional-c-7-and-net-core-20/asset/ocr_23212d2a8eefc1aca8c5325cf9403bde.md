launched and there's no current Frame, a new Frame is created. Frames can be used for navigation between pages. Pages contain the UI controls, and frames offer navigation between pages. After the frame is instantiated, navigation happens by invoking the Navigate method to the MainPage (code file HelloWindows/App.xaml.cs):

```
protected override void OnLaunched(LaunchActivatedEventArgs e)
{
    Frame rootFrame = Window.Current.Content as Frame;

    if (rootFrame == null)
    {
        rootFrame = new Frame();
        rootFrame.NavigationFailed += OnNavigationFailed;

        if (e.PreviousExecutionState == ApplicationExecutionState.Terminated)
        {
            //TODO: Load state from previously suspended application
        }

        Window.Current.Content = rootFrame;
    }

    if (e.PrelaunchActivated == false)
    {
        if (rootFrame.Content == null)
        {
            rootFrame.Navigate(typeof(MainPage), e.Arguments);
            Window.Current.Activate();
        }
    }
}
```

# Main Page

Let's add a Button with a message to the MainPage. The user interface is defined using XAML (eXtensible Application Markup Language), a language that extends XML with some functionality. With the Button control, the Content is set to show a simple string, the Click event is assigned to the OnButtonClicked event handler, and the properties HorizontalAlignment, VerticalAlignment, and Margin are used to let the button take the complete space of the grid except for a margin outside the button (code file HelloWindows/MainPage.xaml):

```
<Grid Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
<Button
    Content="Hello, Windows!"
    Click="OnButtonClicked"
    HorizontalAlignment="Stretch"
    VerticalAlignment="Stretch"
    Margin="20" />
</Grid>
```

In the code-behind file, a MessageDialog is shown with the OnButtonClicked event handler. To not block the user interface, the ShowAsync method is only available as an asynchronous method.

```
private async void OnButtonClicked(object sender, RoutedEventArgs e)
{
    await new MessageDialog("Hello, Windows!").ShowAsync();
}
```

When you build, deploy, and run the application, the user interface looks as shown in Figure 33-5. Windows apps not only need to be built before running but they also need to be deployed. Deployment is