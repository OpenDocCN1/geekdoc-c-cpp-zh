available space in the DockPanel control; the column sizes will also be corrected. Figure 5-8 shows the updated DataGrid with the columns correctly sized and arranged by the ResizeGrid method.

![](bbox=[0.145, 0.16, 0.93, 0.5])

# Adding Code to Select or Deselect All Rows

When designing the DataGrid, you added CheckBox controls to each row, including a CheckBox column for the column header with the intent that clicking the column header CheckBox would select/deselect all of the rows in the DataGrid. You declared a common event handler for both the Checked and Unchecked events in the custom header style. Now it’s time to look at the code that will make the Select/Deselect All Items functionality actually work. Let’s take a look at the following event handler code for the header CheckBox:

```
private void CheckAll_Checked(object sender, RoutedEventArgs e)
{
    foreach (FoodLogEntry entry in context.FoodLogEntries)
    {
        FoodLogGrid.SelectedItem = entry;
        CheckBox selectItem = FoodLogGrid.Columns[FoodLogGrid.Columns.Count -
            1].GetCellContent(FoodLogGrid.SelectedItem) as CheckBox;
        if (selectItem != null)
            selectItem.IsChecked = (sender as CheckBox).IsChecked;
    }
}
```

Code snippet FoodLog.xaml.cs