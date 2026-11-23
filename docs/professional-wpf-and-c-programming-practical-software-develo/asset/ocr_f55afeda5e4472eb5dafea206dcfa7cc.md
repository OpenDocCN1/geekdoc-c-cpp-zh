```
```csharp
public partial class App : Application
{
    protected override void OnStartup (StartupEventArgs e)
    {
        //Initializes the SplashWelcome object and call Show method
        SplashWelcome screen = new SplashWelcome ();
        screen.Show ();
        // Call OnStartup method of base class
        base.OnStartup (e);
        //Initializes the MainWindow object and call Show method
        MainWindow main = new MainWindow ();
        // call Sleep method to suspend the thread for the specific time
        Thread.Sleep(15000);
        // Close the SplashWelcome object
        screen.Close();
    }
}
}
```
```

Once you've done above steps, you can run your app and see the window appear splash on in shortly and disappear after then and the main window should be as shown as the following figure.