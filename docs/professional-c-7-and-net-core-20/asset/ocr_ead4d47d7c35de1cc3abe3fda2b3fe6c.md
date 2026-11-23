The AppDelegate class defines the lifecycle of the app. You can implement functionality for initialization when the app starts before it can be used (FinishedLaunching), the app will be informed when it moves from the active to the inactive state (for example, a phone call arriving) with OnResignActivation, when the user moves another app to the front (DidEnterBackground) to save user data, when the app moves back to the foreground (WillEnterForeground, when the app gets activated (OnActivated) to restart pause tasks and refresh the user interface, and when the app will be terminated (WillTerminate) to save data (code file HelloIOS/AppDelegate.cs):

```
[Register("AppDelegate")]
public class AppDelegate : UIApplicationDelegate
{
    public override UIWindow Window
    {
        get;
        set;
    }

    public override bool FinishedLaunching(UIApplication application,
        NSDictionary launchOptions)
    {
        return true;
    }

    public override void OnResignActivation(UIApplication application)
    {
    }

    public override void DidEnterBackground(UIApplication application)
    {
    }

    public override void WillEnterForeground(UIApplication application)
    {
    }

    public override void OnActivated(UIApplication application)
    {
    }

    public override void WillTerminate(UIApplication application)
    {
    }
}
```

# Storyboard

iOS apps are based on the MVC pattern as well. However, with iOS the user interface is organized around Storyboards. A Storyboard defines the flow of the user interaction with the views. With the Storyboard