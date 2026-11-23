a very similar concept to the .NET WebBrowser control in Windows Forms and WPF, and for all intents and purposes is like having an instance of Safari inside your application.

# Web-based Content

The most obvious use of the UIWebView is to display a web page in your application. There aren't many members on the control; the main ones are:

+   LoadRequest(): This method passes a URL (in an NSUrlRequest object) to load that address from the Internet. In the following example this method is called from the Go button.

+   ScalesPageToFit: This property controls whether the content is automatically scaled to fit (with zooming allowed) or whether it is forced to always be displayed “actual size.” The default is false, which means web pages aren’t scaled down for you. Users familiar with Mobile Safari will expect to be able to zoom in and out of web pages, so for web content you should usually set this to true, or check the Scales Page To Fit option in Interface Builder.

+   LoadStarted: This event is triggered whenever new content is loaded by the web browser. The following example shows the Network Activity animation to give some visual feedback that something is happening.

+   LoadFinished: This event is triggered when content has finished loading (the entire page and all its content, including images and scripts). Useful to hide the Network Activity animation.

+   LoadError: This event is triggered when a page cannot be loaded. The following example stops the Network Activity animation and displays the error message to the user. In a real application you might filter out some of these errors or display a more user-friendly message.

To demonstrate loading a web page, one sample in this chapter's download — WebView01 — has three controls placed on a window in Interface Builder: UIWebView, UITextField, and a UIButton. This code added to FinishedLaunching() makes it work:

![](bbox=[0.11, 0.62, 0.16, 0.68])

```
{
GoButton.TouchUpInside += delegate
{
WebBrowser.LoadRequest(new NSUrlRequest(new NSUrl(UrlInput.Text)));
};
WebBrowser.LoadStarted += delegate
{
UIApplication.SharedApplication.NetworkActivityIndicatorVisible = true;
};
WebBrowser.LoadFinished += delegate
{
UIApplication.SharedApplication.NetworkActivityIndicatorVisible = false;
};
WebBrowser.LoadError += delegate(object sender, UIWebErrorArgs e)
{
UIApplication.SharedApplication.NetworkActivityIndicatorVisible = false;
using (var alert = new UIAlertView("WebView Error",
e.Error.LocalizedDescription, null, "OK", null))
alert.Show();
};
};
```