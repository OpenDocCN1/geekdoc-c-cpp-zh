```
this.NavigationController.PopToRootViewController(true);
});
PopOneButton.TouchUpInside += delegate
{ // pop one view - same behavior as 'back' button
this.NavigationController.PopViewControllerAnimated(true);
};
}
```

Navigation controllers are a particularly powerful class that lets you easily create user-friendly hierarchies of information. They are used throughout the built-in applications. UINavigationController is covered again in Chapter 6 because it is frequently coupled with UITableView where the table rows are used to present lists of navigation options.

# SUMMARY

This chapter has introduced some of the fundamental building blocks of iPhone OS applications:

+   - UIWindow, UIView, and UIViewController are the underlying elements of the operating system's presentation of your code.
+   - UITabBarController and UINavigationController form the basis of most multi-view applications.

The remainder of the classes complement those in Chapter 3. Together these two chapters have introduced almost all the user interface elements you need to construct great iPhone OS applications.