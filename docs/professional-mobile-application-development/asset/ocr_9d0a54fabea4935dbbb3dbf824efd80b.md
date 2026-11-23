For the table view to know how many rows it needs to select, you must implement the RowsInSection method. In this case, you just return the count of the number of items in the list object, which is the list of strings that you populated when the view loaded:

```
```csharp
public override int RowsInSection (UITableView tableview, int section)
{
    return list.Count;
}
```
```

The magic really happens in the GetCell method. This method is called for the number of times that was returned in the RowsInSection. In your code, create a new cell, get the data for the correct position in the list object, and then return the cell you created, which will be added to the table:

```
```csharp
public override UITableViewCell GetCell (UITableView tableview, NSIndexPath indexPath)
{
    UITableViewCell cell = tableView.DequeueReusableCell (kCellIdentifier);

    if (cell == null)
    {
        cell = new UITableViewCell (UITableViewCellStyle.Default, kCellIdentifier);
    }

    cell.TextLabel.Text = list[indexPath.Row];

    return cell;
}
```
```

When complete, the TableViewDataSource class contains two methods and one constructor:

```
```csharp
private class TableViewDataSource : UITableViewDataSource
{
    static NSString kCellIdentifier = new NSString ("DerbyName");
    private List<string> list;

    public TableViewDataSource (List<string> list)
    {
        this.list = list;
    }

    public override int RowsInSection (UITableView tableview, int section)
    {
        return list.Count;
    }

    public override UITableViewCell GetCell (UITableView tableview,
        NSIndexPath indexPath)
    {
        UITableViewCell cell = tableView.DequeueReusableCell (kCellIdentifier);

        if (cell == null)
        {
            cell = new UITableViewCell (
                UITableViewCellStyle.Default,
                kCellIdentifier);
        }
```
```