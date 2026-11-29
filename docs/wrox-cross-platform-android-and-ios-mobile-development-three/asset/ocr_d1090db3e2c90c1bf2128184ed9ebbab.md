# LISTING 6-4: Tables05\RootViewController.xib.cs

```
partial class RootViewController : UITableViewController
{ // constructor required to create class
public RootViewController (IntPtr handle) : base(handle) {}
public override void ViewDidLoad ()
{
    Title = "Colors"; // appears at top of screen
    colors = new List<MyColor>
    {
        new MyColor(Name="Red",Hex="#FF0000",Group="Primary"),
        // etc...
    };
    groups = (from c in colors
        select c.Group).Distinct().ToList();
    this.TableView.Source = new DataSource (this, groups);
}
private List<MyColor> colors;
private List<string> groups;
class DataSource : UITableViewSource
{
    RootViewController controller;
    List<string> rows;
    public DataSource (RootViewController controller, List<string> data)
    {
        this.controller = controller;
        rows = data;
    }
    public override int RowsInSection (UITableView tableview, int section)
    {
        return rows.Count;
    }
    public override UITableViewCell GetCell
    (UITableView tableView, MonoTouch.Foundation.NSIndexPath indexPath)
    {
        string cellIdentifier = "Cell";
        var cell = tableView.DequeueReusableCell (cellIdentifier);
        if (cell == null)
        {
            cell = new UITableViewCell
            (UITableViewCellStyle.Default, cellIdentifier);
        }
        cell.TextLabel.Text = rows[indexPath.Row];
        return cell;
    }
    // TODO: Add RowSelected method after creating 2nd level
}
```

The application will now show a list of color groups in a table, but notice there is a //TODO: placeholder where the RowSelected method should be. First you need to create the next level of the navigation hierarchy.