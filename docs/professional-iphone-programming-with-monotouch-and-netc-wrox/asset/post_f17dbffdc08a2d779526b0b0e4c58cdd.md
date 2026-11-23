
UIDatePicker. In Interface Builder you need two buttons, two labels, and a date picker on your window, with the following code in FinishedLaunching:

```
DateSelection.MinuteInterval = 6; // default 5
DateSelection.MinimumDate = new DateTime(2010,05,01);
DateSelection.MaximumDate = new DateTime(2011,01,01);
DateSelection.Mode = UIDatePickerMode.DateAndTime;
FromDate.Text = DateTime.Now.ToString("ddd dd MMM yyyy h:mm tt");
ToDate.Text = DateTime.Now.AddHours(1).ToString("ddd dd MMM yyyy h:mm tt");
FromButton.TouchUpInside += delegate
{
    // edit the start time
    editingStart = true;
    DateSelection.Date = DateTime.Parse(FromDate.Text);
};
ToButton.TouchUpInside += delegate
{
    // edit the finish time
    editingStart = false;
    DateSelection.SetDate(DateTime.Parse(ToDate.Text), false);
};
DateSelection.ValueChanged += delegate(object sender, EventArgs e)
{
    // update the display
    var ctrl = (UIDatePicker)sender;
    var dateString = DateTime.Parse(ctrl.Date.ToString())
        .ToString("ddd dd MMM yyyy h:mm tt");
    if (editingStart) FromDate.Text = dateString;
    else ToDate.Text = dateString;
};
```

The result is shown in Figure 4-14 — touch either of the two dates to edit them using the UIDatePicker.

![](img/8b5a616556444d23bb432b7d662a9d57_100_0.png)

## CONTROLLERS AND BARS

![](img/8b5a616556444d23bb432b7d662a9d57_100_1.png)

Along with the Window and View classes mentioned at the start of the chapter, UIViewController and its subclasses form the basis of all iPhone OS applications. The UIViewController class itself is used to present a single full-screen view (and sub-views). Custom subclasses are a good way to re-use common view-related code in your applications.

Two of the other classes in this section — UITabBarController and UINavigationController — are used to orchestrate multiple different views in an application. The tab bar has the same purpose as a TabControl in WPF or Windows Forms: allowing the user to navigate in back and forth between different views. The navigation controller is hierarchical in nature, allowing the user to “drill down” with support for a “back” button. Both use a number of supporting classes to provide their functionality, such as the UITabBarItem and the UINavigationBar and UINavigationItem, respectively.

The UIToolbar is slightly different — it is designed to present options that are applicable within a single view using the UIBarButtonItem and the fixed and flexible spacing options.

## UIViewController

The most common methods and properties of the UIViewController are:

- ViewDidLoad: Called after any associated views have been loaded. This method is where you typically put initialization code such as wiring up event delegates. It is called once in the object's lifetime.

- ViewWillAppear: Perform any additional tasks associated with presenting the view. This method is called straight after ViewDidLoad and then again whenever the view is re-displayed. Always call base.ViewWillAppear() in your implementation.

- ViewWillDisappear: Notification that the view is being hidden. You can use this method to commit editing changes, because you don't know whether the view will ever be re-displayed. Always call base.ViewWillDisappear() in your implementation. During the life cycle of the view controller ViewWillDisappear and ViewWillAppear can be called multiple times.

- Title: A property used to represent the view (see the UINavigationController example in Listing 4-13 later in the chapter).

> If you override a method on a framework class and are unsure whether you need to call the base method in your code, check the Apple or MonoTouch documentation.
> http://developer.apple.com/iphone/library/
> http://go-mono.org/docs/
> Apple's documentation for ViewWillAppear and ViewWillDisappear explicitly states "If you override this method, you must call super at some point in your implementation". super is the Objective-C equivalent of base in C#.

Other properties are only set (and used) when the view controller is associated with other classes discussed later in the chapter. They are briefly described here, but you should read the later sections to fully understand their purpose.

- NavigationController: null unless this controller is already in a navigation stack.

- NavigationItem: Read-only reference to the UINavigationItem that represents this controller, assuming it has been pushed onto a navigation stack.

- TabBarController: null unless this controller has been added to a tab bar.

- TabBarItem: If part of a tab bar, this references the UITabBarItem representing the controller (that is, the display text and image).

- ToolbarItems: If this controller is being used by a UINavigationController, contains an array of UIToolbarItems.

## UIToolbar

A good example of the toolbar is the navigation buttons in Safari. To demonstrate the use of UIToolbar you will add toolbar buttons to the UIWebView example from earlier in the chapter — Toolbar01 in the code download. Figure 4-15 shows Safari on the left and our example on the right.

![](img/8b5a616556444d23bb432b7d662a9d57_102_0.png)

FIGURE 4-15

Starting with the WebView02 example code, delete the Back and Forward buttons and drag a UIToolbar control onto the window. Then add four UIBarButtonItems and spacing items to match Figure 4-16.

![](img/8b5a616556444d23bb432b7d662a9d57_102_1.png)

FIGURE 4-16

Update the items in Interface Builder as follows:

- > The Back and Forward buttons can be connected to the existing outlets in the example code. These buttons use the Bordered style and have their Titles set as text.
- > Create two additional outlets for the Reload and Stop buttons. They should be updated to use the Plain style and instead of display text choose one of the built-in Identifiers (Refresh and Stop, respectively). The other style options are listed in Table 4-3.
- > Use the Fixed and Flexible spacing controls to arrange the icons in exactly the location you want.

### TABLE 4-3: UIBarButtonItemStyle Options

| VALUE | DESCRIPTION |
| :--- | :--- |
| Bordered | Button is displayed with a round-rectangle border. |
| Plain | Borderless button that glows when tapped. |
| Done | Similar to the Bordered style but with a blue background. Should be used only if the view will be dismissed when tapped. |

Table 4-4 shows the available system values for toolbar buttons — if your application performs a similar function to what these options describe, you should use the system icon to adhere to Apple’s consistent user interface. Conversely, you should not use a system icon for a feature that is not equivalent to the built-in functionality — this confuses the user and should instead be represented by a custom icon or text.

### TABLE 4-4: UIBarButtonSystemItem Options

| VALUE | IMAGE | DESCRIPTION |
| :--- | :--- | :--- |
| Add | [Plus Icon] | Icon containing a plus sign (+) |
| Edit | | Localized text |
| Done | | Localized text |
| Cancel | | Localized text |
| Save | | Localized text |
| Undo | [Undo Button] | Text "Undo" |
| Redo | [Redo Button] | Text "Redo" |
| Compose | [Pencil Icon] | Icon of a notepad with a pencil (used in Mail app) |
| Reply | [Icon] | Icon of a left-pointing curved arrow (used in Mail app) |
| Action | [Icon] | Icon of a right-pointing curved arrow inside a square (used in Photos) |
| Organize | [Icon] | Icon of a folder with a down arrow (used in Mail app) |
| Trash | [Icon] | Trash can (used in Mail app) |
| Bookmarks | [Icon] | Icon of an open book (used in Safari) |
| Search | [Icon] | Magnifying glass icon |
| Refresh | [Icon] | Circular arrow icon (used in Safari) |
| Stop | [Icon] | Icon containing an X |
| Camera | [Icon] | Camera icon |
| Play | [Icon] | Icon of a right-facing triangle (used in iPod app) |
| Pause | [Icon] | Icon with two vertical bars (used in iPod app) |
| Rewind | [Icon] | Icon with two left-facing triangles (used in iPod app) |
| FastForward | [Icon] | Icon with two right-facing triangles (used in iPod app) |

The following code must be added to FinishedLaunching to make the buttons work — note that UIBarButtonItems have a Clicked event rather than TouchUpInside. The methods are simple calls to the UIWebView’s Reload and StopLoading functions, which are fairly self-explanatory.

```
BackButton.Clicked += delegate
{
    WebBrowser.GoBack();
    UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
};
ForwardButton.Clicked += delegate
{
    WebBrowser.GoForward();
    UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
};
RefreshButton.Clicked += delegate
{

```

![](img/8b5a616556444d23bb432b7d662a9d57_104_0.png)
