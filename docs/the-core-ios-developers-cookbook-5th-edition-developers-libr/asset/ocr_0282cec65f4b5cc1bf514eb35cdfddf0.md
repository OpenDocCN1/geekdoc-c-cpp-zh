Upon receiving that callback, it posts a notification (for example, the custom kDocumentChanged, in the kqueueFired method) and continues watching for new events. This all runs in the primary run loop on the main thread, so the GUI can respond and update itself upon receiving the notification.

The following snippet demonstrates how you might use Recipe 11-3’s watcher to update a file list in your GUI. Whenever the contents change, an update notification allows the app to refresh those directory contents listings:

```
- (void)scanDocuments
{
NSString *path = NSHomeDirectory()
stringByAppendingPathComponent:@”Documents”];
items = [NSFileManager defaultManager]
contentsOfDirectoryAtPath:path error:nil];
[self.tableView reloadData];
}
```

```
- (void)viewDidLoad
{
[super viewDidLoad];
[self.tableView registerClass:[UITableViewCell class]
forCellReuseIdentifier:@”cell”];
[self scanDocuments];
// React to content changes
[[NSNotificationCenter defaultCenter]
addObserverForName:kDocumentChanged
object:nil queue:[NSOperationQueue mainQueue]
usingBlock:^ (NSNotification *notification) {
[self scanDocuments];
}];
// Start the watcher
NSString *path = NSHomeDirectory()
stringByAppendingPathComponent:@”Documents”];
helper = [DocWatchHelper watcherForPath:path];
}
```

Test this recipe by connecting a device to iTunes. Add and remove items using the iTunes App tab interface. The device’s onboard file list updates to reflect those changes in real time.

There are some cautions to be aware of when using Recipe 11-3. First, for larger documents, you shouldn’t be reading the file immediately after you’re notified of their creation. You might want to poll file sizes to determine that data has stopped being written. Second, iTunes File Sharing transfer can, upon occasion, stall. Code accordingly.