reusing cell objects there would potentially be hundreds (or thousands) created if you scrolled through a very long list — your application would slow down and possibly run out of memory.

The iPhone OS provides a neat solution to this problem that resembles the VirtualizingStackPanel familiar to .NET/WPF developers. When a row moves offscreen, the view object for that row is placed in a queue for reuse, and a method is provided by UITableView to look for objects in this queue before creating new ones. An improved GetCell method that uses this approach is shown in the following code:

```
public override UITableViewCell GetCell
(UITableView tableView, NSIndexPath indexPath)
{
    UITableViewCell cell = tableView.DequeueReusableCell("mycell");
    if (cell == null)
    { // none to re-use, create a new object
        cell = new UITableViewCell (UITableViewCellStyle.Value1,"mycell");
    }
    Element display = sectionElements[indexPath.Section][indexPath.Row];
    cell.TextLabel.Text = display.Symbol;
    return cell;
}
```

The DequeueReusableCell method asks the table if there are any spare UITableViewCell objects that can be reused, and returns null if none are available. In that case your code creates a new UITableViewCell object and returns it at the end of the method (and ultimately back into the queue if it is scrolled off-screen).

The "mycell" parameter is used to distinguish between cell layouts that can be re-used interchangeably. Because this example only has one cell layout, you pass the same string into the UITableViewCell constructor and DequeueReusableCell. The Messages application uses a table to display each conversation with grey and green “speech bubble” cells that would need different identifiers because you obviously can’t re-use a green cell when you need a grey one. In that case you would probably check the contents of indexPath first to determine what type of cell is required and potentially dequeue or instantiate different UITableViewCell implementations with "greycell" or "greencell" identifiers. The actual strings you choose are not important; all that matters is different cell layouts have different identifiers.

To demonstrate DequeueReusableCell and grouping/indexing the next few examples use a collection of Elements (too long to reprint here) that is included in the code download for this chapter (folder Tables03). The initialization of the collection starts like this:

```
elements = new List<Element>()
new Element(Name="hydrogen",Number="1",Symbol="H", Family="Hydrogen"),
new Element(Name="helium", Number="2",Symbol="He",Family="Noble gas"),
// etc...
```

In most cases the data you present in a table will be a single flat structure like this list of Elements. Using the grouping functionality of the UITableView requires you to restructure your data so that your UITableViewSource delegate can tell the table how many groups to display and how many items are in each group.

Figure 6-5 shows the difference between a data structure used for the plain and grouped tables. For the previous examples a simple array is sufficient to display a table because there is an