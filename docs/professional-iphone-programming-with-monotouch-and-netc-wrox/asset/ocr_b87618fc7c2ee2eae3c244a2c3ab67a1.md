A "true" Universal App should adapt to the iPad's capabilities where appropriate. If you want to build customized layouts for each platform, either of these lines of code can help you determine whether or not the device is an iPad so you can optimize your user interface:

```
bool IsiPad = UIDevice.CurrentDevice.Model.ToLower().Contains("ipad");
```

or

```
bool IsiPad = (UIScreen.MainScreen.Bounds == new RectangleF(0, 0, 768, 1024));
```

Example iPad08 in the chapter download performs a device check in order to provide an iPad-specific user interface while continuing to work on the iPhone. The code in Listing 13-14 shows how it works:

+   - First, the table view and controller are created regardless of the device type. On the iPhone the table is the only view initially displayed, and on the iPad the table is incorporated into a split view.
+   - Then the device type is detected by comparing the `MainScreen.Bounds` property. 768x1024 means the device is an iPad.
+   - If the device is an iPhone (or iPod Touch), then a `UINavigationController` is created and added to the `window`. This then presents the table and images as a regular iPhone application.
+   - If the device is an iPad, the code creates a Toolbar to add to the `DetailViewController`, then it creates and assigns the `DetailViewController` and the `SplitViewViewController` before adding the split view to the window.

# LISTING 13-14: Optimized FinishedLaunching (iPad08/AppDelegate.cs)

```
public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    window = new UIWindow (UIScreen.MainScreen.Bounds);
    // when the table view is used regardless of which device is targetted
    tv = new UITableView ();
    tvs = new MyTableViewSource (this);
    TableView = tvs;
    TableViewController = new MyTableViewController (tv);
    TableViewController.Title = "My Photos";
    IsiPad = (UIScreen.MainScreen.Bounds == new RectangleF (0, 0, 768, 1024));
    if (IsiPad)
    {
        // iPhone - use a navigation controller
        navigationController = new UINavigationController ();
        navigationController.PushViewController (TableViewController, false);
        navigationController.TopViewController.Title = "My Photos";
        window.AddSubview (navigationController.View);
    }
    else
    {
        // iPad - use a splitview, and add a toolbar to the image view controller
```