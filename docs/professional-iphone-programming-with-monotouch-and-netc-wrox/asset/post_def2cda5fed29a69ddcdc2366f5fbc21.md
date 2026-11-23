
A snippet of the HTML source from download WebView03 and the resulting output are shown in Figure 4-4.

![](img/8b5a616556444d23bb432b7d662a9d57_85_0.png)

## FIGURE 4-4

There are some things that you still can't do with an HTML file. You might want to generate the HTML dynamically in your code or reference local files such as images and style sheets. To allow the UIWebView to find local files you need to pass in the base directory that all the file references are relative to.

> Any files (such as HTML and images) in your MonoTouch project that are marked as Build Action: Content will become part of your application bundle when deployed to the simulator or a device. You can discover the complete path (including the bundle name) using the static property NSBundle.MainBundle.BundlePath.
>
> That location is useful for displaying data files embedded in your application; however, you should not save files within the application bundle. If your code saves user data to a file, you should use a different path such as Environment.GetFolderPath (Environment.SpecialFolder.Personal, which corresponds to the Documents folder — this data will be backed up by iTunes and won't be lost if the application is upgraded to a newer version.)

The next example in the download — WebView04 — shows how to display dynamically generated HTML and reference local files in the HTML. The code does the following:

- Determines the application bundle location.
- Generates an HTML string in code (the complete HTML string has been truncated in the printed example shown).
- Creates an NSUrl to the base directory set and passes that to the UIWebView along with the dynamically generated HTML string. Setting the base URL in this way tells the UIWebView to prepend that location to all relative addresses in the HTML, meaning it can then resolve image locations, style sheets, and even links to other HTML pages in your application bundle.
- Sets ScalesPageToFit = false because the dynamically generated HTML is intended to be viewed at normal zoom on the iPhone screen, and should not be resizable by the user.

```
baseDir = NSBundle.MainBundle.BundlePath; // .app bundle
string name = "Reader"; // example of custom content
string html = @"<html><head>
<link rel='stylesheet' type='text/css'
href='Styles/default.css' /></head>
<body>Dear " + name + ", possible</i> with
<p>Styled text <b>bold</b>...</p>
<img src='Images/Background.png' height='40'...' /> // truncated
WebBrowser.LoadHtmlString(html, new NSUrl(baseDir, true));
WebBrowser.ScalesPageToFit = false;
```

Figure 4-5 shows how this looks on the screen.

![](img/8b5a616556444d23bb432b7d662a9d57_86_0.png)

## FIGURE 4-5

There is one more useful feature of the UIWebView control to learn about: the ability to intercept “navigation events” and perform some other behavior either before or instead of opening the link in the browser. ShouldStartLoad requires a delegate method with three parameters:

- UIWebView: The control that has triggered the navigation event.
- NSURLRequest: The URL requested by the user.
- UIWebViewNavigationType: The type of navigation triggered by the user, listed in Table 4-1.

If ShouldStartLoad returns true, the requested navigation is allowed; if false, the navigation is cancelled. Your code could perform some alternate action such as showing another view or displaying an alert to the user.

```
WebBrowser.ShouldStartLoad = delegate (UIWebView webView,
NSUrlRequest request, UIWebViewNavigationType navigationType)
{
    if (navigationType == UIWebViewNavigationType.LinkClicked)
    { // open links in Safari rather than in the UIWebView
        UIApplication.SharedApplication.OpenUrl(request.Url);
        return false; // already handled
    }
    return true; // show everything else *in* the UIWebView
}
```

Note that because the delegate must have a return value, it should be assigned to ShouldStartLoad with an equals sign (=) and not attached using +=.
The return type of the delegate must match the type it is being assigned to (WebBrowser.ShouldStartLoad is a bool in this example, which matches the return type of the delegate method).

You can interrogate the target location from the request parameter and the type of navigation requested with the navigationType parameter in order to handle them differently (for example, open a link in Safari but allow a form post to continue in the UIWebView). The possible values for navigationType are shown in Table 4-1.

## TABLE 4-1: UIWebViewNavigationType

| VALUE | DESCRIPTION |
|---|---|
| LinkClicked | A link was tapped. |
| FormSubmitted | An HTML form was submitted. |
| BackForward | The GoBack() or GoForward() methods were triggered. |
| Reload | The currently displayed content is being reloaded. |
| FormResubmitted | A form was resubmitted. |
| Other | Another navigation action occurred. |

## Other Content

UIWebView can also be used to display other content too. Using the same C# that loads a local HTML file, you can display:

- PDF documents your application might contain or download from the Internet
- Images (which you can also display using UIImageView and UIScrollView, covered later)

## UIScrollView

UIScrollView allows you to display and navigate content that is larger than the control itself (often sized to the entire device screen). It provides built-in support for swiping to move around the content and pinching to zoom (depending on the type of UIScrollView). It is also the base class for other controls that need to scroll content larger than their display Frame, like UITableView and UITextView.

## Image Scrolling

The built-in Photos application is the most used example of a UIScrollView interface. Listing 4-3 shows the code required to load a large image into a UIScrollView and enable the user to pan and zoom around it.

- Bounces: If true, scrolling to the edges of the image will “bounce” beyond the edge of the image before stopping.
- BouncesZoom: If true, when you zoom to the minimum or maximum size the content temporarily exceeds the limits before animating to the correct size.
- ContentSize: The true size of the content being displayed. The UIScrollView needs to know this so it can calculate the scroll indicators’ size and position.
- IndicatorStyle: Use the UIScrollViewIndicatorStyle enum to select a Black or White scrollbar (or leave it as Default).
- MaximumZoomScale: The maximum scaling factor that can be applied to the content. The following example allows expanding the content to four times its original size.
- MinimumZoomScale: The minimum scaling factor that can be applied to the content. The following example allows shrinking to a quarter of its original size.
- ContentOffset: The current position of the content view’s top-left corner in relation to the UIScrollView, represented as a System.Drawing.PointF.
- ZoomScale: The current scaling applied to the content (default is 1.0). Listing 4-3 initially displays the image at 80 percent of its actual size.

The default value for MaximumZoomScale and MinimumZoomScale is 1.0, which means that if neither is set, zooming is effectively disabled.

```
LISTING 4-3: Image Viewing with UIScrollView (ScrollView01/Main.cs)
UIImage image = UIImage.FromFile("GoldenGate.jpg");
UIImageView imageView = new UIImageView(image);
MyScrollView.AddSubview(imageView);
MyScrollView.ContentSize = image.Frame.Size;
MyScrollView.MaximumZoomScale = 4f; // four times
MyScrollView.MinimumZoomScale = 0.25f; // one quarter size
MyScrollView.BouncesZoom = false;
MyScrollView.Bounces = false;
MyScrollView.IndicatorStyle = UIScrollViewIndicatorStyle.White;
MyScrollView.ViewForZoomingInScrollView = delegate (UIScrollView sender)
{ // could use a higher resolution copy here
    return imageView;
};
MyScrollView.ContentOffset = new System.Drawing.PointF(250, 20);
MyScrollView.ZoomScale = 0.8f; // after assigning delegate
```

Figure 4-6 shows the relationship between the device’s display and the UIScrollView’s content being clipped to fit.

![](img/8b5a616556444d23bb432b7d662a9d57_89_0.png)

## FIGURE 4-6

## Paging

Paging with UIScrollView provides behavior like the iPhone OS Home screen and Weather application or third-party book-reading applications like Stanza and Kindle. Instead of allowing freeform scrolling around the image in the previous example, UIScrollView can skip to defined “pages” of the view (which are multiples of the view’s Bounds).

The most important difference between this example and Listing 4-4 is setting PagingEnabled = true (which can be done in code or using the checkbox in Interface Builder). Figure 4-7 shows how the three Frames relate to the UIScrollView and the iPhone’s screen.

## LISTING 4-4: Paging with UIScrollView (ScrollView02/Main.cs)

```
RectangleF scrollFrame = MyScrollView.Frame;
scrollFrame.Width = scrollFrame.Width * 3; // 3 pages
MyScrollView.PagingEnabled = true;
MyScrollView.ContentSize = scrollFrame.Size;
MyScrollView.ShowsHorizontalScrollIndicator = false;

RectangleF frame = MyScrollView.Frame;
frame.X = 0; // left-most 'page'
UITextView textView = new UITextView (frame);
```
