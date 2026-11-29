```
WebBrowser.Reload();
};
StopButton.Clicked += delegate
{
    WebBrowser.StopLoading();
};
```

Toolbar01\Main.cs

# UITabBarController

The most obvious example of the tab bar is the iPod application (shown in Figure 4-17) with tabs for Artists, Albums, Videos, and more.

Recall the mention of the UIViewController's ViewWillAppear and ViewWillDisappear methods — each time the user touches a tab, the current tab's ViewWillDisappear method is called, and then the chosen tab's ViewWillAppear method is called. As the user navigates around the tab views, these two methods are called so that your views can respond to being hidden and shown.

# Simple TabBar

The first UITabBarController example uses Interface Builder to construct the tabs and their contents. This is an easy way to build your user interface but requires some care because the XIB filenames for each tab are entered into the Attributes Inspector, so you must ensure they match the files themselves. The other problem is that Interface Builder currently doesn't show custom tab images on the design surface.

The MonoDevelop solution and the Interface Builder MainWindow.xib from TabBar01 in the code download are shown in Figure 4-18.

![](bbox=[0.665, 0.27, 0.955, 0.59])

FIGURE 4-17

![](bbox=[0.07, 0.69, 0.785, 0.91])

FIGURE 4-18