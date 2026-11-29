```
[self.splitViewController.viewControllers lastObject];
UITableViewController *controller = [nav topViewController];
UITableViewCell *cell = [tableView cellForRowAtIndexPath:indexPath];
controller.view.backgroundColor = cell.textLabel.textColor;
}
@end
```

# Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 7.

# Recipe: Creating Universal Split View/Navigation Apps

Recipe 7-4 modifies Recipe 7-3's split view controller to provide a functionally equivalent application that runs properly on both iPhone and iPad platforms. Accomplishing this takes several steps that add to Recipe 7-3's code base. You do not have to remove functionality from the split view controller approach, but you must provide alternatives in several places.

Recipe 7-4 uses a macro to determine whether the code is being run on an iPad- or iPhone-style device. It leverages the UIKit user interface idiom as follows:

```
#define IS_IPAD (UI_USER_INTERFACE_IDIOM() == UIUserInterfaceIdiomPad)
```

This macro returns YES when the device characteristics are iPad-like rather than iPhone-like (such as on the iPhone or iPod touch). First introduced in iOS 3.2, which introduced the iPad as a new hardware platform, idioms allow you to perform runtime checks in your code to provide interface choices that fit with the deployed platform.

In an iPhone deployment, the detail view controller code remains identical to Recipe 7-3, but to be displayed, it must be pushed onto the navigation stack rather than shown side by side in a split view. The navigation controller is set up as the primary view for the application window rather than the split view. A simple check at application launch lets your code choose which approach to use:

+   - (UINavigationController *)navWithColorTableViewController
+   {
+       ColorTableViewController *rootVC =
+       [[ColorTableViewController alloc] init];
+       rootVC.title = @"Colors";
+       UINavigationController *nav = [[UINavigationController alloc]
+       initWithRootViewController:rootVC];
+       return nav;
+   }

+   - (BOOL)application:(UIApplication *)application