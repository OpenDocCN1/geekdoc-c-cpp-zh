```
Frame.Navigate(Pages[pageName]);
            return Task.CompletedTask;
        }
    }
```

The only functionality the UWPInitializeNavigationService offers is to initialize it with a Frame and a dictionary of pages, and to retrieve this information (code file BooksApp/Services/UWPInitializeNavigationService.cs):

```
public class UWPInitializeNavigationService
{
    public void Initialize(Frame frame, Dictionary<string, Type> pages)
    {
        Frame = frame ?? throw new ArgumentNullException(nameof(frame));
        Pages = pages ?? throw new ArgumentNullException(nameof(pages));
    }

    public Frame Frame { get; private set; }
    public Dictionary<string, Type> Pages { get; private set; }
}
```

The UWPInitializeNavigationService can now be initialized on a place where the Frame is available. With the UWP sample application, this is in the MainPage. Within the NavigationView control specified earlier, the Frame with the name ContentFrame is specified. Now it would be possible to define the initialization within the code-behind file of the MainPage, or in a UWP-specific MainPageViewModel. For the sample application, the second option was chosen.

In the following code-snippet, the MainPageViewModel keeps a list of pages for the navigation and initializes the navigation service when the SetNavigationFrame is invoked (code file BooksApp/ViewModels/MainPageViewModel.cs):

```
public class MainPageViewModel : ViewModelBase
{
    private Dictionary<string, Type> _pages = new Dictionary<string, Type>()
    {
        [PageNames.BooksPage] = typeof(BooksPage),
        [PageNames.BookDetailPage] = typeof(BookDetailPage)
    };

    private readonly INavigationService _navigationService;
    private readonly UWPInitializeNavigationService _initializeNavigationService;
    public MainPageViewModel(INavigationService navigationService,
        UWPInitializeNavigationService initializeNavigationService)
    {
        _navigationService = navigationService;
        _initializeNavigationService = initializeNavigationService;
    }

    public void SetNavigationFrame(Frame frame) =>
        _initializeNavigationService.Initialize(frame, _pages);

    //... 
}
```

With this view model in place, all that needs to be in the code-behind file of the MainPage is the ViewModel property and the passing of the ContentFrame to the navigation service via invocation of the method SetNavigationFrame (code file BooksApp/MainPage.xaml.cs):

```
public sealed partial class MainPage : Page
{
    public MainPage()
    {
        this.InitializeComponent();
        ViewModel =
```