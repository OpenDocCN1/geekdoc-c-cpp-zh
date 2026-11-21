![](bbox=[0.135, 0.07, 0.865, 0.395])

FIGURE 21.13 Implementing a dialog box using the rows and columns of a Grid control.

# LISTING 21.1 Implementing a Dialog Box with a Grid Panel

Click here to view code image

```
<Window x:Class="ContosoAvalon.Grid"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml.
xmlns:x="http://schemas.microsoft.com/winfx/2006/x.
Title="Grid" Height="300" Width="300">
<Grid>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="80">
</ColumnDefinition>
<ColumnDefinition Width="*">
</ColumnDefinition>
<ColumnDefinition Width="*">
</ColumnDefinition>
</Grid.ColumnDefinitions>
<Grid.RowDefinitions>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
</Grid.RowDefinitions>
<Label Grid.Column="0" Grid.Row="0">Name:
</Label>
<Label Grid.Column="0" Grid.Row="1">Street:
```