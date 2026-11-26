a variety of source controls. Listing 2-4 shows a simple example of this showing how an Image control’s size is adjusted by binding to the current value of the slider control. Notice that in Figure 2-6, the image of the book is the default value of the slider or 100; Figure 2-7 shows the image size increases by the value of the slider control as it is adjusted. All of this is done with no work in the code behind. Now this is a pretty trivial example but the feature is clearly very powerful when you combine it with DataPager and DataGrid controls.

# LISTING 2-4: MainPage.xaml (located in the ElementToElementExample project)

```
<UserControl x:Class="ElementToElementExample.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <Grid x:Name="LayoutRoot" Background="White">
        <StackPanel>
            <Image x:Name="WroxImage" Source="Images/Wrox.jpg"
            Height="{Binding ElementName=AdjustSize, Path=Value}"
            Width="{Binding ElementName=AdjustSize, Path=Value}" />
            <Slider x:Name="AdjustSize" Maximum="1000" Minimum="0"
            Value="100" />
        </StackPanel>
    </Grid>
</UserControl>
```

![](bbox=[0.14, 0.535, 0.9, 0.905])

# FIGURE 2-6