

<Grid>
    <Grid.RowDefinitions>
        <RowDefinition />
        <RowDefinition />
        <RowDefinition />
        <RowDefinition />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>
    <Label Content="Title" Grid.Row="0" Grid.Column="0" Margin="10,0,5,0"
        HorizontalAlignment="Left" VerticalAlignment="Center" />
    <Label Content="Publisher" Grid.Row="1" Grid.Column="0" Margin="10,0,5,0"
        HorizontalAlignment="Left" VerticalAlignment="Center" />
    <Label Content="Isbn" Grid.Row="2" Grid.Column="0" Margin="10,0,5,0"
        HorizontalAlignment="Left" VerticalAlignment="Center" />
    <TextBox Text="{Binding Title}" VerticalAlignment="Center" Margin="5" />
    <TextBox Text="{Binding Publisher}" Grid.Row="1" Grid.Column="1" Margin="5" />
    <TextBox Text="{Binding Isbn}" Grid.Row="2" Grid.Column="1" Margin="5" />
</Grid>
</UserControl>

新用户控件是通过向 MainWindow.xaml 添加一个 Hyperlink 来启动的。它使用 Command 属性来分配 ShowBooks 命令。还必须指定命令绑定，以调用事件处理程序 OnShowBooksList。（XAML 文件 BooksDemo/BookUC.xaml）：

```xml
<ListBox DockPanel.Dock="Left" Margin="5" MinWidth="120">
    <ListBoxItem>
        <Hyperlink Command="local:BooksCommands.ShowBooks">Show Books</Hyperlink>
    </ListBoxItem>
    <ListBoxItem>
        <Hyperlink Command="local:ShowCommands.ShowBooksList">Show Books List</Hyperlink>
    </ListBoxItem>
</ListBox>
```

事件处理程序的实现向 TabControl 添加一个新的 TabItem 控件，将 Content 分配给用户控件 BookUC，并将 TabControl 的选择设置为新创建的 TabItem（代码文件 BooksDemo/BooksDemoUC.xaml.cs）：

```csharp
private void OnShowBooks(object sender, ExecutedRoutedEventArgs e)
{
    bool found = false;
    foreach (TabItem tbi in this.tabControl.Items.Add(
        new TabItem { Header = "Books List", Content = booksUI }));
}
```

因为 DockPanel 将 Book 数组分配给了 DataContext，且 ListBox 放置在 DockPanel 内，所以 ListBox 使用默认模板显示所有图书，如图 36-9 所示。

为了获得更灵活的 ListBox 布局，你需要定义一个模板，如前一章中关于 ListBox 样式讨论的那样。ListBox 的 ItemTemplate 定义了一个包含 Label 元素的 DataTemplate。标签的内容绑定到 Title。该项模板会对列表中的每个项目重复。当然，你也可以将项模板添加到资源中的样式内（XAML 文件 BooksDemo/BooksUC.xaml）：

```xml
<ListBox DockPanel.Dock="Left" ItemsSource="{Binding}" Margin="5"
         MinWidth="120">
    <ListBox.ItemTemplate>
        <DataTemplate>
            <Label Content="{Binding Title}" />
            <Label Content="{Binding Authors}" />
        </DataTemplate>
    </ListBox.ItemTemplate>
</ListBox>
```

## 图 36-9

## 主从绑定

与仅显示列表中所有元素不同，你可能想要或需要显示所选项目的详细信息。这样做不需要太多工作。Label 和 TextBox 控件已经定义；目前，它们只显示列表中的第一个元素。

你需要对 ListBox 做一个重要的更改。默认情况下，标签仅绑定到列表的第一个元素。通过设置 ListBox 属性 IsSynchronizedWithCurrentItem="True"，列表框的选择将设置为当前项目（XAML 文件 BooksDemo/BooksUC.xaml）：

```xml
<ListBox DockPanel.Dock="Left" ItemsSource="{Binding}" Margin="5"
         MinWidth="120" IsSynchronizedWithCurrentItem="True">
    <ListBox.ItemTemplate>
        <DataTemplate>
            <Label Content="{Binding Title}" />
            <Label Content="{Binding Authors}" />
        </DataTemplate>
    </ListBox.ItemTemplate>
</ListBox>
```

图 36-10 显示了结果；所选项目的详细信息显示在右侧。

## 多重绑定

Binding 是可用于数据绑定的类之一。BindingBase 是所有绑定的抽象基类，并具有不同的具体实现。除了 Binding，还有 MultiBinding 和 PriorityBinding。MultiBinding 使你能够将一个 WPF 元素绑定到多个源。例如，对于具有 LastName 和 FirstName 属性的 Person 类，将两个属性绑定到单个 WPF 元素很有趣（代码文件 MultiBindingDemo/Person.cs）：

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}
```

对于 MultiBinding，没有可用的标记扩展——因此，必须使用 XAML 元素语法来指定绑定。multiBinding 的子元素是 Binding 元素，用于指定对各个属性的绑定。在以下示例中，使用了 FirstName 和 LastName 属性。数据上下文通过 Grid 元素设置，以引用 person1 资源。

要连接属性，MultiBinding 使用 Converter 将多个值转换为一个值。此转换器使用一个参数，允许根据参数进行不同的转换（XAML 文件 MultiBindingDemo/MainWindow.xaml）：

```xml
<Window x:Class="Wrox.ProCSharp.WPF.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:system="clr-namespace:System;assembly=mscorlib"
        Title="Window1" Height="304" Width="507">
    <Window.Resources>
        <local:Person x:Key="person1" FirstName="Tom" LastName="Turbo" />
        <local:Person x:Key="person2" FirstName="Conny" LastName="Converter" />
    </Window.Resources>
    <Grid DataContext="{StaticResource person1}">
        <TextBox>
            <TextBox.Text>
                <MultiBinding Converter="{StaticResource personNameConverter}">
                    <Binding Path="FirstName" />
                    <system:String>First:</system:String>
                    <MultiBinding.ConverterParameter>
                        <Binding Path="FirstName" />
                    </MultiBinding.ConverterParameter>
                    <Binding Path="LastName" />
                </MultiBinding>
            </TextBox.Text>
        </TextBox>
    </Grid>
</Grid>
```

多值转换器实现了 IMultiValueConverter 接口。该接口定义了两个方法，Convert 和 ConvertBack。Convert 从数据源接收多个值（第一个参数），并向目标返回一个值。通过实现，根据参数的值是 FirstLast 还是 LastFirst，结果会有所不同（代码文件 MultiBindingDemo/PersonNameConverter.cs）：

```csharp
using System;
using System.Globalization;
using System.Windows.Data;

namespace Wrox.ProCSharp.WPF
{
    public class PersonNameConverter : IMultiValueConverter
    {
        public object Convert(object[] values, Type targetType, object parameter,
            CultureInfo culture)
        {
            switch (parameter as string)
            {
                case "FirstLast":
                    return values[0] + " + " + values[1];
                case "LastFirst":
                    return values[1] + " + " + values[0];
                default:
                    throw new ArgumentException(String.Format(
                        "invalid argument{0}", parameter));
            }
        }

        public object[] ConvertBack(object value, Type[] targetTypes,
            object parameter, CultureInfo culture)
        {
            throw new NotSupportedException();
        }
    }
}
```

在这样的简单场景中，仅使用 MultiBinding 组合一些字符串不需要实现 IMultiValueConverter。相反，定义一个格式字符串就足够了，如以下 XAML 代码片段所示。使用 MultiBinding 定义的字符串格式首先需要一个 {} 前缀。在 XAML 中，花括号通常定义标记表达式。使用 {} 作为前缀可以转义此行为，并定义后面跟随的是普通字符串，而不是标记表达式。该示例指定两个绑定元素由逗号和空格分隔（XAML 文件 MultiBindingDemo/MainWindow.xaml）：

```xml
<TextBox>
    <TextBox.Text>
        <MultiBinding StringFormat="{0}, {1}">
            <Binding Path="LastName" />
            <Binding Path="FirstName" />
        </MultiBinding>
    </TextBox.Text>
</TextBox>
```

## 优先级绑定

PriorityBinding 使绑定到不易立即获取的数据变得容易。如果使用 PriorityBinding 获取结果需要时间，你可以向用户通知进度，让他们知道需要等待。

为了说明优先级绑定，使用 PriorityBindingDemo 项目创建 Data 类。访问 ProcessSomeData 属性需要一些时间，这是通过调用 Thread.Sleep 方法模拟的（代码文件 PriorityBindingDemo/Data.cs）：

```csharp
public class Data
{
    public string ProcessSomeData
    {
        get
        {
            Thread.Sleep(8000);
            return "the final result is here";
        }
    }
}
```

Information 类向用户提供信息。属性 Info1 的信息会立即返回，而 Info2 在五秒后返回信息。在实际实现中，此类可以与处理类关联，以便为用户提供预计的时间范围（代码文件 PriorityBindingDemo/Information.cs）：

```csharp
public class Information
{
    public string Info1
    {
        get
        {
            return "please wait...";
        }
    }

    public string Info2
    {
        get
        {
            Thread.Sleep(5000);
            return "please wait a little more";
        }
    }
}
```

