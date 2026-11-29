```
})
self.navigationItem.leftBarButtonItems = @[add, undo, redo];
})
```

```
// Refresh the data, update the view
- (void)refresh
{
[dataHelper fetchData];
dataHelper.fetchedResultsController.delegate = self;
[self.collectionView reloadData];
[self performSelector:@selector(setBarButtonItems)
withObject:nil afterDelay:0.0];
}
- (void)controllerDidChangeContent:
(NSFetchedResultsController *)controller
{
// Respond to data change from undo controller
// (self refresh);
}
```

```
// Add a new item
- (void)addItem
{
NSUndoManager *manager = dataHelper.context.undoManager;
[manager beginUndoGrouping];
{
Person *person = (Person *)[dataHelper newObject];
[self setupNewPerson:person];
}
[manager endUndoGrouping];
[manager setActionName:@"Add"];
[dataHelper save];
[self refresh];
}
```

```
// Delete the selected item
- (void)deleteItem
{
if ([self.collectionView indexPathsForSelectedItems.count)
return;
NSIndexPath *indexPath =
self.collectionView.indexPathsForSelectedItems[0];
NSManagedObject *object =
[dataHelper fetchedResultsController
objectAtIndexPath:indexPath];
```