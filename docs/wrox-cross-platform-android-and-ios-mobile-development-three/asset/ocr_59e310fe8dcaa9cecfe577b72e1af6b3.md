+   > Creates an NSUrl to the base directory set and passes that to the UIWebView along with the dynamically generated HTML string. Setting the base URL in this way tells the UIWebView to prepend that location to all relative addresses in the HTML, meaning it can then resolve image locations, style sheets, and even links to other HTML pages in your application bundle.

+   > Sets ScalesPageToFit = false because the dynamically generated HTML is intended to be viewed at normal zoom on the iPhone screen, and should not be resizable by the user.

```
basedir = NSBundle.MainBundle.BundlePath; // .app bundle
string name = "Reader"; // example of custom content
string html = @"<html><head>
<link rel='stylesheet' type='text/css'
href='Styles/default.css' /></head>
<body>Dear " + name + @",
<p>Styled text - <i>not</i> possible with
<b>code>UITextView</code>...</b>...
<img src='Images/Background.png' height='40' >..." ; // truncated
WebBrowser.LoadHtmlString(html, new NSUrl(basedir, true));
WebBrowser.ScalesPageToFit = false;
```

Figure 4-5 shows how this looks on the screen.

There is one more useful feature of the UIWebView control to learn about: the ability to intercept “navigation events” and perform some other behavior either before or instead of opening the link in the browser. ShouldStartLoad requires a delegate method with three parameters:

+   > UIWebView: The control that has triggered the navigation event.

+   > NSUrlRequest: The URL requested by the user.

+   > UIWebViewnavigationType: The type of navigation triggered by the user, listed in Table 4-1.

If ShouldStartLoad returns true, the requested navigation is allowed; if false, the navigation is cancelled. Your code could perform some alternate action such as showing another view or displaying an alert to the user.

```
WebBrowser.ShouldStartLoad = delegate (UIWebView webView,
NSURLRequest request, UIWebViewNavigationType navigationType)
{
if (navigationType == UIWebViewNavigationType.LinkClicked)
{ // open links in Safari rather than in the UIWebView
UIApplication.SharedApplication.OpenUrl(request.Url);
return false; // already handled
}
return true; // show everything else *in* the UIWebView
}
```

![](bbox=[0.64, 0.43, 0.93, 0.75])