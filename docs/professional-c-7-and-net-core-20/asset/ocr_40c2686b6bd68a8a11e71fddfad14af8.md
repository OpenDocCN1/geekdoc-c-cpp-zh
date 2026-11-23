```
rootFrame.NavigationFailed += OnNavigationFailed;
if (e.PreviousExecutionState == ApplicationExecutionState.Terminated)
{
    //TODO: Load state from previously suspended application
}
Window.Current.Content = rootFrame;
if (rootFrame.Content == null)
{
    rootFrame.Navigate(typeof(MainPage), e.Arguments);
}
Window.Current.Activate();
}
```

> NOTE The source code has a TODO comment to load the state from the previously suspended application. How you can deal with suspension is explained in Chapter 36.

The Frame class keeps a stack of pages that have been visited. The GoBack method makes it possible to navigate back within this stack (if the CanGoBack property returns true), and the GoForward method enables you to go forward one page after a back navigation. The Frame class also offers several events for navigation, such as Navigating, Navigated, NavigationFailed, and NavigationStopped.

To see navigation in action, besides the MainPage, the SecondPage and ThirdPage pages are created to navigate between these pages. From the MainPage, you can navigate to the SecondPage, and from the SecondPage to the ThirdPage, by passing some data.

Because there's common functionality between these pages, the base class NavigationPage is created from which all these pages derive. The NavigationPage class derives from the base class Page and implements the interface INotifyPropertyChanged for user interface updates (code file PageNavigation/NavigationPage.cs):

```
public abstract class NavigationPage : Page, INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;

    protected virtual void OnPropertyChanged(
        [CallerMemberName] string propertyName = null)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }

    protected bool SetProperty<T>(ref T item, T value,
        [CallerMemberName] string propertyName = null)
    {
        if (EqualityComparer<T>.Default.Equals(item, value)) return false;
        item = value;
        OnPropertyChanged(propertyName);
        return true;
    }

    private string _navigationMode;
    public string NavigationMode
    {
        get => _navigationMode;
        set => SetProperty(ref _navigationMode, value);
    }

    // ...
}
```