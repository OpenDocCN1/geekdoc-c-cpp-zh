The new solution will already have some of the required classes included as shown in Figure 6-11.

MainWindow.xib already contains a UINavigationController, UINavigationBar, a class called RootViewController, and a UINavigationItem, as shown in Figure 6-12. None of these classes requires any change in Interface Builder — if you click the Navigation Controller, the designer shows the navigation bar along the top of the window and the content area with a message Loaded from “RootViewController” (as in Figure 6-12).

![](bbox=[0.69, 0.1, 0.97, 0.23])

# FIGURE 6-11

![](bbox=[0.09, 0.29, 0.67, 0.64])

# FIGURE 6-12

Figure 6-12 also shows if you click the App Delegate two outlets are already defined in the Connections Inspector: window and navigationController. These two objects are already referenced in FinishedLaunching and allow the window to reference the navigation controller and — if you start/debug the application now — display an empty table.

```
public override bool FinishedLaunching
(UIApplication app, NSDictionary options)
{
    window.AddSubview (navigationController.View);
    window.MakeKeyAndVisible ();
    return true;
}
```

To get the first table view working you need to “finish” the RootViewController provided by the template. Nothing needs to be edited in Interface Builder — RootViewController.xib already contains a UITableView — but you need to provide the UITableViewSource implementation so it has some data to display. The code is shown in Listing 6-4, and should look very familiar. The only new code is Title = "Colors";, which appears in the navigation bar at the top of the screen.