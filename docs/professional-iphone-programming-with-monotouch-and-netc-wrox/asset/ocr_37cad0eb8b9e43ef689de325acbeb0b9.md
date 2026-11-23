and the GetCell method uses that field to load the XIB with LoadNib(). The controller is not actually connected to the table in this case and exists solely to load its MyCell property from the XIB.

```
public override UITableViewCell GetCell
    (UITableView tableView, NSIndexPath indexPath)
{
    UITableViewCell cell = tableView.DequeueReusableCell
        ("MyCellIdentifier"); // set in XIB

    MyTableViewCell mycell = null;
    if (cell == null)
    {
        // no re-usable cell found, load new object (from XIB file)
        NSBundle.MainBundle.LoadNib("MyTableViewCell", app.myTVC, null);
        mycell = app.myTVC.MyCell;
        app.myTVC.MyCell = null;
    }
    else
    {
        mycell = (MyTableViewCell)cell;
    }

    // now we have a cell, set the display properties
    Element display = sectionElements[indexPath.Section][indexPath.Row];
    mycell.ElementName = display.Name;
    mycell.ElementSymbol = display.Symbol;
    mycell.ElementNumber = display.Number;
    mycell.ElementFamily = display.Family;

    return mycell;
}
```

The finished table with custom cells is shown in Figure 6-9.

![](bbox=[0.1, 0.58, 0.35, 0.88])

FIGURE 6-9