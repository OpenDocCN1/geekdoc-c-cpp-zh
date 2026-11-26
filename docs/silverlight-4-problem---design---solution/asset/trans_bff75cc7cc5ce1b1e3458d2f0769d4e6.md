

![](img/48bd489c833bd759ce4dd6ba5f9656fe_242_0.png)

### 图 5-7

也许这是小题大做，但我更希望复选框列位于 DataGrid 的最右侧，并且食品名称列能够扩展以填充剩余的所有空白空间。当然，你现在可以将列宽更改为固定宽度值，甚至使用预定义的 DataGridLength 常量之一，如表 5-4 所示。

### 表 5-4: DataGridLength 值

| 值 | 含义 |
| :--- | :--- |
| Auto | DataGrid 处理列宽的大小调整。 |
| SizeToCells | 列宽将与最大单元格值相同。 |
| SizeToHeader | 列宽将与列标题值相同。 |

虽然有这些选项很棒，但它们无法实现扩展食品名称列以占用所有可用空间的目标。理想情况下，这里应该能够使用星号大小调整（star sizing）来定义列宽，就像常规 Grid 控件一样。然而，Silverlight 中目前没有此选项，因此你需要想出其他方法。为了实现此目标，你可以在 Silverlight 项目的 utility 文件夹中添加一个名为 DataGridHelper 的新静态帮助器类。以下代码显示了 ResizeGrid 方法，你将在整个 FitnessTrackerPlus 中使用它，以确保 DataGrid 控件上的 CheckBox 列完全对齐到最右侧，并且传递给 ResizeGrid 方法的列索引会被扩展以利用所有剩余空间。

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

代码片段 DataGridHelper

要使用此方法，你应该在 DataGrid 上为 LayoutUpdated 事件添加一个事件处理程序，如下所示：

```
FoodLogGrid.LayoutUpdated += (se, ev) =>
{
    DataGridHelper.ResizeGrid(0, FoodLogGrid);
};
```

代码片段 FoodLog.xaml.cs

因为食品名称列是 DataGrid 中的第一列，你只需传入索引值为零以及 DataGrid 本身。每当从底层数据源创建、更新或删除新日志条目时，DataGrid 的 LayoutUpdated 事件都会触发。调整浏览器窗口大小也会触发该事件，这确保了当 DataGrid 扩展以填充 DockPanel 控件中的可用空间时，列大小也会得到纠正。图 5-8 显示了由 ResizeGrid 方法正确调整大小和排列的更新后的 DataGrid。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_244_0.png)

## 添加代码以选择或取消选择所有行

在设计 DataGrid 时，你为每一行添加了 CheckBox 控件，包括列标题的 CheckBox 列，其意图是点击列标题的 CheckBox 即可选择/取消选择 DataGrid 中的所有行。你在自定义标题样式中为 Checked 和 Unchecked 事件声明了一个通用事件处理程序。现在是时候查看使“全选/取消全选所有项”功能实际工作的代码了。让我们来看看标题 CheckBox 的以下事件处理程序代码：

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

代码片段 FoodLog.xaml.cs

如你所见，实现此功能最简单的方法是遍历 FoodContext 对象中当前加载的所有 FoodLogEntry 实体，并利用 GetCellContent 调用检索 DataGrid 中每一行的 CheckBox 控件，并相应地设置 IsChecked 属性。如果 DataGrid 有一个类似于 ASP.NET DataGrid 控件中所发现的 Rows 集合对象供你遍历就好了，但 Silverlight 版本的 DataGrid 中没有此类属性。相反，你必须遍历绑定到 DataGrid ItemsSource 属性的集合。然后，你可以通过使用 ItemsSource 中的单个项来访问各个行。为了从 DataGrid 中删除选定的项，你需要使用类似的代码。你希望在删除选定项按钮控件的 Click 事件中处理项删除代码。以下是 Click 事件的代码：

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

代码片段 FoodLog.xaml.cs

此代码中唯一的主要区别是，你需要创建一个选定的食品日志条目临时列表，并在主 foreach 循环之外从 FoodContext 中删除它们。如果你尝试在循环内部删除项，将会抛出异常，因为你实际上是在枚举集合的同时修改了集合中的项——这从来都不会有好结果。删除所有选定的项后，调用 SubmitChanges 将负责从数据库中删除条目并刷新 DataGrid 控件以反映集合的变化。

## 支持右键单击上下文菜单

完成删除所有选定条目的代码后，你现在可以将注意力转向显示和处理 DataGrid 右键单击上下文菜单，该菜单还允许用户删除选定的条目。在早期版本的 Silverlight 中，当用户执行右键单击时，他们看到的只有显示“关于 Silverlight”窗口的 Silverlight 选项，如图 5-9 所示。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_246_0.png)

### 图 5-9

不幸的是，这使得无法为用户提供他们在富客户端应用程序中已经习惯的传统上下文菜单行为。然而，随着 Silverlight 4 的推出，这不再是限制，所有控件现在都有相应的 MouseRightButtonDown 和 MouseRightButtonUp 事件。

要开始从 FoodLog.xaml 页面显示上下文菜单，你首先需要处理 dataGrid 控件上的这两个事件。在构造函数中只需添加以下代码：

```
FoodLogGrid.MouseRightButtonDown += (se, ev) => { ev.Handled = true; };
FoodLogGrid.MouseRightButtonUp += new MouseButtonEventHandler(FoodLogGrid_MouseRightButtonUp);
```

在 MouseRightButtonDown 事件处理程序中，你需要将 ev.Handled 设置为 true，仅此而已。这会告诉 Silverlight 运行时你正在处理右键单击，Silverlight 不应显示默认上下文菜单。接下来，你需要为 MouseRightButtonUp 事件添加处理程序。在以下代码中，Border 控件的 Margin 属性相对于 Canvas 父控件进行设置。这是使用从 MouseButtonEventArgs 参数传递的坐标完成的。设置 Margin 后，Visibility 会被切换，上下文菜单将出现在用户面前。

