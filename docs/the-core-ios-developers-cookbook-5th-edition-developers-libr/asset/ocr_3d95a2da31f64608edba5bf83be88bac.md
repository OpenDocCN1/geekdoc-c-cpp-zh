![](bbox=[0.09, 0.08, 0.85, 0.4])

Figure 7-3 At their simplest, split view controllers consist of an organizing pane and a detail view pane. The organizing pane, which you see in this figure, is normally hidden in portrait orientation (right). Users view it via a popover accessed from a navigation bar button or invoke it with a swipe gesture.

The code in Recipe 7-3 builds three separate objects: the master and detail view controllers and the split view controller that owns the first two. The split view controller always contains two children, the master at index 0 and the detail at index 1.

You'll want to add the master and detail controllers to navigation controller shells, to provide a consistent interface. In the case of the detail controller, this provides a home for the bar button item in portrait orientation. The following method builds the two child view controllers, embeds them into navigation controllers, adds them to a view controller array, and returns a new split view controller that hosts those views:

```
-(UISplitViewController *)splitViewController
{
    // Create the navigation-embedded root (master) view
    ColorTableViewController *rootVC =
        [[ColorTableViewController alloc] init];
    rootVC.title = @"Colors"; // make sure to set the title
    UINavigationController *rootNav =
        [[UINavigationController alloc]
        initWithRootViewController:rootVC];

    // Create the navigation-run detail view
    DetailViewController *detailVC =
        [DetailViewController controller];
    UINavigationController *detailNav =

```