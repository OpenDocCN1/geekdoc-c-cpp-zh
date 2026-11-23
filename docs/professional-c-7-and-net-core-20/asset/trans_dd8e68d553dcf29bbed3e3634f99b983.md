

```
Frame.Navigate(Pages[pageName]);
            return Task.CompletedTask;
        }
    }
```

UWPInitializeNavigationService 唯一提供的功能是使用 Frame 和页面字典对其进行初始化，并检索此信息（代码文件 BooksApp/Services/UWPInitializeNavigationService.cs）：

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

现在可以在可用 Frame 的位置初始化 UWPInitializeNavigationService。在 UWP 示例应用程序中，此位置是 MainPage。在先前指定的 NavigationView 控件中，指定了名为 ContentFrame 的 Frame。现在可以在 MainPage 的代码隐藏文件中，或在 UWP 特定的 MainPageViewModel 中定义初始化。对于示例应用程序，选择了第二种方案。

在以下代码片段中，MainPageViewModel 保存用于导航的页面列表，并在调用 SetNavigationFrame 时初始化导航服务（代码文件 BooksApp/ViewModels/MainPageViewModel.cs）：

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

有了这个视图模型后，MainPage 的代码隐藏文件中只需要包含 ViewModel 属性，并通过调用 SetNavigationFrame 方法将 ContentFrame 传递给导航服务（代码文件 BooksApp/MainPage.xaml.cs）：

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

首次导航到 BooksPage 发生在 MainPageViewModel 中。方法 OnNavigationSelectionChanged 是 NavigationView 控件的 NavigationSelectionChanged 事件的处理程序。当 Tag 设置为 books 时，使用 INavigationService 导航到 BooksPage（代码文件 BooksViewModels/MainPageViewModel.cs）：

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

从 BooksPage 的后续导航直接从共享视图模型中完成。当列表项被选中时，从 BooksPage 到 BooksDetailPage 的导航就会发生，从而触发 PropertyChanged 事件。只有当属性 UseNavigation 设置为 true 时，才会执行导航。如前所述，在 UWP 中，当 UI 足够大时，此处不需要导航，因为详细信息会与列表并排显示（代码文件 BooksLib/ViewModels/BooksViewModel.cs）：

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

为了使用户界面足够小以需要页面之间的导航，下一节将介绍自适应用户界面。

## 自适应用户界面

根据屏幕上的可用空间大小，用户控件应与列表控件并排显示，或在单独的页面中显示。为了实现此功能，在 BooksPage 中使用的 BookDetailUserControl 的 Visibility 属性默认设置为 Collapsed（代码文件 BooksApp/Views/BooksPage.xaml）：

```
<views:BookDetailUserControl x:Name="BookDetailUC" Visibility="Collapsed"
Grid.Column="1" Grid.Row="1" Grid.RowSpan="2" />
```

现在可以使用 AdaptiveTrigger 使控件在窗口宽度大于 1023 时可见。当 AdaptiveTrigger 触发时，Setter 将用户控件的 Visibility 属性设置为 Visible（代码文件 BooksApp/Views/BooksPage.xaml）：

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

运行应用程序时，可以看到显示用户控件的 BooksPage（参见图 34-11）。图 34-12 显示了用户控件隐藏的较小状态。在此状态下，NavigationView 也会触发以形成更小的视图。将应用程序进一步缩小到 NarrowState（参见图 34-13），再次使用 AdaptiveTrigger 配合 NavigationView 仅显示汉堡按钮。只有在单击汉堡按钮时，才会显示 NavigationView 的窗格。

![](img/f39ef1cbdb002552be11a83e02969baf_1256_0.png)

## 图 34-11

![](img/f39ef1cbdb002552be11a83e02969baf_1256_1.png)

## 图 34-12

![](img/f39ef1cbdb002552be11a83e02969baf_1257_0.png)

## 图 34-13

> > 注意 有关自适应触发器的更多信息，请阅读第 33 章。

> > 注意 缺少的是更改视图模型的 UseNavigation 属性以使用或不使用导航。一种方法是直接或通过服务设置视图模型的属性。另一种方法是使用事件聚合，这将在本章后面的“使用事件进行消息传递”部分中演示。

## 显示进度信息

在许多应用程序和许多视图模型中，显示进度信息都是必要的。因此，在示例应用程序中，显示进度已在 ViewModelBase 类中实现。

在视图模型中显示进度信息可以是类似于布尔 ShowProgress 属性的简单内容。对于可以启动多个并行操作的更复杂场景，创建带有计数器的实现可能很有用。调用 SetInProgress 方法后，为了不忘记再次递减计数，StartInProgress 方法返回一个 IDisposable，它在 Dispose 时会自动递减（代码文件 Framework/ViewModelBase/ViewModelBase.cs）：

```
public abstract class ViewModelBase : BindableBase
{
    private class StateSetter : IDisposable
```

