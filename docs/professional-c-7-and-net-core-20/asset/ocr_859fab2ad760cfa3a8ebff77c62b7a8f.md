# Activating the App from Suspension

The string returned from GetNavigationState is comma-separated and lists the complete information
of the page stack including type information and parameters. You shouldn't parse the string to get the different
parts because this can be changed with newer implementations of the Windows Runtime. Just using
this string to restore the state later to recover the page stack with SetNavigationState is okay. In case the
string format changes with a future version, both these methods will be changed as well.

To set the page stack when the app is started, you need to change the OnLaunched method. This method
is overridden from the Application base class, and it's invoked when the app is started. The argument
LaunchActivatedEventArgs gives information on how the app is started. The Kind property returns
an ActivationKind enumeration value where you can read whether the app was started by the user clicking
on the tile stating a voice command, or from Windows, such as by launching it as a share target. The
ApplicationExecutionState enumeration value tells you whether the app was terminated. The
PreviousExecutionState value that provides the information of how the app ended previously. If the app ended with
the ClosedByUser value, no special action is needed; the app should start fresh. However, if the app was
previously terminated, the PreviousExecutionState contains the value Terminated. With this state, it's
useful to arrange the app to a state where the user previously left it. Here, the page stack is retrieved from
the NavigationSuspensionManager and set to the root frame by passing the previously saved string to the
method SetNavigationState (code file ApplicationLifetime/App.xaml.cs):

```
protected override async void OnLaunched(LaunchActivatedEventArgs e)
{
    Frame rootFrame = Window.Current.Content as Frame;
    if (rootFrame == null)
    {
        rootFrame = new Frame();
        rootFrame.NavigationFailed += OnNavigationFailed;
        if (e.PreviousExecutionState == ApplicationExecutionState.Terminated)
        {
            var suspensionManager = new NavigationSuspensionManager();
            string navigationState = await suspensionManager.GetNavigationStateAsync();
            rootFrame.SetNavigationState(navigationState);
        }
    }
    // Place the frame in the current Window
    Window.Current.Content = rootFrame;
    if (rootFrame.Content == null)
    {
        rootFrame.Navigate(typeof(MainPage), e.Arguments);
    }
    Window.Current.Activate();
}
```

# Testing Suspension

Now you can start the application (see Figure 36-1), navigate to another page, and then open other applica-
tions to wait until the application is terminated. With the Task Manager, you can see the suspended
applications with the Details view if the Status Values option is set to Show Suspended Status. This is not
an easy way to test suspension (because it can take a long time before the termination happens), however,
and it would be nice to debug the different states.