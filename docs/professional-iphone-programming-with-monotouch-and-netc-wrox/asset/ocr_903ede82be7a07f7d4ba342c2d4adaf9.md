| ANIMATION | BEHAVIOR (FOR INSERTION AND DELETION) |
| :--- | :--- |
| None | No animation |
| Fade | Cell fades in or out |
| Right | Slides in from or out to the right |
| Left | Slides in from or out to the left |
| Top | Slides down from or up toward the top |
| Bottom | Slides up from or down to the bottom |

# Enabling Edit “Mode”

The UITableView also provides a more obvious editing UI, which is enabled with the SetEditing method. This mode uses a red stop-sign switch in each row, which causes the Delete button to appear. Most applications provide an Edit button to show these switches, and UINavigationController makes it easy to add a button as shown in the following code. ViewDidLoad creates two buttons with slightly different appearances, and clicked toggles the Editing mode and displays the appropriate button.

```
public override void ViewDidLoad ()
{
    // ... initialization code here ...
    editButton = new UIBarButtonItem
    ("Edit", UIBarButtonItemStyle.Bordered, clicked);
    doneButton = new UIBarButtonItem
    ("Done", UIBarButtonItemStyle.Done, Clicked);
    NavigationItem.RightBarButtonItem = editButton;
    TableView.Source = new DataSource (this, colors);
}
void clicked (object sender, EventArgs ea)
{
    if (TableView.Editing)
    {
        // toggle off, show edit
        TableView.SetEditing (false, true);
        NavigationItem.RightBarButtonItem = editButton;
    }
    else
    {
        // toggle on, show done
        TableView.SetEditing (true, true);
        NavigationItem.RightBarButtonItem = doneButton;
    }
}
```

After SetEditing is called the table will normally display both delete and move visual cues. CanMoveRow is called for each row to determine whether it can be moved — if you don’t want to support re-ordering (as shown in Figure 6-14), return false.

```
class DataSource : UITableViewSource
{
    // ... other methods here ...
```