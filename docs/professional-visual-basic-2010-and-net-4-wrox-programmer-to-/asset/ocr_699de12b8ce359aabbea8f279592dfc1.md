```
<Button Content="Menu Item 6" Width="100" Height="30" Margin="5" />
<Button Content="Menu Item 7" Width="100" Height="30" Margin="5" />
<Button Content="Menu Item 8" Width="100" Height="30" Margin="5" />
<Button Content="Menu Item 9" Width="100" Height="30" Margin="5" />
<Button Content="Menu Item 10" Width="100" Height="30" Margin="5" />
</StackPanel>
</ScrollViewer>
</UserControl>
```

Code snippet from SilverlightControl1.xaml

As you can see from this example, the StackPanel would grow outside of your design surface, but instead it creates the necessary scrollbars for your content. This gives you the flexibility to put controls inside an area that might be smaller than the area required to display them.

# Border

Last but not least is the Border control, which simply adds a border to a control. Like the ScrollViewer, the Border control only allows one child control. One common use of the Border control would be to add rounded corners using the curved CornerRadius property, as shown in this example:

```
<UserControl x:Class="SilverlightApplication1.SilverlightControl1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">

<Grid x:Name="LayoutRoot" Background="White">
    <Border BorderBrush="Silver" BorderThickness="1" Height="263"
        HorizontalAlignment="Left" Margin="12,25,0,0"
        VerticalAlignment="Top" Width="376"
        Background="Gray" CornerRadius="20">
        <Grid Name="Grid1">
            <Button Content="Button" Height="23" Name="Center"
                VerticalAlignment="Center" Width="75" />
        </Grid>
    </Border>
</Grid>
</UserControl>
```

Code snippet from SilverlightControl1.xaml

Although the Border control is simple, it does help add a small improvement to the overall look and feel of your content.

# ADDING ITEMS TO THE SILVERLIGHT PROJECT

As with all other .NET projects, you will need to add more than just the basic items provided when you first create a Silverlight project, and Silverlight offers several different options. Most are very similar to what you will find in other project types in Visual Studio, but many are unique to Silverlight.

You will find all of these options when you right-click on your Silverlight project and select Add New Item, as shown in Figure 19-8.