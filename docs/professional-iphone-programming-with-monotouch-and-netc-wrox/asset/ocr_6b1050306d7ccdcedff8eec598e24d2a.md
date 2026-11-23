# LISTING 4-13: NavigationController01RootViewController.xib.cs

```
public override void ViewDidLoad ()
{
    this.Title = "Nav Example"; // shown top of screen, and 'back' button
    View1Button.TouchUpInside += delegate
    {
        var vc1 = new View1Controller ();
        vc1.Title = "View1"; // shown top of screen, and 'back' button
        this.NavigationController.PushViewController (vc1, true);
    };
    View2Button.TouchUpInside += delegate
    {
        var vc2 = new View2Controller ();
        vc2.Title = "View2"; // shown top of screen, and 'back' button
        this.NavigationController.PushViewController (vc2, true);
    };
}
```

Note that when a view is pushed onto the stack, the UINavigationBar across the top of the screen displays that view’s Title, and the UINavigationBarItem acting as the Back button displays the Title of the previous view controller.

The following listings show two of the view controllers that also form part of this navigation stack. The code in Listing 4-14 creates another view controller and pushes it onto the navigation stack.

# LISTING 4-14: NavigationController01View1Controller.xib.cs

```
public override void ViewDidLoad ()
{
    View3Button.TouchUpInside += delegate
    {
        var vc3 = new View3Controller ();
        vc3.Title = "View3"; // shown top of screen, and 'back' button
        this.NavigationController.PushViewController (vc3, true);
    };
}
```

Listing 4-15 demonstrates the “back to start” method PopToRootViewController. If your navigation stack is particularly deep, you might want to provide the user with an option to start over, without having to touch the Back button in the navigation bar multiple times.

If you wish to mimic the behavior of the automatically provided “back” button in the navigation bar, the PopViewControllerAnimated method takes the user back to the previously displayed view.

# LISTING 4-15: NavigationController01View3Controller.xib.cs

```
public override void ViewDidLoad ()
{
    PopViewButton.TouchUpInside += delegate
    { // back to the 'base' view
```