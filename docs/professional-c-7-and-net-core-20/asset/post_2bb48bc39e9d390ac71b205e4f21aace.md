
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
            (Application.Current as App).AppServices.GetService<MainPageViewModel>();
        ViewModel.SetNavigationFrame(ContentFrame);
    }

    public MainPageViewModel ViewModel { get; }
}
```

The first navigation to the BooksPage happens in the MainPageViewModel. The method OnNavigationSelectionChanged is the handler for the NavigationSelectionChanged event of the NavigationView control. With the Tag set to books, navigation to the BooksPage is done using the INavigationService (code file BooksViewModels/MainPageViewModel.cs):

```
public class MainPageViewModel : ViewModelBase
{
    //...

    public void OnNavigationSelectionChanged(NavigationView sender,
        NavigationViewSelectionChangedEventArgs e)
    {
        if (e.SelectedItem is NavigationViewItem navigationItem)
        {
            switch (navigationItem.Tag)
            {
                case "books":
                    navigationService.NavigateToAsync(PageNames.BooksPage);
                    break;
                default:
                    break;
            }
        }
    }
}
```

Following on navigation from the BooksPage is directly done from a shared view model. The navigation from the BooksPage to the BooksDetailPage happens when a list item is selected, and thus the PropertyChanged event fires. Navigation is also only done when the property UseNavigation is set to true. As previously mentioned, with UWP when the UI is large enough, navigation is not needed at this place because the detail information is then shown side by side with the list (code file BooksLib/ViewModels/BooksViewModel.cs):

```
public class BooksViewModel : MasterDetailViewModel<BookItemViewModel, Book>
{
    private readonly IItemsService<Book> _booksService;
    private readonly INavigationService _navigationService;

    public BooksViewModel(IItemsService<Book> booksService,
        INavigationService navigationService) : base(booksService)
    {
        _booksService = booksService ??
            throw new ArgumentNullException(nameof(booksService));
        _navigationService = navigationService ??
            throw new ArgumentNullException(nameof(navigationService));

        PropertyChanged += async (sender, e) =>
        {
            if (UseNavigation && e.PropertyName == nameof(SelectedItem) &&
                _navigationService.CurrentPage == PageNames.BooksPage)
            {
                await _navigationService.NavigateToAsync(PageNames.BookDetailPage);
            }
        };
    }

    public bool UseNavigation { get; set; }
}
```

For making the user interface small enough to require navigation between pages, the next section explains adaptive user interfaces.

## Adaptive User Interfaces

Depending on the available size on the screen, either a user control should show up side by side to the list control or within a separate page. To make this possible, with the BookDetailUserControl used within the BooksPage, the Visibility property is by default set to Collapsed (code file BooksApp/Views/BooksPage.xaml):

```
<views:BookDetailUserControl x:Name="BookDetailUC" Visibility="Collapsed"
Grid.Column="1" Grid.Row="1" Grid.RowSpan="2" />
```

Now an AdaptiveTrigger can be used to make the control visible with a window width larger than 1023. When the AdaptiveTrigger triggers, the Setter sets the Visibility property of the user control to Visible (code file BooksApp/Views/BooksPage.xaml):

```
<Grid>
    <--- ... --->
    <views:BookDetailUserControl x:Name="BookDetailUC" Visibility="Collapsed"
        Grid.Column="1" Grid.Row="1" Grid.RowSpan="2" />
    <VisualStateManager.VisualStateGroups>
        <VisualStateGroup x:Name="WindowStates">
            <VisualState x:Name="WideState">
                <VisualState.StateTriggers>
                    <AdaptiveTrigger MinWindowWidth="1024"/>
                </VisualState.StateTriggers>
                <VisualState.Setters>
                    <Setter Target="BookDetailUC.Visibility" Value="Visible" />
                </VisualState.Setters>
            </VisualState>
            <VisualState x:Name="MediumState">
                <VisualState.StateTriggers>
                    <AdaptiveTrigger MinWindowWidth="720"/>
                </VisualState.StateTriggers>
            </VisualState>
            <--- ... --->
        </VisualStateGroup>
    </VisualStateManager.VisualStateGroups>
</Grid>
```

When you run the app, you can see the BooksPage with the user control visible (see Figure 34-11). Figure 34-12 shows the smaller state where the user control is hidden. Here, the NavigationView also triggers to make a smaller view. Making the app even smaller to the NarrowState (see Figure 34-13), an AdaptiveTrigger with the NavigationView again to only show the hamburger button. The pane of the NavigationView is then only shown when the hamburger button is clicked.

![](img/f39ef1cbdb002552be11a83e02969baf_1256_0.png)

## FIGURE 34-11

![](img/f39ef1cbdb002552be11a83e02969baf_1256_1.png)

## FIGURE 34-12

![](img/f39ef1cbdb002552be11a83e02969baf_1257_0.png)

## FIGURE 34-13

> > NOTE For more information on adaptive triggers read Chapter 33.

> > NOTE What's missing is to change the UseNavigation property of the view model to use or not use navigation. One way is to set the property of the view model directly or via a service. Another way is by using an event aggregation, which is demonstrated later in this chapter in the section “Messaging Using Events.”

## Showing Progress Information

Showing progress information is necessary in many apps, and in many view models. That’s why with the sample app, showing progress has been implemented in the ViewModelBase class.

Showing progress information in the view model can be something simple like a Boolean ShowProgress property. For a more complex scenario where multiple parallel actions can be started, it can be useful to create an implementation with a counter. After invoking the SetInProgress method, to not forget to decrement the count again, the StartInProgress method returns an IDisposable that automatically decrements on Dispose (code file Framework/ViewModelBase/ViewModelBase.cs):

```
public abstract class ViewModelBase : BindableBase
{
    private class StateSetter : IDisposable
```
