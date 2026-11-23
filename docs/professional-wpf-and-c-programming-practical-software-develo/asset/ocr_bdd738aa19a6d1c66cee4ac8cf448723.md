+   - TextBox columns for string values
+   - CheckBox columns for boolean values
+   - ComboBox columns for enumerable values
+   - Hyperlink columns for Uri values

To use DataGrid control for display the list of employees you continue to define the new layout under XAML code looks like.

# Example 1: XAML Code

```
<DataGrid
    AutoGenerateColumns="False"
    Height="471" HorizontalAlignment="Left"
    Margin="21,37,0,0" Name="gridViewData"
    RowDetailsVisibilityMode="VisibleWhenSelected"
    VerticalAlignment="Top" Width="849">
    <DataGrid.Columns>
        <DataGridCheckBoxColumn Width="30" Header="#"
            Binding="{Binding IsActivated, Mode=TwoWay}" />
        <DataGridTextColumn Width="40" Header="Id"
            Binding="{Binding EmployeeId, Mode=OneWay}" />
        <DataGridTextColumn Width="80" Header="FirstName"
            Binding="{Binding FirstName, Mode=OneWay}" />
        <DataGridTextColumn Width="80" Header="LastName"
            Binding="{Binding LastName, Mode=OneWay}" />
        <DataGridTextColumn Width="80" Header="DateOfBirth"
            Binding="{Binding DateOfBirth,
            Mode=OneWay, StringFormat='{0:yyyy}'}" />
        <DataGridTextColumn Width="270" Header="Address"
            Binding="{Binding Address, Mode=OneWay}" />
        <DataGridHyperlinkColumn Width="150" Header="Email"
            Binding="{Binding Email, Mode=OneWay}" />
        <DataGridTextColumn Header="Telephone"
```