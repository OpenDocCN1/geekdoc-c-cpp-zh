
Now run the application and you should see visual feedback from the button as soon as the mouse hovers over it or the mouse is clicked.

## Data Templates

The content of ContentControl elements can be any content—not only WPF elements but also .NET objects. For example, an object of the Country type can be assigned to the content of a Button class. In the following example (code file TemplateDemo/Country.cs), the Country class is created to represent the name and flag with a path to an image. This class defines the Name and ImagePath properties, and it has an overridden ToString method for a default string representation:

```csharp
public class Country
{
    public string Name { get; set; }
    public string ImagePath { get; set; }

    public override string ToString()
    {
        return Name;
    }
}
```

How does this content look within a Button or any other ContentControl? By default, the ToString method is invoked, and the string representation of the object is shown. For a custom look you can also create a DataTemplate for the Country type.

Here, within the resources of the Window, a DataTemplate is created. This DataTemplate doesn't have a key assigned and thus is a default for the Country. src type—it is also the alias of the XML namespace referencing the .NET assembly and .NET namespace. Within the DataTemplate the main elements are a TextBox with the Text property bound to the Name property of the Country, and an Image with the Source property bound to the ImagePath property of the Country. The Grid, Border, and Rectangle elements define the layout and visual appearance (code file TemplateDemo/StyledButtonWindow.xaml):

```xml
<Window.Resources>
    <DataTemplate DataType="{x:Type src:Country}">
        <Grid>
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="Auto" />
                <ColumnDefinition Width="Auto" />
            </Grid.ColumnDefinitions>
            <Grid.RowDefinitions>
                <RowDefinition Height="60" />
                <RowDefinition Height="*" />
            </Grid.RowDefinitions>
            <TextBlock FontSize="16" VerticalAlignment="Center" Margin="5"
                Text="{Binding Name}" FontWeight="Bold" Grid.Column="0" />
            <Border Margin="4,0" Grid.Column="1" BorderThickness="2"
                CornerRadius="4">
                <Border.BorderBrush>
                    <LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
                        <GradientStop Offset="0" Color="#aaa" />
                        <GradientStop Offset="1" Color="#222" />
                    </LinearGradientBrush>
                </Border.BorderBrush>
                <Grid>
                    <Rectangle>
                        <Rectangle.Fill>
                            <LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
                                <GradientStop Offset="0" Color="#444" />
                                <GradientStop Offset="1" Color="#fff" />
                            </LinearGradientBrush>
                        </Rectangle.Fill>
                    </Rectangle>
                    <Image
                       Width="48" Margin="2,2,2,1" Source="{Binding ImagePath}" />
                </Grid>
            </Border>
        </Grid>
    </DataTemplate>
</Window.Resources>
```

With the XAML code, a simple Button element with the name button1 is defined:

```xml
<Button Grid.Row="1" x:Name="button1" Margin="10" />
```

Within the code-behind (code file `TemplateDemo/StyledButtonWindow.xaml.cs`), a new Country object is instantiated that is assigned to the Content property of button1:

```csharp
public class StyledButtonWindow
{
    InitializeComponent();
    button1.Content = new Country
    {
        Name = "Austria",
        ImagePath = "Images/Austria.bmp"
    };
}
```

![](img/9fdff676649c44eb6299d9627f96c2c3_1144_0.png)

FIGURE 35-24

After running the application, you can see that the DataTemplate is applied to the Button because the Country data type has a default template, shown in Figure 35-24.

Of course, you can also create a control template and use a data template from within.

## Styling a ListBox

Changing a style of a button or a label is a simple task, such as changing the style of an element that contains a list of elements. For example, how about changing a ListBox? Again, a list box has behavior and a look. It can display a list of elements, and you can select one or more elements from the list. For the behavior, the ListBox class defines methods, properties, and events. The look of the ListBox is separate from its behavior. It has a default look, but you can change this look by creating a template.

With a ListBox, the ControlTemplate defines how the complete control looks, an ItemTemplate defines how an item looks, and a DataTemplate defines the type that might be within an item. To fill a ListBox with some items, the static class Countries returns a list of a few countries that will be displayed (code file TemplateDemo/Countries.cs):

```csharp
public class Countries
{
    public static IEnumerable<Country> GetCountries()
    {
        return new List<Country>
        {
            new Country { Name = "Austria", ImagePath = "Images/Austria.bmp" },
            new Country { Name = "Germany", ImagePath = "Images/Germany.bmp" },
            new Country { Name = "Norway", ImagePath = "Images/Norway.bmp" },
            new Country { Name = "USA", ImagePath = "Images/USA.bmp" }
        };
    }
}
```

Inside the code-behind file (code file TemplateDemo/StyledListBoxWindow1.xaml.cs) in the constructor of the StyledListBoxWindow1 class, the DataContext property of the StyledListBoxWindow1 instance is set to the list of countries returned from the method Countries.GetCountries. (The DataContext property is a data binding feature discussed in the next chapter.)

```csharp
public partial class StyledListBoxWindow1 : Window
{
    public StyledListBoxWindow1()
    {
        InitializeComponent();
        this.DataContext = Countries.GetCountries();
    }
}
```

Within the XAML code (code file TemplateDemo/StyledListBoxWindow1.xaml), the ListBox named countryList1 is defined. countryList1 doesn't have a different style. It uses the default look from the ListBox element. The property ItemsSource is set to the Binding markup extension, which is used by data binding. From the code-behind, you have seen that the binding is done to an array of Country objects. Figure 35-25 shows the default look of the ListBox. By default, only the names of the countries returned by the ToString method are displayed in a simple list:

```xml
<Window x:Class="TemplateDemo.StyledListBoxWindow1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:src="clr-namespace:Window1"
    Title="wrox - ListBox Template Demo"
    Height="300" Width="300">
    <Grid>
        <ListBox ItemsSource="{Binding}" Margin="10" />
    </Grid>
</Window>
```

![](img/9fdff676649c44eb6299d9627f96c2c3_1145_0.png)

## ItemTemplate

The Country objects contain both the name and the flag. Of course, you can display both values in the list box. To do this, you need to define a template.

The ListBox element contains ListBoxItem elements. You can define the content for an item with the ItemTemplate. The style ListBoxStyle1 defines an ItemTemplate with a value of a DataTemplate. A DataTemplate is used to bind data to elements. You can use the Binding markup extension with DataTemplate elements.

The DataTemplate contains a grid with three columns. The first column contains the string Country: The second column contains the name of the country. The third column contains the flag for the country. Because the country names are of different lengths but the view should be the same size for every country name, the SharedSizeGroup property is set with the second column definition. This shared size information for the column is used only because the property Grid.IsSharedSizeScope is also set.

After the column and row definitions, you can see two TextBlock elements. The first TextBlock element contains the text Country:. The second TextBlock element binds to the Name property defined in the Country class.

The content for the third column is a Border element containing a Grid. The Grid contains a Rectangle with a linear gradient brush and an Image element that is bound to the ImagePath property of the Country class. Figure 35-26 shows the countries in a ListBox with completely different output than before (code file TemplateDemo/Styles.xaml):

![](img/9fdff676649c44eb6299d9627f96c2c3_1145_1.png)
