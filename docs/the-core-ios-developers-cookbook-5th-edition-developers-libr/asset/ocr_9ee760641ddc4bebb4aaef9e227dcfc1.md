# Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/ iOS-7-Cookbook and go to the folder for Chapter 10.

# Recipe: Custom Item Menus

Collection views support menus like the one shown in Figure 10-10, using a standard tap-and-hold gesture. The menu provides copy, paste, and paste actions by default. These default actions can be filtered out and custom actions added to build a menu like the one shown.

Menu support is provided through three delegate methods on UICollectionView:

+   collectionView:shouldShowMenuForItemAtIndexPath:—Determines whether an item at the specified index path should show a menu.

+   collectionView:canPerformAction:forItemAtIndexPath:withSender:—Confirms that the delegate can perform the specified action on the item at the index path. This delegate method can be used to filter out unwanted default actions: copy, copy, and paste.

+   collectionView:performAction:forItemAtIndexPath:withSender:—Tells the delegate to perform the specified action on the item at the index path.

In addition to returning YES for the first two items and handling the action delegate method, your collection view must be able to become a first responder:

```
- (BOOL)canBecomeFirstResponder
{
    return YES;
}
```

Once you carefully meet all these requirements, a menu appears when the user taps and holds on a collection view item.

# Double-Tap Alternative

Instead of implementing the long-tap gesture menu provided by UICollectionView, Recipe 10-9 creates a custom cell class and adds a double-tap gesture recognizer. When activated, the callback sets the cell as the first responder and presents a standard menu.

Recipe 10-9 shows the relevant details. The cell subclass declares that it can become the first responder, a necessary precondition for presenting menus. It sets the menu items it wants to work with and then adds the canPerformAction:withSender: support that confirms each item’s appearance. Figure 10-10 displays the menu created by this code.