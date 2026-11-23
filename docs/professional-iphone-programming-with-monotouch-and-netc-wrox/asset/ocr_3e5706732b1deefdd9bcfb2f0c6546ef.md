The result is shown in Figure 4-2. Try navigating to an invalid URL (for example, http://wrox.co) or testing it with no network connectivity to trigger the LoadError delegate.

> If you read through Apple's documentation for UIWebView you will notice the events such as LoadStarted, LoadFinished, and LoadError are actually methods in another class — UIWebViewDelegate. This is an example of how MonoTouch makes the Objective-C APIs more familiar for .NET developers by exposing delegate methods as events on the object itself (in this case UIWebView).
> 
> Although it is possible to subclass and use Delegate classes provided by the iPhone OS, throughout this book we use the MonoTouch events/delegates where they have been provided.

To make this example work more like a real web browser you can use more UIWebView members to implement Back and Forward behavior and keep the address bar in-sync with the displayed web page. Using Interface Builder, add two UIButtons (labeled Back and Forward) that use these members:

+   > CanGoBack: Whether there is a previous address in the navigation history to show.
+   > CanGoForward: Whether there is a previously visited address to return to.
+   > GoBack(:): Show the previous address in the navigation history.
+   > GoForward(): Return to an address that has previously been visited and “go back” from.

Listing 4-2 shows the code required in FinishedLaunching and provided in the chapter download WebView02. The updated example with Back/Forward buttons is shown in Figure 4-3.

![](bbox=[0.09, 0.61, 0.38, 0.92])

FIGURE 4-2

![](bbox=[0.42, 0.61, 0.7, 0.92])

FIGURE 4-3