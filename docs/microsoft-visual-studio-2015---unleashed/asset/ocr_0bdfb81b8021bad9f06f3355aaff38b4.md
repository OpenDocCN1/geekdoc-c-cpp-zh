resumed, is the Resuming event, which looks similar. (You need to add this yourself; it isn't included automatically.)

Click here to view code image

```
this.Resuming += OnResuming;
```

Finally, the OnLaunched routine is called when your application is launched. This could be by a user clicking/tapping the app tile, or it could be because a user is going back to your app after it has been suspended and then terminated.

Click here to view code image

```
protected override void
OnLaunched(LaunchActivatedEventArgs args)
{
    Frame rootFrame = Window.Current.Content as Frame;

    //Do not repeat app initialization when the Window
    already has content,
    //just ensure that the window is active.
    if (rootFrame == null)
    {
        //Create a frame to act as the navigation
        context and
        //navigate to the first page
        rootFrame = new Frame();

        if (args.PreviousExecutionState ==
        ApplicationExecutionState.Terminated)
        {
            //TODO: Load state from previously
            suspended application.
        }

        //Place the frame in the current window.
        Window.Current.Content = rootFrame;
    }

    if (rootFrame.Content == null)
    {
        //When the navigation stack isn't restored
        navigate to the first page,
        //configuring the new page by passing required
        information as a
        //navigation parameter.
        if (!rootFrame.Navigate(typeof(MainPage),
        args.Arguments))
        {
            throw new Exception("Failed to create
            initial page");
        }
    }
    //Ensure the current window is active.
    Window.Current.Activate();
}
```