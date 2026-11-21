showing an image, and XAML has an Image element designed to do just that.
To embed an Image element within the GridView, the syntax looks like this:

# Click here to view code image

```
<GridView.ItemTemplate>
    <DataTemplate>
        <Grid HorizontalAlignment="Stretch">
            <Grid.RowDefinitions>
                <RowDefinition Height="175"/>
            </Grid.RowDefinitions>
            <Image Grid.Row="0" Height="175"
                Width="275"
                Source="{Binding Image}"
                Stretch="UniformToFill"/>
        </Grid>
    </DataTemplate>
</GridView.ItemTemplate>
```

One last minor piece of housekeeping: open the App.xaml file and add a
static string to the resource dictionary with the key AppName for storing the
name of our application. This will be used across pages within the header
area.

# Click here to view code image

```
<Application
    x:Class="XamlImageViewer.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/x"
    xmlns:local="using:XamlImageViewer">

    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>

                <!--- Styles that define common aspects
            of the platform look
            and feel.
            Required by Visual Studio project
            and item templates
            -->
                <ResourceDictionary
                    Source="Common/StandardStyles.xaml"/>
            </ResourceDictionary.MergedDictionaries>

            <x:String x:Key="AppName">Xaml Image
Viewer</x:String>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```

We will reference the application name within the header area of the page (in
other words, the top row of our outermost Grid) by using a simple
TextBlock bound to that static string.

# Click here to view code image