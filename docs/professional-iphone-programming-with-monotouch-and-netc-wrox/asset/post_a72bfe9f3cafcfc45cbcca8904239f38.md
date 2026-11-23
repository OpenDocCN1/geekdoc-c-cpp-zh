
WebBrowser.Reload();
};
StopButton.Clicked += delegate
{
    WebBrowser.StopLoading();
};

## UITabBarController

The most obvious example of the tab bar is the iPod application (shown in Figure 4-17) with tabs for Artists, Albums, Videos, and more.

Recall the mention of the UIViewController’s ViewWillAppear and ViewWillDisappear methods — each time the user touches a tab, the current tab’s ViewWillDisappear method is called, and then the chosen tab’s ViewWillAppear method is called. As the user navigates around the tab views, these two methods are called so that your views can respond to being hidden and shown.

## Simple TabBar

The first UITabBarController example uses Interface Builder to construct the tabs and their contents. This is an easy way to build your user interface but requires some care because the XIB filenames for each tab are entered into the Attributes Inspector, so you must ensure they match the files themselves. The other problem is that Interface Builder currently doesn’t show custom tab images on the design surface.

The MonoDevelop solution and the Interface Builder MainWindow.xib from TabBar01 in the code download are shown in Figure 4-18.

![](img/8b5a616556444d23bb432b7d662a9d57_105_0.png)

![](img/8b5a616556444d23bb432b7d662a9d57_105_1.png)

The following steps were required to create this project:

- MainWindow.xib was created as part of the MonoDevelop solution and opened in Interface Builder.
- A UITabBarController (the orange-circled icon in the Library window) was dragged onto the MainWindow.xib window (not onto the “window” design surface). This automatically creates the Tab Bar and two Tab Bar Items hierarchy that are shown in Figure 4-18.
- In MonoDevelop you add two View Interface Definition with Controller XIBs: MyScrollViewController and MyTextViewController.
- Back in Interface Builder you then hook up the tabs to the new XIB files. For each tab:
- Click once on the tab to set the XIB name and class name in the Attributes and Identity Inspectors, respectively, as shown in Figure 4-19.

![](img/8b5a616556444d23bb432b7d662a9d57_106_0.png)

### FIGURE 4-19

- Click twice on the tab to choose its Title and Image in the Attributes Inspector. Figure 4-20 shows the two different tab settings. The first tab uses a built-in Identifier, which sets a specific Image and Title — the complete list is shown in Table 4-5. The second tab has a custom Title and Image — the image file must be added to the MonoDevelop solution with Build Action: Content. The image will not appear on the Interface Builder design surface but it will show when the application runs.

![](img/8b5a616556444d23bb432b7d662a9d57_106_1.png)

### FIGURE 4-20

> Making custom images for UITabBarItems can be tricky. The images should be PNG format and 30x30 pixels in size. They cannot contain any color or grayscale effect — you can only use black or varying degrees of transparency to create a shaded effect. The iPhone OS automatically renders them blue-on-black in the toolbar and black-on-white in the More list (if shown).

Once the tabs have been “wired up” to specific ViewControllers you can implement whatever behavior you like. This example uses the UIScrollView and UITextView example code from earlier in the chapter for the tabs; Figure 4-21 shows the result.

![](img/8b5a616556444d23bb432b7d662a9d57_107_0.png)

| VALUE | IMAGE | DESCRIPTION |
| :--- | :--- | :--- |
| More | ... | Ellipsis-like icon (three dots) normally used by the system to indicate that there are additional, hidden tabs. |
| Favorites | ★ | Star icon. |
| Featured | ⭐ | Two spotlights, used in the App Store. |
| Top Rated | ★ | Star icon (same as Favorites but with different text). |
| Recents | 🕒 | Clock icon, used in the Phone app. |
| Contacts | 👤 | Head and shoulders icon, used in the Phone app. |
| History | 🕒 | Clock icon (same as Recents but with different text). |
| Bookmarks | 📖 | Open book icon. |
| Search | 🔍 | Magnifying glass icon, used in the App Store. |
| Downloads | ![icon] | Down arrow inside a circle, used in iTunes. |
| Most Recent | ![icon] | Plus sign in a square. |
| Most Viewed | ![icon] | Three head and shoulders icons. |

## Editable TabBar

The iPhone screen is wide enough to support up to five tabs as the iPod application shows in Figure 4-22. When you add six or more tabs to your UITabBarController it automatically adds the More tab and presents the remaining options in a list. It can also (optionally) add an Edit button that allows the user to change the order of the tabs.

![](img/8b5a616556444d23bb432b7d662a9d57_108_0.png)

FIGURE 4-22

Demonstrating an editable tab bar requires a number of view controllers and associated code. To keep the example simple, and also to introduce another new concept, no Interface Builder files are used. Because of the lack of XIB files to define the user interface, a complete listing of the classes is shown in Listings 4-9 through 4-12.

Listing 4-9 shows the core of the application — it creates the UITabWindow, UITabBarController and delegate, adds the tab view to the window, and shows it on the screen. The UITabBarControllerDelegate (Listing 4-11) is also created and assigned.

### LISTING 4-9: TabBar02/Main.cs

```
public class Application
{
    static void Main (string[] args)
    {
        UIApplication.Main (args, "TabBar02", "AppDelegate");
    }
}
[Register ("TabBar02")]
public partial class TabBar02 : UIApplication ()
{
    [Register ("AppDelegate")]
    public partial class AppDelegate : UIApplicationDelegate
    {
        UIWindow window;
        MyTabBarController tabBarController;
    }
}

public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    window = new UIWindow (UIScreen.MainScreen.Bounds);
    tabBarController = new MyTabBarController ();
    tabBarController.Delegate = new MyTabBarControllerDelegate ();
    window.AddSubview (tabBarController.View);
    window.MakeKeyAndVisible ();
    return true;
}
// This method is required in iPhoneOS 3.0
public override void OnActivated (UIApplication application)
{
}
```

Listing 4-10 shows the UITabBarController setting up the six views. In this example they are all image views showing a different photo (the initialization of all six has been hidden in the listing, for clarity). The second half of the method attempts to extract the custom tab order from NSUserDefaults (set in Listing 4-10) and re-order the tabs before they are displayed. Refer to Chapter 8 for more information on storing settings with NSUserDefaults.

### LISTING 4-10: TabBar02/MyTabBarController.cs

```
public class MyTabBarController : UITabBarController
{
    MyImageViewController imgController1,imgController2,imgController3,
    imgController4,imgController5,imgController6;

    public MyTabBarController () : base()
    {
    }

    public override void ViewDidLoad ()
    {
        imgController1 = new MyImageViewController("GoldenGate.jpg");
        imgController1.Title = "Golden Gate";
        imgController1.TabBarItem = new UITabBarItem(UITabBarSystemItem.Bookmarks, 0);
        #region imgControllerX repeated 5 more times (repeated code not shown)

        // source array
        var tablist = new UIViewController[]
        {
            imgController1, imgController2, imgController3
            , imgController4, imgController5, imgController6
        };
        // this.ViewControllers = tablist; // if no customization req'd

        // sort the array according to edited preferences
        var tabOrder = new UIViewController[tablist.Length];
        var tabPrefs = NSUserDefaults.StandardUserDefaults.StringArrayForKey
        ("TabPreferences");
        if (tabPrefs == null)
        {
            tabOrder = tablist; // no sort saved
        }
        else
        {
            for (int i = 0; i < tabPrefs.Length; i++)
            {
                int index = Convert.ToInt32(tabPrefs[i]);
                tabOrder[i] = tablist[index];
            }
        }
        this.SelectedIndex = 0; // ensures the first icon is 'blue'
        this.ViewControllers = tabOrder;
    }
}
```

If you would prefer to disable editing of the tab order (and automatically hide the Edit button), pass an empty array like this:

```
this.CustomizableViewControllers = new UIViewController[]{};
```

Alternatively you can partially populate that array with only *some* of your UIViewControllers, and only those will be moveable when the tab controller is in edit mode.

Listing 4-11 shows the implementation of the delegate that keeps track of the edited tab order and saving it to NSUserDefaults. We have used the Tag values on the controllers as a reference to their array position, and stored that list as a comma-separated string. Your implementation may vary — this is just one way to persist the changes.

![](img/8b5a616556444d23bb432b7d662a9d57_110_0.png)

### LISTING 4-11: TabBar02/MyTabBarControllerDelegate.cs

```
public class MyTabBarControllerDelegate : UITabBarControllerDelegate
{
    public MyTabBarControllerDelegate() : base() { }

    public override void FinishedCustomizingViewControllers
    (UITabBarController tabBarController,
    UIViewController[] viewControllers, bool changed)
    {
        if (changed)
        {
            var tabOrderList = new List<string>();
            foreach (var item in viewControllers)
            {
                tabOrderList.Add(item.TabBarItem.Tag.ToString());
            }
            NSArray array = NSArray.FromStrings(tabOrderList.ToArray());
            NSUserDefaults.StandardUserDefaults["TabPreferences"] = array;
        }
    }
}
