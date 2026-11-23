```
<StackPanel
    HorizontalAlignment="Left" Height="100"
    VerticalAlignment="Top" Width="600"
    Orientation="Horizontal">
    <Button x:Name="buttonGridControl"
        Content="GridControl Control" Height="26" />
    <Button x:Name="buttonScrollViewer"
        Content="ScrollViewer Control" Height="26" />
    <Button x:Name="buttonListView"
        Content="ListView Control" Height="26" />
    <Button x:Name="buttonTreeView"
        Content="TreeView Control" Height="26" />
</StackPanel>
```

Demo shows horizontal orientation of button controls on window which displayed the name of controls as follows.

![](bbox=[0.21, 0.51, 0.82, 0.66])

If you want to insert the space between two buttons, you can use TextBlock control as XAML code.

# StackPanel control - XAML Code

```
<StackPanel
    HorizontalAlignment="Left" Height="100"
    VerticalAlignment="Top" Width="600"
    Orientation="Horizontal">
    <Button x:Name="buttonGridControl"
```