# NAVIGATION

The root page of the app includes the TabbedPage, and this itself includes the NavigationPage. The NavigationPage defines the Navigation property that returns an object that initializes the INavigation interface. With this, you can use the method PushAsync to navigate to another page, and the method PopAsync to go back.

With the .NET Standard Library “Framework,” the INavigationService was defined with these methods:

```
public interface INavigationService
{
    Task NavigateToAsync(string page);
    Task GoBackAsync();
    string CurrentPage { get; }
}
```

Now a specific implementation for Xamarin.Forms is needed. This initialization uses the INavigation interface for the navigation (code file BooksApp/Services/XamarinNavigationService.cs):

```
public class XamarinNavigationService : INavigationService
{
    private Dictionary<string, Func<Page>> _pages =
        new Dictionary<string, Func<Page>>
        {
            [PageNames.BookDetailPage] = () => new BookDetailPage()
        };

    private INavigation _navigation;

    private INavigation Navigation
    {
        get => _navigation ?? (_navigation = _initializeNavigation.Navigation);
    }

    public string CurrentPage => throw new NotImplementedException();

    private readonly XamarinInitializeNavigationService _initializeNavigation;

    public XamarinNavigationService(
        XamarinInitializeNavigationService initializeNavigation)
    {
        _initializeNavigation = initializeNavigation;
    }

    public Task GoBackAsync() => Navigation.PopAsync();

    public Task NavigateToAsync(string pageName) =>
        Navigation.PushAsync(_pages[pageName]());
}
```

Now you need XamarinInitializeNavigationService for the initialization. This class just defines the SetNavigation method and the Navigation property that’s used by the XamarinNavigationService class (code file BooksApp/Services/XamarinInitializeNavigationService.cs):

```
public class XamarinInitializeNavigationService
{
    public void SetNavigation(INavigation navigation) =>
        _navigation = navigation;

    private INavigation _navigation;

    private INavigation Navigation => _navigation ??
        throw new ArgumentException("Navigation not initialized!");
}
```