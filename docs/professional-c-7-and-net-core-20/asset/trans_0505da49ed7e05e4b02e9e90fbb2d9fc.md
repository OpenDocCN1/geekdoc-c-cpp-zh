

```csharp
{
    private Action _end;
    public StateSetter(Action start, Action end)
    {
        start?.Invoke();
        _end = end;
    }
    public void Dispose() => _end?.Invoke();
}

private int _inProgressCounter = 0;
protected void SetInProgress(bool set = true)
{
    if (set)
    {
        Interlocked.Increment(ref _inProgressCounter);
        OnPropertyChanged(nameof(InProgress));
    }
    else
    {
        Interlocked.Decrement(ref _inProgressCounter);
        OnPropertyChanged(nameof(InProgress));
    }
}

public IDisposable StartInProgress() =>
    new StateSetter(() => SetInProgress(), () => SetInProgress(false));

public bool InProgress => _inProgressCounter != 0;
// ...
```

对于可能耗时较长的每个操作，例如发生保存的 EndEdit 方法，都会调用 StartInProgress 方法，并将该方法的返回值传递给 using 语句。因此，在 using 语句结束时，会调用 Dispose 方法再次递减进度计数（代码文件 Framework/ViewModels/EditableViewModel.cs）：

```csharp
public async virtual void EndEdit()
{
    using (StartInProgress())
    {
        await OnSaveAsync();
        EditItem = default(TItem);
        IsInEditMode = false;
        await RefreshAsync();
        await OnEndEditAsync();
    }
}
```

现在，你可以使用一个 ProgressBar，将其 Visibility 属性绑定到视图模型的 InProgress 属性，进度条将自动显示（代码文件 BooksApp/Views/BooksPage.xaml）：

```xaml
<ProgressBar Margin="10" HorizontalAlignment="Stretch"
    Visibility="{x:Bind ViewModel.InProgress, Mode=OneWay}"
    IsIndeterminate="True" Grid.ColumnSpan="2" />
```

## 在列表项中使用操作

使用现代用户界面时，显示列表时，列表项还会提供一些额外信息，或允许在鼠标悬停在项上时执行某些操作。例如，Microsoft 的邮件程序允许用户在不先选择电子邮件的情况下对其进行标记/删除/存档。这是如何实现的？

与其将 Book 项直接绑定到列表，不如绑定 BookItemViewModel 对象。使用 BookItemViewModel 项，除了书籍信息外，还可以定义命令。

在示例代码中，BookItemViewModel 是一个包装 Book 对象的视图模型。与其他视图模型不同，它不会通过 DI 容器创建，因此可以在构造函数中拥有一个书籍对象。书籍实例被分配给 ItemViewModel 基类的 Item 属性。除了基类之外，BookItemViewModel 还定义了 DeleteBookCommand 和 OnDeleteBook 方法，该方法调用 ItemsService 的 DeleteAsync 方法（代码文件 BooksLib/ViewModels/BookItemViewModel.cs）：

```csharp
public class BookItemViewModel : ItemViewModel<Book>
{
    private readonly ItemsService<Book> _booksService;

    public BookItemViewModel(Book book, ItemsService<Book> booksService)
    {
        Item = book;
        _booksService = booksService;
        DeleteBookCommand = new RelayCommand(OnDeleteBook);
    }

    public RelayCommand DeleteBookCommand { get; set; }

    private async void OnDeleteBook()
    {
        await _booksService.DeleteAsync(Item);
    }
}
```

当 BookItemViewModel 不通过 DI 容器创建时，它是如何创建的？MasterDetailViewModel 不仅定义了可以绑定到列表控件的 Items 属性，还定义了 ItemsViewModels 属性。该属性只是获取项，并使用抽象方法 ToViewModel 将它们转换为 TItemViewModel（代码文件 Framework/ViewModels/MasterDetailViewModel.cs）：

```csharp
public abstract class MasterDetailViewModel<TItemViewModel, TItem> :
    ViewModelBase
{
    // ...
    public ObservableCollection<TItem> Items => _itemsService.Items;

    protected abstract TItemViewModel ToViewModel(TItem item);

    public virtual IEnumerable<TItemViewModel> ItemsViewModels =>
    // ... Select(item => ToViewModel(item));
}
```

派生类 BooksViewModel 只需重写 ToViewModel 方法即可将 Book 对象转换为 BookItemViewModel 对象。你只需创建 BookItemViewModel 对象，传入 Book 和所需的服务即可（代码文件 BooksLib/ViewModels/BooksViewModel.cs）：

```csharp
protected override BookItemViewModel ToViewModel(Book item) =>
    new BookItemViewModel(item, _booksService);
```

现在，视图模型类型可以绑定到 ListView。定义了一个用户控件来与列表项一起显示。如何仅在鼠标悬停在项上时显示按钮？你在自适应用户界面中已经使用过的一种技术是：一个元素（在此例中为网格控件）的可见性设置为折叠。现在你可以定义名为 HoverButtonsShown 和 HoverButtonsHidden 的自定义可视状态元素。在 HoverButtonsShown 状态下，Grid 的 Visibility 设置为 Visible（代码文件 BooksApp/Views/BookItemUserControl.xaml）：

```xaml
<Grid>
    <VisualStateManager.VisualStateGroups>
        <VisualStateGroup x:Name="HoveringStates">
            <VisualState x:Name="HoverButtonsShown">
                <Storyboard>
                    <Setter Target="HoverArea.Visibility" Value="Visible" />
                </Storyboard>
            </VisualState>
            <VisualState x:Name="HoverButtonsHidden">
                <Storyboard>
                    <Setter Target="HoverArea.Visibility" Value="Collapsed" />
                </Storyboard>
            </VisualState>
        </VisualStateGroup>
    </VisualStateManager.VisualStateGroups>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="Auto" />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <StackPanel>
        <TextBlock Text="{x:Bind Mode=OneWay, Path=BookItemViewModel.Item.Title}" />
    </StackPanel>
    <Grid Grid.Column="1" x:Name="HoverArea" Visibility="Collapsed"
          VerticalAlignment="Center">
        <AppBarButton
            Command="{x:Bind Mode=OneWay, Path=BookItemViewModel.DeleteBookCommand}"
            Icon="Delete" Label="Delete" IsTabStop="False"
            VerticalAlignment="Stretch" />
    </Grid>
</Grid>
```

在代码隐藏中，使用重写的 OnPointerEntered 和 OnPointerExited 方法，通过 VisualStateManager 设置状态。仅当用户使用鼠标或触控笔时才会设置状态（代码文件 BooksApp/Views/BookItemUserControl.xaml.cs）：

```csharp
public sealed partial class BookItemUserControl : UserControl
{
    public BookItemUserControl()
    {
        this.InitializeComponent();
    }

    public BookItemViewModel BookItemViewModel
    {
        get => (BookItemViewModel)GetValue(BookItemViewModelProperty);
        set => SetValue(BookItemViewModelProperty, value);
    }

    public static readonly DependencyProperty BookItemViewModelProperty =
        DependencyProperty.Register("BookItemViewModel", typeof(BookItemViewModel),
            typeof(BookItemViewModel), new PropertyMetadata(null));

    protected override void OnPointerEntered(PointerRoutedEventArgs e)
    {
        base.OnPointerEntered(e);
        if (e.Pointer.PointerDeviceType == PointerDeviceType.Mouse ||
            e.Pointer.PointerDeviceType == PointerDeviceType.Pen)
        {
            VisualStateManager.GoToState(this, "HoverButtonsShown", true);
        }
    }

    protected override void OnPointerExited(PointerRoutedEventArgs e)
    {
        base.OnPointerExited(e);
        VisualStateManager.GoToState(this, "HoverButtonsHidden", true);
    }
}
```

运行应用程序时，你可以看到当鼠标悬停在项上时状态会发生变化，如图 34-14 所示。

![](img/f39ef1cbdb002552be11a83e02969baf_1261_0.png)

## 使用事件进行消息传递

在应用程序的当前状态下，存在一个问题：是否需要根据应用窗口的大小设置视图模型的状态以使用导航。处理此问题的一种方法是创建一个带有事件的单例服务，从视图模型使用此服务来订阅事件，并由主窗口触发事件。此类服务也可以全局定义——一个用于事件的服务。在许多 MVVM 框架中，这也称为事件聚合器。

在 Framework 项目中定义了一个泛型 EventAggregator。此聚合器定义了一个名为 Event 的事件，类型为 Action<object, TEvent> 的处理程序可以订阅和取消订阅该事件，以及一个方法

