If you go over to the Main.cs file where the other partial AppDelegate class is you can start coding against the myButton variable. You get full IntelliSense since you know it is of type UIButton. Because you added the button through Interface Builder, you don't need to add any extra code to initialize the button — this is done automatically.

To pick up the fact that a button has been pressed, you want to create a partial buttonPressed method and handle the action by running some of your own code. For this example just change the button's text to say Clicked by using the SetTitle method, where you pass in the title of the button and the control state it should be shown for — just use Normal for this example. You should end up with your Main.cs looking like Listing 2-2.

# LISTING 2-2: Using Interface Builder controls

```
// The name AppDelegate is referenced in the MainWindow.xib file.
public partial class AppDelegate : UIApplicationDelegate
{
    public override bool FinishedLaunching (UIApplication app,
        NSDictionary options)
    {
        // If you have defined a view, add it here:
        // window.AddSubview (navigationController.View);

        window.MakeKeyAndVisible ();
    }
    return true;
}

partial void buttonPressed (UIButton sender)
{
    myButton.SetTitle("Clicked", UIControlState.Normal);
}

// This method is required in iPhoneOS 3.0
public override void OnActivated (UIApplication application)
{
}
}
```

To run the code, you can simply click the cogs icon in MonoDevelop (as shown in Figure 2-10). Keyboard shortcut fans can use Alt+Cmd+Enter to do the same action. This will compile your application, automatically open up the iPhone simulator, install your application on the simulator, and start your application.

![](bbox=[0.825, 0.725, 0.955, 0.765])

If all has gone successfully, you should see a screen that looks like Figure 2-11. When you click the button, the text should change to Clicked and the application will end up looking like Figure 2-12.