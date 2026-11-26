```
</StackPanel>
<data:DataGrid x:Name="CustomFoodsGrid" Margin="0,10" />
<controls:Calendar Margin="0,10" />
</StackPanel>
</UserControl>
```

Now in the MainPage.xaml file you simply add a ComboBox control that will give the user ability to select a theme. In addition to this, Listing 2-8 adds an instance of the Controls class with no theme set initially.

# LISTING 2-8: MainPage.xaml (located in the DynamicStylingExample project)

```
<UserControl x:Class="DynamicStylingExample.MainPage"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:d="clr-namespace:DynamicStylingExample">
<Grid x:Name="LayoutRoot">
<StackPanel x:Name="MainPanel">
<ComboBox x:Name="ThemeList">
<ComboBox.ItemTemplate>
<DataTemplate>
<TextBlock Text="{Binding ThemeName}" />
</DataTemplate>
</ComboBox.ItemTemplate>
</ComboBox>
<dynamic:Controls x:Name="Controls" />
</StackPanel>
</UserControl>
```

Before writing any code to support the theme switching, you first need to add references to all of the theme DLL files that you want to support. Once this is done, you can start populating the ComboBox with a list of available themes. In previous versions of Silverlight you were required to make use of the ImplicitStyleManager class to dynamically change the current theme. Since Implicit Styles are supported now by default in Silverlight 4, the ImplicitStyleManager class has been removed from the Silverlight Toolkit.

In the code behind, you need to first populate the ComboBox with a class that represents the theme to be selected. You should add a ThemeSelector class with two properties: a string to held the name of the theme and a ContentControl property to hold an instance of the theme object to be used. When created in the code behind, all the theme objects are instantiated as ContentControl objects. The following code shows the ThemeSelector class that is used.

```
public class ThemeSelector
{
public string ThemeName { get; set; }
public ContentControl Theme { get; set; }
}
```

Code snippet MainPage.xaml.cs located in the DynamicStylingExample project