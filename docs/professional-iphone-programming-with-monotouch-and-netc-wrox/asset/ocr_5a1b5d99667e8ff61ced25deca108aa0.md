Moving rows in the simulator can be a bit tricky — the Move indicator (three horizontal bars) is designed to be activated by a finger and the tiny single-pixel mouse pointer sometimes has trouble “grabbing” it. It is much easier to test on a device.

# Creating an Insert Icon

The final editing feature supported by UITableView is adding a new row. The Contacts application uses the green plus (+) icon to add new items, so you’ll put a similar option at the end of your table. Implementing the (+) row requires changes to almost every method in the `UITableViewSource` because in addition to displaying your data you must also keep track of the new non-data-related cell. Each method now contains an `if-else` clause that checks whether it is being called for a data display row or for the (+) row. The changes are described here and shown in Listing 6-7:

+   - **GetCell:** Creates two different cell styles — `Subtitle` for the data and `Value2` for the “add new” row.
+   - **EditingStyleForRow:** Sets the `Delete` style on all the data rows and the `Insert` style on the last row.
+   - **RowSelected:** If the data rows are touched, an alert is shown. However, if the (+) row is touched, `AddNewRows` is called. In a real application this might instead open a new view for data entry, but for this example you will just insert some hardcoded data.
+   - **CommitEditingStyle:** Called when an editing action is triggered — either touching the Delete button or the (+) icon. The method parameters contain which action has been requested on a specific row.

# LISTING 6-7: Tables06/RootViewController.xib.cs

```
public override UITableViewCell GetCell
(UITableView tableView, NSIndexPath indexPath)
{
    UITableViewCell cell = null;
    if (indexPath.Row < rows.Count)
    {
        // normal data
        cell = tableView.DequeueReusableCell ("Cell1");
        if (cell == null)
        {
            cell = new UITableViewCell
            (UITableViewCellStyle.Subtitle, "Cell1");
        }
        cell.TextLabel.Text = rows[indexPath.Row].Name;
        cell.DetailTextLabel.Text = rows[indexPath.Row].Hex;
    }
    else
    {
        // the ‘(+)’ add new cell
        cell = tableView.DequeueReusableCell ("Cell2");
        if (cell == null)
```