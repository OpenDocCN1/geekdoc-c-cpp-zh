```
```
// Only allow editing on the main table
- (BOOL)tableView:(UITableView *)aTableView
canEditRowAtIndexPath:(NSIndexPath *)indexPath
{
if (aTableView == searchController.searchResultsTableView) return NO;
return YES;
}
```
```

```
```
// No reordering allowed
- (BOOL)tableView:(UITableView *)tableView
canMoveRowAtIndexPath:(NSIndexPath *)indexPath
{
return NO;
}
```
```

```
```
- (void)addItem
{
// Surround the "add" functionality with undo grouping
NSUndoManager *manager = dataHelper.context.undoManager;
[manager beginUndoGrouping];
{
Person *person = (Person *)[dataHelper newObject];
[self setupNewPerson:person];
}
[manager endUndoGrouping];
[manager setActionName:@"Add"];
[dataHelper save];
}
```
```

```
```
// Handle deletions
- (void)tableView:(UITableView *)tableView
commitEditingStyle:(UITableViewCellEditingStyle)editingStyle
forRowAtIndexPath:(NSIndexPath *)indexPath
{
// delete request
if (editingStyle == UITableViewCellEditingStyleDelete)
{
NSManagedObject *object = (dataHelper.fetchedResultsController
objectAtIndexPath:indexPath);
NSUndoManager *manager = dataHelper.context.undoManager;
[manager beginUndoGrouping];
{
[dataHelper.context deleteObject:object];
}
[manager endUndoGrouping];
```
```