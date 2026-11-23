

}
public Book GetTheBook()
{
    return books[0];
}
}
```

ObjectDataProvider 元素可以定义在资源部分中。XML 属性 ObjectType 定义类的名称；使用 MethodName 指定用于获取书籍对象的方法名称。

```
<DockPanel.Resources>
    <ObjectDataProvider x:Key="theBook" ObjectType="local:BookFactory"
        MethodName="GetTheBook" />
</DockPanel.Resources>
```

可以使用 ObjectDataProvider 类指定的属性在下表中列出。

| OBJECTDATAPROVIDER | 描述 |
| :--- | :--- |
| ObjectType | ObjectType 属性定义用于创建实例的类型。 |
| ConstructorParameters | 使用 ConstructorParameters 集合，可以向类添加参数以创建实例。 |
| MethodName | MethodName 属性定义对象数据提供程序调用的方法名称。 |
| MethodParameters | 使用 MethodParameters 属性，可以向使用 MethodName 属性定义的方法分配参数。 |
| ObjectInstance | 使用 ObjectInstance 属性，可以获取和设置 ObjectDataProvider 类使用的对象。例如，可以以编程方式分配现有对象，而不是定义 ObjectType，以便对象由 ObjectDataProvider 实例化。 |
| Data | 使用 Data 属性可以访问用于数据绑定的基础对象。如果定义了 MethodName，则使用 Data 属性可以访问从所定义方法返回的对象。 |

## 列表绑定

将列表绑定比将简单对象绑定更为常见。将列表绑定与将简单对象绑定非常相似。可以从代码隐藏文件将完整列表分配给 DataContext，也可以使用访问返回列表的对象工厂的 ObjectDataProvider。对于支持列表绑定的元素（例如 ListBox），会绑定完整列表。对于仅支持绑定单个对象的元素（例如 TextBox），会绑定当前项。

使用 BookFactory 类，现在返回一组 Book 对象列表：

```
public class BookFactory
{
    private List<Book> books = new List<Book>();
    public BookFactory()
    {
        books.Add(new Book("Professional C# 4 with .NET 4", "Wrox Press",
        "978-0-470-50225-9", "Christian Nagel", "Bill Evjen",
        "Jay Glynn", "Karli Watson", "Morgan Skinner"));
    }
}

books.Add(new Book("Professional C# 2008", "Wrox Press",
    "978-0-470-18731-8", "Christian Nagel",
    "Bill Evjen", "Jay Glynn", "Morgan Skinner"));
books.Add(new Book("Beginning Visual C# 2010", "Wrox Press",
    "978-0-470-50226-6", "Karli Watson", "Christian Nagel",
    "Jacob Hammer Pedersen", "Jon D. Reid",
    "Morgan Skinner", "Eric White");
books.Add(new Book("C# 2008 Programmer's Reference", "Wrox Press",
    "978-0-470-19084-1",
    "Paul McFedries", "Rafael Rivera");
books.Add(new Book("C# 2008 for Dummies", "For Dummies",
    "978-0-470-19109-5", "Stephen Randy Davis",
    "Chuck Sphar"));
}
public IEnumerable<Book> GetBooks()
{
    return books;
}
}
```

代码片段 BooksDemo/Data/BookFactory.cs

要使用列表，请创建一个新的 BooksUC 用户控件。此控件的 XAML 代码包含 Label 和 TextBox 控件，用于显示单本书的值，以及用于显示书籍列表的 ListBox 控件。ObjectDataProvider 调用 BookFactory 类的 GetBooks() 方法，此提供程序用于分配 DockPanel 的 DataContext。DockPanel 将绑定的 ListBox 和 TextBox 作为其子元素。

```
<UserControl x:Class="Wrox.ProCSharp.WPF.BooksUC"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:local="clr-namespace:Wrox.ProCSharp.WPF.Data"
    mc:Ignorable="d"
    Background="LightGray" d:DesignWidth="300">
    <UserControl.Resources>
        <ObjectDataProvider x:Key="Books" ObjectType="{x:local:BookFactory}"
            MethodName="GetBooks" />
    </UserControl.Resources>
    <DockPanel DataContext="{StaticResource books}">
        <ListBox DockPanel.Dock="Left" ItemsSource="{Binding}" Margin="5"
            MinWidth="120" />
        <Grid>
            <Grid.RowDefinitions>
                <RowDefinition />
                <RowDefinition />
                <RowDefinition />
                <RowDefinition />
                <RowDefinition />
            </Grid.RowDefinitions>
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="Auto" />
                <ColumnDefinition Width="*" />
            </Grid.ColumnDefinitions>
            <Label Grid.Row="0" Grid.Column="0" Margin="10,0,5,0"
                HorizontalAlignment="Left" VerticalAlignment="Center" />
            <Label Content="Publisher" Grid.Row="1" Grid.Column="0"
                Margin="10,0,5,0"
                HorizontalAlignment="Left" VerticalAlignment="Center" />
            <Label Grid.Row="2" Grid.Column="0" Margin="10,0,5,0"
                HorizontalAlignment="Left" VerticalAlignment="Center" />
            <TextBlock Text="{Binding Title}" Grid.Row="0" Grid.Column="1"
                Margin="5" />
            <TextBox Text="{Binding Publisher}" Grid.Row="1" Grid.Column="1"
                Margin="5" />
            <TextBox Text="{Binding Isbn}" Grid.Row="2" Grid.Column="1"
                Margin="5" />
        </Grid>
    </DockPanel>
</UserControl>
```

代码片段 BooksDemo/BooksUC.xaml

通过向 MainWindow.xaml 添加 Hyperlink 来启动新用户控件。它使用 Click 事件处理程序 OnShowBooks() 以及代码隐藏文件 MainWindow.xaml.cs 中 OnShowBooks() 的实现：

```
.xaml.cs:
<ListBox DockPanel.Dock="Left" Margin="5" MinWidth="120">
<ListBox.ItemTemplate>
<Hyperlink Click="OnShowBooks">Show Books</Hyperlink>
</ListBox.ItemTemplate>
</ListBox>
</ListBox>
```

代码片段 BooksDemo/BooksUC.xaml

```
private void OnShowBooks(object sender, RoutedEventArgs e)
{
 var booksUI = new BooksUC();
 this.tabControl.SelectedIndex =
 this.tabControl.Items.Add(
 new TabItem { Header="Books", Content=booksUI });
}
```

代码片段 BooksDemo/BooksUC.xaml.cs

由于 DockPanel 将 Book 数组分配给了 DataContext，并且 ListBox 位于 DockPanel 内，因此 ListBox 将使用默认模板显示所有书籍，如图 36-6 所示。

![](img/70ec1e507fa16a933b9a183760a019c9_1108_0.png)

图 36-6

为了获得更灵活的 ListBox 布局，必须定义模板，如前一章中关于 ListBox 样式的讨论所述。ListBox 的 ItemTemplate 定义了带有 Label 元素的 DataTemplate。标签的内容绑定到 Title。项模板会针对列表中的每个项目重复。当然，也可以将项模板添加到资源中的样式中：

```
<ListBox DockPanel.Dock="Left" ItemsSource="{Binding}" Margin="5"
MinWidth="120">
<ListBox.ItemTemplate>
<DataTemplate>
<Label Content="{Binding Title}" />
</DataTemplate>
</ListBox.ItemTemplate>
</ListBox>
```

代码片段 BooksDemo/BooksUC.xaml

## 主从绑定

与仅显示列表中的所有元素不同，您可能希望或需要显示所选项目的详细信息。这样做不需要大量工作。Label 和 TextBox 控件已定义，目前它们仅显示列表中的第一个元素。

只需要对 ListBox 进行一个重要更改。默认情况下，标签仅绑定到列表的第一个元素。通过将 ListBox 属性 IsSynchronizedWithCurrentItem 设置为 true，列表中的当前项将保持为当前项。

在图 36-7 中可以看到结果；所选项目显示在详细信息部分的标签中：

```
<ListBox DockPanel.Dock="Left" ItemsSource="{Binding}" Margin="5"
    MinWidth="120" IsSynchronizedWithCurrentItem="True">
    <ListBox.ItemTemplate>
        <DataTemplate>
            <DataTemplate.Content>
                <TextBlock Text="{Binding Title}" />
            </DataTemplate.Content>
        </DataTemplate>
    </ListBox.ItemTemplate>
</ListBox>
```

![](img/70ec1e507fa16a933b9a183760a019c9_1109_0.png)

图 36-7

代码片段 BooksDemo/BooksUC.xaml

## 多重绑定

Binding 是可用于数据绑定的类之一。BindingBase 是所有绑定的抽象基类，具有不同的具体实现。除了 Binding，还有 MultiBinding 和 PriorityBinding。MultiBinding 允许将一个 WPF 元素绑定到多个源。例如，对于具有 LastName 和 FirstName 属性的 Person 类，将两个属性绑定到单个 WPF 元素很有意思：

```
public class Person
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}
```

代码片段 MultiBindingDemo/Person.cs

对于 MultiBinding，不提供标记扩展——因此必须使用 XAML 元素语法指定绑定。MultiBinding 的子元素是 Binding 元素，用于指定对各种属性的绑定。这里使用了 FirstName 和 LastName 属性。数据上下文通过 Grid 元素设置以引用 person 资源。

要将属性连接在一起，MultiBinding 使用 Converter 将多个值转换为一个值。此转换器使用参数，允许根据参数进行不同的转换：

```
<Window x:Class="Wrox.ProCSharp.WPF.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:system="clr-namespace:System;assembly=mscorlib"
    xmlns:local="clr-namespace:Wrox.ProCSharp.WPF"
    Title="MultiBinding" Height="240" Width="300">
    <Window.Resources>
    <local:Person x:Key="person1" FirstName="Tom" LastName="Turbo" />
```

