contain nothing except the comments with the exception of application:didFinishLaunchingWithOptions:. If you compare that line of code with the comparable code in Listing 5.8, you see that it is structured differently.

GO TO -> Hour 17, "Extending a Class with Protocols and Delegates," explores the reasons for that difference.

The code inside that method in Listing 5.7 implements some window handling on iOS that is managed differently on OS X.

# LISTING 5.7 AppDelegate.m (iOS)

```
#import "AppDelegate.h"

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application
    didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    self.window = [[UIWindow alloc] initWithFrame:
        [[UIScreen mainScreen] bounds]];
    // Override point for customization after application launch.
    self.window.backgroundColor = [UIColor whiteColor];
    [self.window makeKeyAndVisible];
    return YES;
}

- (void)applicationWillResignActive:(UIApplication *)application
{
    /*
     Sent when the application is about to move from active to inactive state. This
     can occur for certain types of temporary interruptions (such as an incoming
     phone call or SMS message) or when the user quits the application and it begins
     the transition to the background state.
     Use this method to pause ongoing tasks, disable timers, and throttle down OpenGL
     ES frame rates. Games should use this method to pause the game.
     */
}

- (void)applicationDidEnterBackground:(UIApplication *)application
{
    /*
     Use this method to release shared resources, save user data, invalidate timers,
     and store enough application state information to restore your application to
     its current state in case it is terminated later.
     If your application supports background execution, this method is called instead
     of applicationWillTerminate: when the user quits.
     */
}
```