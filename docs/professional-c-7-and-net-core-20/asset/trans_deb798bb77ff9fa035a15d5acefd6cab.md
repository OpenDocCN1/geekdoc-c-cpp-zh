

要将命令映射到方法，RelayCommand 类在 Framework 库中定义。

RelayCommand 定义了两个构造函数，其中一个委托用于传递应通过命令调用的方法，另一个委托定义命令是否可用（代码文件 Framework/RelayCommand.cs）：

```csharp
public class RelayCommand : ICommand
{
    private readonly Action _execute;
    private readonly Func<bool> _canExecute;

    public RelayCommand(Action execute, Func<bool> canExecute)
    {
        _execute = execute ?? throw new ArgumentNullException(nameof(execute));
        _canExecute = canExecute;
    }

    public RelayCommand(Action execute)
        : this(execute, null)
    { }

    public event EventHandler CanExecuteChanged;

    public bool CanExecute(object parameter) => _canExecute?.Invoke() ?? true;

    public void Execute(object parameter) => _execute();
}
```

EditableItemViewModel 的构造函数创建新的 RelayCommand 对象，并在执行命令时分配先前显示的方法 BeginEdit、CancelEdit 和 EndEdit。所有这些命令还通过使用 IsReadMode 和 IsEditMode 属性来指定检查命令是否可用。当 IsEditMode 属性更改时，会触发命令的 CanExecuteChanged 事件以相应地更新命令（代码文件 Framework/ViewModels/EditableItemViewModel.cs）：

```csharp
public abstract class EditableItemViewModel<TItem> : ItemViewModel<TItem>,
    IEditableObject
    where TItem : class
{
    private readonly IItemsService<TItem> _itemsService;

    public EditableItemViewModel(IItemsService<TItem> itemsService)
    {
        _itemsService = itemsService;
        Item = _itemsService.SelectedItem;

        EditCommand = new RelayCommand(BeginEdit, () => IsReadMode);
        CancelCommand = new RelayCommand(CancelEdit, () => IsEditMode);
        SaveCommand = new RelayCommand(EndEdit, () => IsEditMode);
    }

    public RelayCommand EditCommand { get; }
    public RelayCommand CancelCommand { get; }
    public RelayCommand SaveCommand { get; }

    //...

    public bool IsEditMode
    {
        get => _isEditMode;
        set
        {
            if (Set(ref _isEditMode, value))
            {
                OnPropertyChanged(nameof(IsEditMode));
                CancelCommand.OnCanExecuteChanged();
                SaveCommand.OnCanExecuteChanged();
                EditCommand.OnCanExecuteChanged();
            }
        }
    }
    // ...
}
```

从 XAML 代码中，命令绑定到按钮的 Command 属性。在创建视图时会更详细地讨论此问题（代码文件 BookApp/Views/BookDetailUserControl.xaml）：

```xaml
<AppBarButton Content="Edit" Icon="Edit"
    Command="{x:Bind ViewModel.EditCommand, Mode=OneTime}" />
<AppBarButton Content="Save" Icon="Save"
    Command="{x:Bind ViewModel.SaveCommand, Mode=OneTime}" />
<AppBarButton Content="Cancel" Icon="Cancel"
    Command="{x:Bind ViewModel.CancelCommand, Mode=OneTime}" />
```

## 服务、视图模型和依赖注入

视图模型和服务进行注入，并且需要创建视图模型。为此，可以使用依赖注入容器。示例应用程序使用 Microsoft.Extensions.DependencyInjection。容器在 ApplicationServices 类中配置。该类使用单例模式实现。在构造函数中配置 DI 容器。ServiceProvider 属性返回容器，可从中检索服务（代码文件 BooksApp/App.xaml.cs）：

```csharp
public class ApplicationServices
{
    private ApplicationServices()
    {
        var services = new ServiceCollection();
        services.AddSingleton<IBooksRepository, BooksSampleRepository>();
        services.AddSingleton<ItemsViewModel, BooksService>();
        services.AddTransient<BooksViewModel>();
        services.AddTransient<BookDetailViewModel>();
        services.AddTransient<MainPageViewModel>();
        services.AddSingleton<MessageService, UWPMessageService>();
        services.AddSingleton<INavigationService, UWPNavigationService>();
        services.AddSingleton<UWPInitializeNavigationService>();
        services.AddLogging(builder =>
        #if DEBUG
        builder.AddDebug());
        #endif
        });
        ServiceProvider = services.BuildServiceProvider();
    }
    private static ApplicationServices _instance;
    private static object _instanceLock = new object();
    private static ApplicationServices GetInstance()
    {
        lock (_instanceLock)
        {
            return _instance ?? (_instance = new ApplicationServices());
        }
    }

    public static ApplicationServices Instance => _instance ?? GetInstance();

    public IServiceProvider ServiceProvider { get; }
}
```

现在需要将视图模型与视图关联，这是在 BooksPage 中通过访问 App 类的 AppServices 属性并调用 DI 容器的 GetService 方法来完成的。然后容器使用视图模型类构造函数中定义的所需服务实例化视图模型类。BooksPage 包含一个用于图书详细信息的用户控件，该控件需要不同的视图模型。通过设置 BookDetailUC 用户控件的 ViewModel 属性来分配此视图模型（代码文件 BooksApp/Views/BooksPage.xaml.cs）：

```csharp
public sealed partial class BooksPage : Page
{
    public BooksPage()
    {
        this.InitializeComponent();
        ViewModel.UseNavigation = false;
        BookDetailUC.ViewModel =
            ApplicationServices.Instance.ServiceProvider
            .GetService<BookDetailViewModel>();
    }

    public BooksViewModel ViewModel { get; } =
        (Application.Current as App).AppServices
        .GetService<BooksViewModel>();
}
```

对于 BookDetailPage，与视图模型的关联也是类似的（代码文件 BooksApp/Views/BookDetailPage.xaml.cs）：

```csharp
public sealed partial class BookDetailPage : Page
{
    public BookDetailPage()
    {
        this.InitializeComponent();
        ViewModel.UseNavigation = true; // if the Page is used, enable navigation
    }

    public BookDetailViewModel ViewModel { get; } =
        ApplicationServices.Instance.ServiceProvider
        .GetService<BookDetailViewModel>();
}
```

## 视图

现在您已了解如何创建视图模型以及如何将视图连接到视图模型，是时候深入了解视图了。

应用程序的主视图由 MainPage 定义。此页面使用 NavigationView 控件，该控件是 Windows 10 更新 16299（秋季创意者更新）中新增的。通常，如果仅用于导航的项目列表较小，则不应使用此 UI 控件。但是，示例应用程序使用该控件，因为假设应用程序将增长到超过八个项目。

NavigationView 控件将 SelectionChanged 事件分配给 MainPage 视图模型的 OnNavigationSelectionChanged 方法。此视图模型与其他视图模型非常不同，将在“页面间导航”部分中稍后讨论。定义了一个 NavigationViewItem 以导航到 BooksPage（代码文件 BooksApp/MainPage.xaml）：

```xaml
<NavigationView Background="{ThemeResource ApplicationPageBackgroundThemeBrush}"
    SelectionChanged="{x:Bind ViewModel.OnNavigationSelectionChanged,
        Mode=OneWay}">
    <NavigationView.MenuItems>
        <NavigationViewItem Content="Books" Tag="books">
            <NavigationViewItem.Icon>
                <FontIcon FontFamily="Segoe MDL2 Assets" Glyph="&#xE8FD;" />
            </NavigationViewItem.Icon>
        </NavigationViewItem>
    </NavigationView.MenuItems>
    <Frame x:Name="ContentFrame" Margin="24">
        <Frame.ContentTransitions>
            <TransitionCollection>
                <NavigationThemeTransition/>
            </TransitionCollection>
        </Frame.ContentTransitions>
    </Frame>
</NavigationView>
```

> 注意 NavigationView 控件在第 33 章中讨论。

图 34-8 显示了运行中的应用程序的 NavigationView，其中包含导航到 BooksPage 的导航项。

![](img/f39ef1cbdb002552be11a83e02969baf_1248_0.png)

### 图 34-8

BooksPage 包含一个 ListView，并将 ItemsSource 绑定到 BooksViewModel 的 ItemsViewModel 属性。通常，您会将其绑定到 BooksViewModel 的 Items 属性。但是，单个列表项的显示不仅用于显示 Book 对象的值，还包含绑定到命令的按钮。要实现此类功能，为列表项使用另一个视图模型。如何实现此功能将在“列表项中使用操作”部分中讨论（代码文件 BooksApp/Views/BooksPage.xaml）：

```xaml
<StackPanel Orientation="Horizontal" Grid.Row="1">
    <AppBarButton Icon="Refresh" IsCompact="True"
        Command="{x:Bind ViewModel.RefreshCommand}" />
    <AppBarButton Icon="Add" IsCompact="True"
        Command="{x:Bind ViewModel.AddCommand}"
        Label="Add Book" />
</StackPanel>

