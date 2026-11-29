The following deletion code retrieves the currently selected item, deletes it, and selects the next item. Then it enables or disables the Add and Delete buttons, depending on how many items are currently onscreen:

```
-(void)delete
{
    if ([count] return;

    // Decrement the number of onscreen items
    count--;

    // Determine which item to delete
    NSArray *selectedItems =
    [self.collectionView indexPathsForSelectedItems];
    NSInteger itemNumber = selectedItems.count ?
    ([NSIndexPath *]selectedItems[0]).item : 0;

    NSIndexPath *itemPath =
    [NSIndexPath indexPathForItem:itemNumber inSection:0];

    // Perform deletion
    [self.collectionView performBatchUpdates:^{
        [self.collectionView deleteItemsAtIndexPaths:@[itemPath]];
    } completion:^(BOOL done] {
        if ([count] {
            [self.collectionView selectItemAtIndexPath:
            [NSIndexPath indexPathForItem:
            MAX(0, itemNumber - 1) inSection:0]
            animated:NO
            scrollPosition:UICollectionViewScrollPositionNone];
            self.navigationItem.rightBarButtonItem.enabled =
            ([count > 0];
            self.navigationItem.leftBarButtonItem.enabled =
            ([count < 18]IPAD ? 20 : 8]);
        }
    });
}
```

In the real world, there are very few use cases for adding and deleting interchangeable views, but there are many use cases for views that have meaning. These changes provide a more solid jumping-off point for extending this recipe to practical applications.

# The Layout

Figure 10-8 shows the layout that Recipe 10-6 builds. As users add new items, the circle grows more crowded, up to a maximum count of 20 items on the iPad and 8 on the iPhone. You can easily modify these limits in the add and delete methods to match the view sizes for your particular application.