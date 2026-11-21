![](bbox=[0.143, 0.07, 0.856, 0.378])

FIGURE 21.31 The final app after finishing touches have been applied.

# LISTING 21.3 The Image Viewer XAML Code

Click here to view code image

```
<Window x:Class="WpfImageViewer.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006.
    xamlns:x="http://schemas.microsoft.com/winfx/2006/
    Title="Image Viewer Sample Application"
    Height="400" Width="550"
    Background="{DynamicResource
    BackgroundGradientBrush}">
    <Window.Resources>
        <DataTemplate x:Key="ImageDataTemplate">
            <Image Source="{Binding
            UriSource.LocalPath}"
            Width="125" Height="125" />
        </DataTemplate>
    </Window.Resources>
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="Auto" />
            <ColumnDefinition Width="*" />
        </Grid.ColumnDefinitions>
        <ListBox Grid.Row="1"
            HorizontalAlignment="Stretch"
            Margin="5" Name="listBox1"
            VerticalAlignment="Stretch"
```