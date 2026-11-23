

```
public event PropertyChangedEventHandler PropertyChanged;

public virtual bool Set<T>(ref T item, T value,
    [CallerMemberName] string propertyName = null)
{
    if (EqualityComparer<T>.Default.Equals(item, value)) return false;
    item = value;
    OnPropertyChanged(propertyName);
    return true;
}

protected virtual void OnPropertyChanged(string propertyName) =>
    PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
```

> NOTE Caller information is covered in Chapter 14, “Errors and Exceptions.” The
> implementation of INotifyPropertyChanged is covered with more detail in Chapter
> 34, “Patterns with XAML Apps.”

The Book class derives from the base class BindableBase and implements the properties BookId, Title,
Publisher, and Authors. The BookId property is read-only; Title and Publisher make use of the change
notification implementation from the base class; and the Authors property is a read-only property to return
a list of authors (code file DataBindingSamples/Models/Book.cs):

```
public class Book : BindableBase
{
    public Book(int id, string title, string publisher, params string[] authors)
    {
        BookId = id;
        Title = title;
        Publisher = publisher;
        Authors = authors;
    }

    public int BookId { get; }

    private string _title;
    public string Title
    {
        get => _title;
        set => Set(ref _title, value);
    }

    private string _publisher;
    public string Publisher
    {
        get => _publisher;
        set => Set(ref _publisher, value);
    }

    public IEnumerable<string> Authors { get; }

    public override string ToString() => Title;
}
```

## Creating a List of Books

The method GetSampleBooks returns a list of books that should be shown using the constructor of the Book class (code file DataBindingSamples/Services/SampleBooksService.cs):

```
public class SampleBooksService
{
    public IEnumerable<Book> GetSampleBooks() =>
    new List<Book>()
    {
        new Book("Professional C# 7 and .NET Core 2", "Wrox Press",
        "Christian Nagel"),
        new Book("Professional C# 6 and .NET Core 1.0", "Wrox Press",
        "Christian Nagel"),
        new Book("Professional C# 5.0", "Wrox Press",
        "Christian Nagel", "Jay Glynn", "Morgan Skinner"),
        new Book("Enterprise Services with the .NET Framework", "AWN",
        "Christian Nagel"),
    };
}
```

Now, the BooksService class offers the methods RefreshBooks, GetBook, and AddBook, and the property Books. Books returns an ObservableCollection<Book> object. ObservableCollection is a generic class offering change notification by implementing the interface INotifyCollectionChanged. (code file DataBindingSamples/Services/BooksService.cs):

```
public class BooksService
{
    private ObservableCollection<Book> _books = new ObservableCollection<Book>();
    public void RefreshBooks()
    {
        _books.Clear();
        var sampleBooksService = new SampleBooksService();
        var books = sampleBooksService.GetSampleBooks();
        foreach (var book in books)
        {
            _books.Add(book);
        }
    }
    public Book GetBook(int bookId) =>
    _books.Where(b => b.BookId == bookId).SingleOrDefault();
    public void AddBook(Book book) => _books.Add(book);
    public IEnumerable<Book> Books => _books;
}
```

> NOTE The generic class ObservableCollection is covered in detail in Chapter 11, “Special Collections.”

## List Binding

Now you’re ready to display a list of books. Any ItemsSource-derived control can be used to assign the ItemsSource property to binding to a list. The following code snippet uses the ListView control to bind the ItemsSource to the Books property. With the markup extension x:Bind, this first name specified is the source for the binding. The Mode parameter defines the binding mode. With OneWay, UWP makes use of change notification to update the user interface when the source changes.

```
<ListView ItemsSource="{x:Bind Books, Mode=OneWay}" Grid.Row="1" />
```

With the code-behind file, the Books property is specified to reference the Books property of the BooksService (code file DataBindingSamples/MainPage.xaml.cs):

```
public sealed partial class MainPage : Page
{
    private BooksService _booksService = new BooksService();
    public MainPage()
    {
        this.InitializeComponent();
    }
    public IEnumerable<Book> Books => _booksService.Books;
}
```

## Binding Events to Methods

Without invoking the RefreshBooks method from the BooksService, the list stays empty. With the XAML file, a CommandBar is created that lists two AppBarButton controls. With the AppBarButton controls, the Click event again is bound—to the methods OnRefreshBooks and OnRefresh (code file DataBindingSamples/MainPage.xaml.cs):

```
<CommandBar Grid.Row="0" Grid.Column="0" Grid.ColumnSpan="2">
    <AppBarButton Icon="Refresh" Label="Refresh"
        Click="{x:Bind OnRefreshBooks}" />
    <AppBarButton Icon="Add" Label="Add Book" Click="{x:Bind OnAddBook}" />
</CommandBar>
```

Binding events to methods is possible if the method either has no arguments or has arguments as specified by the delegate type of the event. With the following code snippet, the methods OnRefreshBooks and OnAddBook are declared void without arguments (code file DataBindingSamples/MainPage.xaml.cs):

```
public void OnRefreshBooks()
{
    _booksService.RefreshBooks();
}
public void OnAddBook() =>
    _booksService.AddBook(new Book(GetNextBookId(),
    $"Professional C# {GetNextBookId()} + 3", "Wrox Press"));
private int GetNextBookId() => Books.Select(b => b.BookId).Max() + 1;
```

> NOTE Binding to methods is only possible with the x:Bind markup extension, not with the traditional Binding markup extension.

You can see the running app with the two AppBar buttons as shown in Figure 33-21. Clicking the Refresh button loads the books and displays a book titles because the ToString method of the Book class returns the title. Clicking the Add button creates a new book object that shows up in the list because the list is of type ObservableCollection. The ObservableCollection implements change notification with the interface INotifyCollectionChanged.

![](img/f39ef1cbdb002552be11a83e02969baf_1196_0.png)

## Using Data Templates and the Data Template Selector

For creating a different look of the items, you can create a DataTemplate. The DataTemplate can be referenced using the key that is specified with the x:Key attribute. When you use the x:DataType attribute, you can use compiled binding within the data template. Compiled binding requires the type it binds to at compile time. To bind to the Title property, the type is defined with the Book class (code file DataBindingSamples/MainPage.xaml):

```
<Page.Resources>
    <DataTemplate x:DataType="models:Book" x:Key="WroxTemplate">
        <Border Background="red" Margin="4" Padding="4" BorderThickness="2">
            <Border BorderBrush="DarkRed">
                <TextBlock Text="{x:Bind Title, Mode=OneWay}" Foreground="White"
                    FontSize="20" />
            </Border>
        </Border>
    </DataTemplate>
    <!-- ... -->
</Page.Resources>
```

Data templates that should be used for items in an ItemsControl can be referenced using the ItemTemplate property of an ItemsControl. Instead of fixed specifying the DataTemplate, now a DataTemplateSelector will be used to dynamically chose the DataTemplate based on the name of the publisher.

The BookDataTemplateSelector derives from the base class DataTemplateSelector. A data template selector needs to override the method SelectTemplateCore and return the selected DataTemplate. With the implementation of the BookTemplateSelector, two properties are specified: the WroxTemplate and the DefaultTemplate. In the SelectTemplateCore method, Book objects are received. You can use pattern matching with the switch statement so that if the publisher is Wrox Press, the WroxTemplate is returned. In other cases, the DefaultTemplate is returned. You can extend the switch statement with more publishers (code file DataBindingSamples/Utilities/BookTemplateSelector.cs):

```
public class BookTemplateSelector : DataTemplateSelector
{

```

