To check an item, use the UITableViewCellAccessoryCheckmark accessory type. Unchecked items use the UITableViewCellAccessoryNone variation. You set these by assigning the cell’s accessoryType property.

Cells have no “memory” to speak of other than their last presentation state. They do not know how an application last used them. They are views and nothing more. Therefore, if you reuse cells without tying those cells to some sort of data model, you can end up with unexpected and unintentional results. This is a natural consequence of the MVC design paradigm.

Consider the following scenario. Say you create a series of cells, each of which owns a toggle switch. Users can interact with that switch and change its value. A cell that scrolls offscreen, landing on the reuse queue, could therefore show an already toggled state for a table element the user hasn’t yet touched.

To fix this problem, always check your cell state against a stored model and fully configure your cell in cellForRowAtIndexPath:. This keeps the view consistent with your application data and avoids lingering “dirty” state from the cell’s last use. It’s the cell that’s being toggled, not the logical item associated with the cell. Reused cells may remain checked or unchecked at next use, so always set the accessory to match the model state, not the cell state.

Recipe 9-2 builds a simple state dictionary to store the on/off state for each index path. Its data source returns cells initialized to match that dictionary. You can easily expand this recipe to store its state to user defaults so it persists between runs. This simple-to-add enhancement is left as an exercise for the reader.

# Recipe 9-2 Accessory Views and Stored State

```
// Return a cell populated with data model state for the index path
// (UITableViewCell * )tableView: (UITableView *)aTableView
cellForRowAtIndexPath: (NSIndexPath *) *indexPath
{
    UITableViewCell *cell = [self.tableView
    dequeueReusableCellWithIdentifier:@"cell"
    forIndexPath:indexPath];

    // Cell label
    cell.textLabel.text = items[indexPath.row];
    BOOL isChecked =
    ([[NSNumber *]stateDictionary[indexPath.row]] boolValue;
    cell.accessoryType = isChecked ?
    UITableViewCellAccessoryCheckmark :
    UITableViewCellAccessoryNone;

    return cell;
}

// On selection, update the title
- (void)tableView: (UITableView *)aTableView
```