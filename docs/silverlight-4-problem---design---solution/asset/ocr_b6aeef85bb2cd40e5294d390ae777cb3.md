ensure that the CheckBox columns on DataGrid controls are aligned all the way to the right and that the column index passed into the ResizeGrid method is expanded to utilize all the remaining space.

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

Because the food name column is the first column in the DataGrid, you just pass in the index value of zero along with the DataGrid itself. The DataGrid LayoutUpdated event fires whenever a new log entry is created, updated, or deleted from the underlying data source. You also will get the event to fire by resizing the browser window, which ensures that as the DataGrid expands to fill up the