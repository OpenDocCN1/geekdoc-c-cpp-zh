```
null)
{
    this.transitions = new
TransitionCollection();
foreach (var c in
rootFrame.ContentTransitions)
{
    this.transitions.Add(c);
}
}

rootFrame.ContentTransitions = null;
rootFrame.Navigated +=
this.RootFrame_FirstNavigated;
#endif

//When the navigation stack isn't
restored navigate to the
//first page,
//configuring the new page by passing
required information
//as a navigation parameter.
if
(!rootFrame.Navigate(typeof(MainPage),
    e.Arguments))
{
    throw new
    Exception("Failed to create
initial page");
}
}

//Ensure the current window is active.
Window.Current.Activate();
}

#if WINDOWS_PHONE_APP
    /// <summary>
    /// Restores the content transitions after the
app has launched.
    /// </summary>
    /// <param name="sender">The object where the
handler is attached.</param>
    /// <param name="e">Details about the
navigation event.</param>
private void RootFrame_FirstNavigated(object
sender, NavigationEventArgs e)
{
    var rootFrame = sender as Frame;
    rootFrame.ContentTransitions =
    ?? new TransitionCollection() { new
NavigationThemeTransition() };
    rootFrame.Navigated -=
this.RootFrame_FirstNavigated;
}
#endif
```