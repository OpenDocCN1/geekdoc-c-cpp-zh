
![](img/48bd489c833bd759ce4dd6ba5f9656fe_242_0.png)

### FIGURE 5-7

Perhaps it's nitpicking, but I would prefer that the checkbox column reside all the way to the right of the DataGrid and that the food name column be expanded to fill up the rest of the remaining empty space. Now you can, of course, change the column widths to fixed-width values or even use one of the predefined DataGridLength constants, as shown in Table 5-4.

### TABLE 5-4: DataGridLength Values

| VALUE | MEANING |
| :--- | :--- |
| Auto | DataGrid handles sizing of column width. |
| SizeToCells | Column will be same width as largest cell value. |
| SizeToHeader | Column will be same width as column header value. |

Although having these options is great, it won't accomplish the goal of expanding the food name column to use up all available space. What would be ideal here is to be able to define column widths using star sizing like the regular Grid control. However, that is currently not an option available in Silverlight so you have to come up with something else. In order to accomplish this, you can add a new static helper class to the utility folder in the Silverlight project called DataGridHelper. The following code shows the ResizeGrid method that you will use throughout FitnessTrackerPlus to ensure that the CheckBox columns on DataGrid controls are aligned all the way to the right and that the column index passed into the ResizeGrid method is expanded to utilize all the remaining space.

```
using System.Windows.Controls;

namespace FitnessTrackerPlus.Utility
{
    public static class DataGridHelper
    {
        public static void ResizeGrid(int column_index,
            DataGrid grid)
        {
            double consumedWidth = 0;
            double availableWidth = 0;

            foreach (DataGridColumn column in grid.Columns)
                consumedWidth += column.ActualWidth;

            availableWidth = (grid.ActualWidth -
                consumedWidth) - 5;

            // Expand the specified column to use up
            // all remaining width
            // Subtract 5 from available width to
            // avoid enabling horizontal scrollbar
            if (availableWidth > 0)
            {
                grid.Columns[column_index].Width = new
                    DataGridLength(availableWidth +
                    grid.Columns[column_index].Width.Value);
                grid.UpdateLayout();
            }
        }
    }
}
```

Code snippet DataGridHelper

In order to make use of this method you should add an event handler to the LayoutUpdated event on the DataGrid like this:

```
FoodLogGrid.LayoutUpdated += (se, ev) =>
{
    DataGridHelper.ResizeGrid(0, FoodLogGrid);
};
```

Code snippet FoodLog.xaml.cs

Because the food name column is the first column in the DataGrid, you just pass in the index value of zero along with the DataGrid itself. The DataGrid LayoutUpdated event fires whenever a new log entry is created, updated, or deleted from the underlying data source. You also will get the event to fire by resizing the browser window, which ensures that as the DataGrid expands to fill up the available space in the DockPanel control; the column sizes will also be corrected. Figure 5-8 shows the updated DataGrid with the columns correctly sized and arranged by the ResizeGrid method.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_244_0.png)

## Adding Code to Select or Deselect All Rows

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

As you can see, the easiest way to achieve this is to loop through all of the FoodLogEntry entities that are currently loaded in the FoodContext object and make use of the GetCellContent call to retrieve the CheckBox control for each row in the DataGrid and set the IsChecked property accordingly. It would be great if there were a Rows collection object for the DataGrid similar to the one found in the ASP.NET DataGrid control that you could iterate over but there is no such property in the Silverlight version of the DataGrid. Instead you have to iterate through the collection that is bound to the ItemsSource property of the DataGrid. You can then access individual rows by using individual items from the ItemsSource. In order to delete the selected items from the DataGrid you will need to make use of similar code. You will want to handle the item deletion code in the Click event of the delete selected items Button control. The following is the code for the Click event:

```
private void DeletedSelected_Click(object sender, RoutedEventArgs e)
{
    List<FoodLogEntry> entries = new List<FoodLogEntry>();
    ProgressBar.Visibility = Visibility.Visible;

    foreach (FoodLogEntry entry in context.FoodLogEntries)
    {
        FoodLogGrid.SelectedItem = entry;

        CheckBox selectItem = FoodLogGrid.Columns[FoodLogGrid.Columns.Count -
        1].GetCellContent(FoodLogGrid.SelectedItem) as CheckBox;

        if (selectItem != null)
        {
            if (selectItem.IsChecked == true)
                entries.Add(entry);
        }
    }

    foreach (FoodLogEntry entry in entries)
    {
        context.FoodLogEntries.Remove(entry);
    }

    context.SubmitChanges(EntriesRemoved =>
    {
        ProgressBar.Visibility = Visibility.Collapsed;
    }, null);
}
```

Code snippet FoodLog.xaml.cs

The only major difference in this code is that you need to create a temporary list of selected food log entries and delete them from the FoodContext outside of the main for each loop. If you attempt to remove the items inside the loop, an exception is thrown because you are essentially modifying the items in the collection while enumerating them—which never turns out well. After removing all of the selected items, a call to SubmitChanges takes care of deleting the entries from the database and refreshing the DataGrid control to reflect the changes to the collection.

## Supporting the Right-Click Context Menu

With the code to delete all selected entries finished you can now turn your attention to displaying and handling the DataGrid right-click context menu, which also lets users delete selected entries. In previous versions of Silverlight, when users performed a right mouse click, all they would see is the Silverlight option that showed the About Silverlight windows as shown in Figure 5-9.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_246_0.png)

### FIGURE 5-9

Unfortunately, this makes it impossible to provide users with the traditional context menu behavior to which they've become accustomed in rich, thick client applications. With Silverlight 4, however, this is no longer a limitation and all controls now have corresponding MouseRightButtonDown and MouseRightButtonUp events.

To get started displaying the context menu from the FoodLog.xaml page, you first need to handle both of the events on the dataGrid control. In the constructor just add the following code:

```
FoodLogGrid.MouseRightButtonDown += (se, ev) => { ev.Handled = true; };
FoodLogGrid.MouseRightButtonUp += new MouseButtonEventHandler(FoodLogGrid_MouseRightButtonUp);
```

In the case of the MouseRightButtonDown event handler you need to set ev.Handled to true and that's all. What this does is tell the Silverlight runtime that you are handling the right mouse click and Silverlight should not display the default context menu. Next, you need to add a handler for the MouseRightButtonUp event. In the following code, the Border control has its Margin property set in relation to the Canvas parent control. This is done using the coordinates passed from the MouseButtonEventArgs parameter. Once the Margin is set the Visibility is toggled and the context menu will appear to users.
