```
LISTING 4-2: Mini Web Browser (WebView02/Main.cs)
GoButton.TouchUpInside += delegate
{
    WebBrowser.LoadRequest(new NSUrlRequest(new NSUrl(UrlInput.Text)));
};
WebBrowser.LoadStarted += delegate
{
    UIApplication.SharedApplication.NetworkActivityIndicatorVisible = true;
    if (!String.IsNullOrEmpty(WebBrowser.Request.Url.AbsoluteString))
        UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
};
WebBrowser.LoadFinished += delegate
{
    UIApplication.SharedApplication.NetworkActivityIndicatorVisible = false;
    UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
    BackButton.Enabled = WebBrowser.CanGoBack;
    ForwardButton.Enabled = WebBrowser.CanGoForward;
};
WebBrowser.LoadError += delegate(object sender, UIWebErrorArgs e)
{
    UIApplication.SharedApplication.NetworkActivityIndicatorVisible = false;
    BackButton.Enabled = WebBrowser.CanGoBack;
    ForwardButton.Enabled = WebBrowser.CanGoBack;
    using (var alert = new UIAlertView("WebView Error",
        e.Error.LocalizedDescription, null, "OK", null))
    {
        alert.Show();
    }
};
BackButton.TouchUpInside += delegate
{
    WebBrowser.GoBack();
    UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
};
ForwardButton.TouchUpInside += delegate
{
    WebBrowser.GoForward();
    UrlInput.Text = WebBrowser.Request.Url.AbsoluteString;
};
```

# Local HTML Content

Another great use of the UIWebView control is to display HTML-formatted text and images. The simplest way to do this is add an HTML file to your project (don't forget to set the Build Action: Content) and load it into a UIWebView control. When you are writing HTML specifically for display on iPhone OS devices it is a good idea to target the exact width of the display and set ScalesPageToFit to false.

```
NSURL localFile = NSUrl.FromFilename ("MyContent.html");
NSUrlRequest request = new NSUrlRequest(localFile);
WebBrowser.LoadRequest(request);
**WebBrowser.ScalesPageToFit = false;**
```