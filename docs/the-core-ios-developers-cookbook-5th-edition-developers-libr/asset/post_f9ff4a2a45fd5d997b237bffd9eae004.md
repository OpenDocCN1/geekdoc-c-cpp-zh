
## Recipe: Tab Bars

On the iPhone and iPod touch, the UITabBarController class allows users to move between multiple view controllers and to customize the bar at the bottom of the screen. This is best seen in the music application. It offers one-tap access to different views and a More button that leads to user selection and editing of the bottom bar. Tab bars are not recommended for use as a primary design pattern on the iPad, although Apple supports their use when needed, especially in split views and popovers.

With tab bars, you don’t push views the way you do with navigation bars. Instead, you assemble a collection of controllers (they can individually be UIViewControllers, UINavigationControllers, or any other kind of view controllers) and add them to a tab bar by setting the bar’s viewControllers property. Cocoa Touch does the rest of the work for you. Set allowsCustomizing to YES to enable end-user reordering of the bar.

Recipe 7-5 creates 11 simple view controllers of the BrightnessController class. This class sets the background to a specified gray level—in this case, from 0% to 100%, in steps of 10%. Figure 7-4 (left) shows the interface in its default mode, with the first four items and a More button displayed.

Users may reorder tabs by selecting the More option and then tapping Edit. This opens the configuration panel shown in Figure 7-4 (right). These 11 view controllers offer options a user can navigate through and select from. Note that the navigation bar in Figure 7-4 (right) has not been converted to the standard flat UI appearance as of the iOS 7 release.

Note that the translucent navigation bar background tint is black throughout the entire interface. Apple provides the UIAppearance protocol, which allows you to customize UI properties for all instances of a given class. Recipe 7-5 uses this functionality to tint its navigation bar’s background block:

```
[[UINavigationBar appearance] setBarTintColor:[UIColor blackColor]];
```

**Note**
Starting with iOS 7, tintColor no longer tints the background of bars, such as the navigation bar. To tint the background, use the barTintColor property.

This recipe adds its 11 controllers twice. The first time it assigns them to the list of view controllers available to the user:

```
tabBarController.viewControllers = controllers;
```

The second time it specifies that the user can select from the entire list when interactively customizing the bottom tab bar:

```
tabBarController.customizableViewControllers = controllers;
```

![](img/7fb1770b24e24978c260ab0c4aeba5d4_314_0.png)

Figure 7-4 Tab bar controllers allow users to pick view controllers from a bar at the bottom of the screen (left) and customize the bar from a list of available view controllers (right).

The second line is optional; the first is mandatory. After setting up the view controllers, you can add all or some to the customizable list. If you don’t, you still can see the extra view controllers by tapping the More button, but users won’t be able to include them in the main tab bar on demand.

Tab bar appears inverted in color on the More screen. According to Apple, this is the expected and proper behavior. Apple has no plans to change this. It does provide an interesting view contrast when your 100% black swatch appears as pure white on that screen. In addition, in iOS 7, the icon and text for items are now tinted with the inherited tintColor for the application.

## Recipe 7-5 Creating a Tab Bar View Controller

```
#pragma mark - BrightnessController
@interface BrightnessController : UIViewController
@end

@implementation BrightnessController

{
    int brightness;
}
```

```
// Create a switch for the tab icon using standard Quartz
// and UIKit image calls
(UIImage*)buildSwitch:(int)aBrightness
{
    CGRect rect = CGRectMake(0.0f, 0.0f, 30.0f, 30.0f);
    UIGraphicsBeginImageContext(rect.size);
    UIBezierPath *path = [UIBezierPath
        bezierPathWithRoundedRect:rect cornerRadius:4.0f];
    [[UIColor blackColor] set];
    [[UIColor blackColor] colorWithAlphaComponent:(float)aBrightness / 10.0f] set];
    [path fill];
    UIImage *image = UIGraphicsGetImageFromCurrentImageContext();
    UIGraphicsEndImageContext();
    return image;
}
```

```
// The view controller consists of a background color
// and a tab bar item icon
-(brightnessController *)initWithBrightness:(int)aBrightness
{
    self = [super init];
    brightness = aBrightness;
    self.title = [NSString stringWithFormat:@"%d%%",
        brightness * 10];
    self.tabBarItem =
    [[UITabBarItem alloc] initWithTitle:self.title
        image:[self buildSwitch:brightness] tag:0];
    self.view.autoresizesSubviews = YES;
    self.view.autoresizingMask =
    UIViewAutoresizingFlexibleWidth |
    UIViewAutoresizingFlexibleHeight;
    return self;
}
```

```
// Tint the background
-(void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor =
    [UIColor colorWithWhite:(brightness / 10.0f) alpha:1.0f];
}
```

```
+ (id)controllerWithBrightness:(int)brightness
{
    BrightnessController *controller =
    [[BrightnessController alloc]
    initWithBrightness:brightness];
    return controller;
}
@end

#pragma mark - Application Setup
@interface TestAppBedDelegate : NSObject
<UIApplicationDelegate, UITabBarControllerDelegate>
@property (nonatomic, strong) UIWindow *window;
@end

@implementation TestAppBedDelegate

{
    UITabBarController *tabBarController;
}

- (void)applicationDidFinishLaunching:(UIApplication *)application
{
    // Globally use a black tint for nav bars
    [[UINavigationBar appearance]
    setBarTintColor:[UIColor blackColor]];

    // Build an array of controllers
    NSMutableArray *controllers = [NSMutableArray array];
    for (int i = 0; i <= 10; i++)
    {
        BrightnessController *controller =
        [BrightnessController controllerWithBrightness:i];
        UINavigationController *nav =
        [[UINavigationController alloc]
        initWithRootViewController:controller];
        nav.navigationBar.barStyle = UIBarStyleBlackTranslucent;
        [controllers addObject:nav];
    }

    tabBarController = [[UITabBarController alloc] init];
    tabBarController.tabBar.tintColor = [UIColor blackColor];
    tabBarController.tabBar.translucent = NO;
    tabBarController.viewControllers = controllers;
    tabBarController.customizableViewControllers = controllers;
    tabBarController.delegate = self;

    _window = [[UIWindow alloc]
    initWithFrame:[[UIScreen mainScreen] bounds]];
```

```
_window.tintColor = COOKBOOK_PURPLE_COLOR;
tabBarController.edgesForExtendedLayout = UIRectEdgeNone;

_window.rootViewController = tabBarController;
[_window makeKeyAndVisible];
return YES;
}

@end
```

## Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 7.

## Remembering Tab State

On iOS, persistence is golden. When starting or resuming your application from termination or interruption, always return users to a state that closely matches where they left off. This lets your users continue whatever tasks they were involved with and provides a user interface that matches the previous session. Listing 7-1 Introduces an example of doing exactly that.

This update to Recipe 7-5 stores both the current tab bar and the currently selected tab, and it does so whenever those items are updated. When a user launches the application, the code searches for previous settings and applies them if they are found.

To respond to updates, a tab bar delegate must declare the UITabBarControllerDelegate protocol. The approach used here depends on two delegate methods. The first, tabBarController:didEndCustomizingViewControllers:changed:, provides the current array of view controllers after the user has customized them with the More > Edit screen. This code captures their titles (10%, 20%, and so on) and uses that information to relate a name to each view controller.

The second delegate method is tabBarController:didSelectViewController:. The tab bar controller calls this method each time a user selects a new tab. By capturing the selectedIndex, this code stores the controller number relative to the current array.

In this example, these values are stored using iOS's built-in user defaults system, NSUserDefaults. This preferences system works very much like a large mutable dictionary. Set values for keys by using setObject:forKey:, as shown here:

```
[[NSUserDefaults standardUserDefaults] setObject:titles forKey:@"tabOrder"];
```

Then retrieve them with objectForKey:, like so:

```
NSArray *titles = [[NSUserDefaults standardUserDefaults] objectForKey:@"tabOrder"];
```
