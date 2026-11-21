```
<common:LayoutAwarePage
    x:Name="pageRoot"
    x:Class="XamlImageViewer.ImagePage"
    DataContext="{Binding DefaultViewModel,"
                    RelativeSource={RelativeSource Self}}"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:XamlImageViewer"
    xmlns:common="using:XamlImageViewer.Common"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d">

<Page.Resources>
    <ResourceDictionary Source="SliderStyle.xaml"/>
</Page.Resources>

<Page.BottomAppBar>
    <AppBar x:Name="BottomAppBar" Padding="10,0,10,0"
        AutomationProperties.Name="Bottom App Bar">
    <Grid>
        <StackPanel x:Name="AppBarStackPanel" Orientation="Horizontal"
                    Grid.Column="0" HorizontalAlignment="Right">
            <Button x:Name="SaveButton"
                    Style="{StaticResource SaveAppBarButtonStyle}"
                    Tag="Save"
                    Click="SaveButton_Click" />
```