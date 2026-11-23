![](bbox=[0.1, 0.09, 0.67, 0.42])

# # Binding Simple Objects

Instead of just binding a list, the single book should be displayed on the right side of the app. Compiled binding is used to bind to the BookId, Title, and Publisher properties of the Book property (code file DataBindingSamples/Views/BookUserControl.xaml):

```
<UserControl
    x:Class="DataBindingSamples.Views.BookUserControl"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:local="using:DataBindingSamples.Views"
    xmlns:conv="using:DataBindingSamples.Converters"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    mc:Ignorable="d"
    d:DesignHeight="300"
    d:DesignWidth="400">
    <StackPanel Orientation="Vertical" Grid.Row="1">
        <TextBox Header="BookId" IsReadOnly="True" />
        <TextBox Header="BookId" IsReadOnly="True" />
        <TextBox Header="Title" Text="{x:Bind Book.Title, Mode=TwoWay}" />
        <TextBox Header="Publisher" Text="{x:Bind Book.Publisher, Mode=TwoWay}" />
        <TextBox Header="Publisher" Text="{x:Bind Book.Publisher, Mode=TwoWay}" />
        ...
    </StackPanel>
</UserControl>
```

In the code-behind file, the Book property is defined as a dependency property. Change notification is needed for making updates when the values change, that’s why a dependency property is used. It would also be possible to implement INotifyPropertyChanged, but because dependency properties are already