
{ colorsViewController, true);
tableView.DeselectRow(indexPath, true);
}

> DeselectRow() is called to remove the blue selection indicator from this table. If DeselectRow isn't called and the user returns to this table (using the Back functionality of the navigation controller, the row will still appear selected — not the expected behavior for iPhone OS applications.

Running the application now will display a two-level hierarchy that you can easily navigate by touching the rows and the Back button provided by the navigation controller.

## Creating Static Row Content

The final step in this example is a different kind of table — a “detail view” using table cells — for the third level of the hierarchy. Create another New File in MonoDevelop and select the View Interface Definition with Controller to add ColorsTableViewController. Then double-click to open it in Interface Builder. These will be the most involved Interface Builder steps in this chapter — a snapshot is shown in Figure 6-13 and the detailed instructions follow. The goal is to create a table and the cells it will use in a single XIB file to be wired up in a GetCell method using hardcoded references to the outlets you create.

![](img/8b5a616556444d23bb432b7d662a9d57_156_0.png)

```
public partial class SingleColorTableViewController : UITableViewController
{
    public SingleColorTableViewController() : base ()
    {
        public SingleColorTableViewController(MyColor data)
        {
            // loads from XIB via base, then sets DataSource
            this.TableView.Source = new DataSource(this, data);
            this.TableView.AllowsSelection = false;
        }
        class DataSource : UITableViewSource
        {
            public DataSource
            (SingleColorTableViewController controller, MyColor data)
            {
                this.controller = controller;
                row = data;
            }
            SingleColorTableViewController controller;
            MyColor row;
            public override int NumberOfSections (UITableView tableView)
            {

```

To create this table and its cells:

- 1. Delete the `UITableView` from the XIB.
- 2. Drag a `UITableView` from the Objects Library into the XIB.
- 3. Click the table view and change its style to `Grouped` in the Attributes Inspector.
- 4. Drag three `UITableViewCells` from the Objects Library into the XIB. Click each and give them a name (`CellGroup`, `CellHex`, and `CellName`).
- 5. Open all three cells and drag a `UILabel` into each one. Apply some formatting (for example, italics or grey color) to each one to distinguish them.
- 6. Select the `SingleColorTableViewController` in the Classes Library and add the following outlets: `CellGroup`, `CellHex`, `CellName`, `LabelGroup`, `LabelHex`, `LabelName`.
- 7. Select `File's Owner` in the XIB and in the Connections Inspector connect the cell and label outlets.

The code for this table is shown in Listing 6-6. It has the same structure as the previous `UITableViewController`s; however, there is an important difference: Most of the `UITableViewSource` methods are hardcoded to reflect a specific layout of cells and data. The `NumberOfSections` and `RowsInSection` both return numbers to show a very specific design. `GetCell` is even more unusual — there is no object instantiation, and there are no `DequeueReusableCell` calls. Instead you reference the labels and cells directly from the XIB via the outlets. In previous examples you used `UITableView` to present a list of data where each cell uses the same layout to display a row of data. This code does the opposite: Each cell can have a totally different layout — they can be designed independently in Interface Builder and can display different pieces of data.

```
LISTING 6-6: Tables05/SingleColorTableViewController.xib.cs

public partial class SingleColorTableViewController : UITableViewController
{
    public SingleColorTableViewController() : base ()
    {
        public SingleColorTableViewController(MyColor data)
        {
            // loads from XIB via base, then sets DataSource
            this.TableView.Source = new DataSource(this, data);
            this.TableView.AllowsSelection = false;
        }
        class DataSource : UITableViewSource
        {
            public DataSource
            (SingleColorTableViewController controller, MyColor data)
            {
                this.controller = controller;
                row = data;
            }
            SingleColorTableViewController controller;
            MyColor row;
            public override int NumberOfSections (UITableView tableView)
            {
                return 2; // yes, hardcoding to reflect the layout we want
            }
            public override int RowsInSection (UITableView tableview, int section)
            {
                // more hardcoding to break the cells into sections
                if (section == 0)
                    return 1;
                else
                    return 2;
            }
            public override UITableViewCell GetCell
                (UITableView tableView, NSIndexPath indexPath)
            {
                // even more hardcoding to layout correctly
                // (indexPath.Section == 0)
                {
                    controller.LabelName.Text = row.Name;
                    return controller.CellName;
                }
                else // Section == 1
                {
                    if (indexPath.Row == 0)
                    {
                        controller.LabelHex.Text = row.Hex;
                        return controller.CellHex;
                    }
                    else
                    {
                        controller.LabelGroup.Text = row.Group;
                        return controller.CellGroup;
                    }
                }
            }
```

Download from Wow! eBook <www.wowebook.com>

Now you can implement the final RowSelected method in the ColorsTableViewController.xib.cs from Listing 6-5. When a row is selected, you create an instance of the “single color view,” passing in the object to display (rows[indexPath.Row]) — all the work wiring up the objects properties to the UILabels is done in GetCell. The next line sets the Title, and then you push the view (which displays it) and deselect the row.

```
// for Listing 6-5 ColorsViewController.xib.cs
public override void RowSelected (UITableView tableView, NSIndexPath indexPath)
{
    var single = new SingleColorTableViewController (rows[indexPath.Row]);
    single.Title = rows[indexPath.Row].Name;
    controller.NavigationController.PushViewController (single, true);
    tableView.DeselectRow (indexPath, true);
}
```

Now you have a complete three-level navigation hierarchy (refer back to Figure 6-10) managed by a UINavigationController. Using the built-in navigation controller provides a simple way to navigate back and forth between views, operating like a stack where new windows are pushed to the top and when going back they are popped off. This example uses tables and RowSelected for every navigation action. However, NavigationController.PushViewController could also be called from within a UIButton.TouchDown event or other control depending on your requirements.

## EDITING TABLE ROWS

Another of the UITableView's features is the built-in editing; deleting cells, re-ordering cells, and providing a consistent user interface to add new rows. Each of these elements can be individually enabled with the implementation of methods on the UITableViewSource delegate class.

Once again you will start with the Colors list for this example. The code for Tables06 is in the download for this chapter.

### Adding Swipe to Delete

The simplest editing function to implement is _swipe and delete_. There is no visual indicator on the table that any editing functionality is enabled, but if the user swipes across the row a Delete button appears. Touching the button immediately deletes the row. The following three methods are used by the `UITableViewSource` subclass to enable this functionality:

- CanEditRow: This method is called when the table is being rendered so that it can respond to “editing input” (such as a swipe). `indexPath` is a parameter, so the response can be changed for each row. However, for this example it is hardcoded `true`. Every row in the table will respond to the swipe gesture and display a Delete button.

- CommitEditingStyle: Called when “editing” takes place. Because only Delete is functional in this simple example, the code shows only how Delete works. First delete the data from the underlying data structure (`rows.RemoveAt` is called in this case) and then call `DeleteRows` on the table to remove the corresponding cell from the table.

- TitleForDeleteConfirmation: Optional customization of the text in the button.

```
public override int RowsInSection (UITableView tableview, int section)
{
    return rows.Count;
}
public override bool CanEditRow (UITableView tableView,
    MonoTouch.Foundation.NSIndexPath indexPath)
{
    return true;
}
// Override to support editing the table view.
public override void CommitEditingStyle (UITableView tableView,
    UITableViewCellEditingStyle editingStyle, NSIndexPath indexPath)
{
    rows.RemoveAt(indexPath.Row);
    tableView.DeleteRows (
    new NSIndexPath[] { indexPath }, UITableViewRowAnimation.Fade);
}
public override string TitleForDeleteConfirmation
    (UITableView tableView, NSIndexPath indexPath)
{
    // // OPTIONAL: (Defaults to "Delete")
    return "Trash this";
}
```

DeleteRows takes an array of indexPaths so it knows which visual representations (cells) to animate out of the table; it also accepts a parameter to choose how to animate the deletion. The animation options are listed in Table 6-3 and apply to row insertion, which is covered later in the chapter.
