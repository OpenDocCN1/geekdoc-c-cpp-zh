```
public override bool CanMoveRow
(UITableView tableView, NSIndexPath indexPath)
{
    return false; // can't move (yet)
}
```

![](bbox=[0.097, 0.203, 0.646, 0.363])

# Re-Ordering Cells

Some tables do need re-ordering (such as the Stocks app), which requires the following two methods:

+   - CanMoveRow: Returns true for each row, causing the move indicator to display and the row to be movable.
+   - MoveRow: Gets passed two parameters for the old and new location of the row, making it easy to update the underlying data. The `UITableView` isn't updated because it already knows about the movement and has reflected it in the user interface (in contrast to the `DeleteRows` method, which is called on the table from `CommitEditingStyle`).

```
public override bool CanMoveRow
(UITableView tableView, NSIndexPath indexPath)
{
    // all rows are movable, always return true
    return true;
}

public override void MoveRow (UITableView tableView,
    NSIndexPath sourceIndexPath, NSIndexPath destinationIndexPath)
{
    var tempRow = rows[sourceIndexPath.Row];
    rows.Remove(tempRow); // remove it from here
    int targetRowIndex = destinationIndexPath.Row;
    rows.Insert(targetRowIndex, tempRow); // and put it here
}
```

Figure 6-15 shows a row in the process of being moved.

![](bbox=[0.626, 0.793, 0.883, 0.953])