```
<x:Class="XamlCruncher.SplitContainer"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:lc="using:XamlCruncher">

<Grid>
    <!--- Default Orientation is Horizontal --->
    <ColumnDefinitions>
        <ColumnDefinition x:Name="coldef1" Width="*" MinWidth="100" />
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition x:Name="coldef2" Width="*" MinWidth="100" />
    </ColumnDefinitions>

    <!--- Alternative Orientation is Vertical --->
    <RowDefinitions>
        <RowDefinition x:Name="rowdef1" Height="*" />
        <RowDefinition Height="Auto" />
        <RowDefinition x:Name="rowdef2" Height="0" />
    </RowDefinitions>

    <Grid Name="grid1"
        Grid.Row="0"
        Grid.Column="0" />

    <Thumb Name="thumb"
        Grid.Row="0"
        Grid.Column="1"
        Width="12"
        DragStarted="OnThumbDragStarted"
        DragDelta="OnThumbDragDelta" />

    <Grid Name="grid2"
        Grid.Row="0"
        Grid.Column="2" />
</Grid>
</UserControl>
```

You've seen similar markup in the OrientableColorScroll program, which altered a Grid when the aspect ratio of the page changed between landscape and portrait.

The code-behind file defines five properties backed by dependency properties. Normally you'll set the Child1 and Child2 properties to the elements to appear in the left and right of the control, but where they actually appear is governed by the Orientation and SwapChildren properties:

Project: XamlCruncher | File: SplitContainer.xaml.cs (excerpt)

```
public sealed partial class SplitContainer : UserControl
{
    // Static constructor and properties
    static SplitContainer()
    {
        Child1Property =
```