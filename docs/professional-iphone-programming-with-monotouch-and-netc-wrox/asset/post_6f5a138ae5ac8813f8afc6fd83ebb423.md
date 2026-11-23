
## Programming the iPad

### WHAT'S IN THIS CHAPTER?

- Short history of the iPad
- Learning how iPad differs from iPhone
- Using some of the new controls
- Building a Universal Application

On January 27, 2010, Apple announced the eagerly anticipated iPad tablet computer running the iPhone OS, and on April 3 the device first went on sale. The iPad falls into a category between a laptop and a mobile phone. It is the first large-screen device from Apple that runs the iPhone Operating System, with roughly four times the screen area of the iPhone and iPod Touch.

In this Chapter you learn what the capabilities of the device are, what new APIs and controls have been introduced that you can use in iPad-specific applications, and how to build applications that work on both iPad and iPhone devices.

### THE iPAD DEVICE

The iPad is a tablet computer running the iPhone Operating System. It has a 9.7-inch LED backlit multi-touch display and is powered by a 1-gigahertz ARM processor designed by Apple and referred to as the A4. Connectivity is supported via a 30-pin standard iPhone connector, Bluetooth 2.1 support, and 802.11n Wi-Fi networking. A separate model adds support for 3G network connectivity. Figure 13-1 shows the iPad next to an iPhone, demonstrating the difference in the size of the screen and the on-screen keyboard.

![](img/8b5a616556444d23bb432b7d662a9d57_307_0.png)

FIGURE 13-1

The biggest change with the iPad is its screen resolution of 1024x768. This is an increase from the iPhone and iPod Touch's 480x320 screen resolution. The question for a developer is “What should I do with the additional screen real estate?” For a game application, the strategy will most likely involve providing more visual detail in the application, more control presented to the user, and more status information within the game. For productivity applications, you can take advantage of some new controls and APIs.

The iPad brings a variety of new hardware and user interface capabilities to the iPhone OS platform, such as:

- Split views allow two custom views to be presented side-by-side. These can be used along with master detail views and navigation-based interfaces.
- Popovers allow for data to be presented on top of existing views in a temporary fashion. Popovers are useful for menus and palettes.
- New presentation styles are available for modally presented views.
- Toolbars can now be placed at the top and bottom of a view and can contain more information due to the increased screen size.
- Gesture recognition is now part of the UIKit framework, making it easy to support pinch, pan, tap, rotate, and the long press in your applications.
- Custom input views are now supported. The custom input view slides up from the bottom of the screen when the view becomes the first responder (as the on-screen keyboard does). Previously, text fields and text views supported only the keyboard as the input view, but on the iPad you can provide your own custom input methods.
- Custom input accessory views are also available. An input accessory view is a view that is attached to the top of an input view (such as the Previous and Next buttons attached to the keyboard when entering data on a web form in Safari). It slides in with the input view when the object becomes the first responder. This allows you to add a custom toolbar to the top of the virtual keyboard.
- There is new support for text display and input:
  - Sophisticated text display and layout has been added in the Core Text framework.
  - The UIKit framework includes enhancements to support custom views, a new UITextChecker class for spell checking, and support for new custom commands in editing menus.
- External displays and projectors can be detected and content can be displayed on the second screen.
- There is support for files and documents. This is needed for productivity style applications.
- The UIKit framework has been enhanced to support creating PDF content from an application.

### WHAT MAKES AN IPAD APPLICATION?

An iPhone OS application identifies itself as an iPad application via the `UIDeviceFamily` entry in the `Info.plist` configuration file. The number “1” indicates iPhone/iPod Touch support, the number “2” indicates iPad support, and supplying both means the application runs on all iPhone OS devices.

```xml
<key>UIDeviceFamily</key>
<array>
    <string>1</string>
    <string>2</string>
</array>
```

When you create an iPad application in MonoTouch, this file and entry is created for you automatically. You can choose to support iPhone, iPad, or both via the Project Options as shown in Figure 13-2, and the `Info.plist` entry is automatically adjusted. Unless otherwise specified, the examples in the chapter download all target the iPad only.

![](img/8b5a616556444d23bb432b7d662a9d57_308_0.png)

If you change this setting in a well-written existing iPhone application (that already has a flexible user interface layout) it should run at the full iPad resolution without further changes. This configuration entry is the smallest possible difference between an iPhone and iPad application.

Of course you want your iPad application to be optimized for the device — and the rest of this chapter shows you how to do that.

### Device Orientation Support

One important feature of the *iPad Human Interface Guidelines* is that all iPad applications must operate in any device orientation. Although some iPhone applications already support portrait and landscape orientations (the built-in applications such as Mail and Safari are good examples), even they support only three views: Portrait, LandscapeRight, and LandscapeLeft. To conform to Apple’s guidelines, iPad applications are expected to work in the PortraitUpsideDown position as well.

When your application rotates you must then ensure your views will resize appropriately, which can be simple or complex depending on how you build your user interface. When developing iPhone applications, you can often create and use a UIViewController object directly; however, to override the autorotation behavior for an iPad application you always need to create a subclass as shown in Listing 13-1.

```
LISTING 13-1: Overriding ShouldAutorotateToInterfaceOrientation (iPad01\MyViewController.cs)

[Register("MyViewController")]
public class MyViewController : UIViewController
{
    public MyViewController () { }

    public override bool ShouldAutorotateToInterfaceOrientation
        (UIInterfaceOrientation toInterfaceOrientation)
    {
        return true;
    }
}
```

To see this work you need to place some controls on this UIViewController and add it to your window. On each control you need to set the AutoresizingMask property to indicate how the control’s shape and position should change when the device is rotated. Listing 13-2 contains two autoresizing examples:

- A UITextView that has flexible Left, Top, Right, and Bottom margins. This means the control keeps the same Height and Width but the position changes in proportion to its original place in the window.
- A UIScrollView that has flexible Height and Width, which implies that the margins are “fixed” and will remain “anchored” to the edges of the window regardless of orientation.

```
LISTING 13-2: FinishedLaunching (iPad01\Main.cs)

text = new UITextView();
text.Text = "Golden Gate Bridge,\nSan Francisco";
text.Font = UIFont.FromName("Helvetica", 36f);
text.Frame = new System.Drawing.RectangleF(200, 40, 400, 100);
text.AutoresizingMask = UIViewAutoresizing.FlexibleLeftMargin
    | UIViewAutoresizing.FlexibleTopMargin
    | UIViewAutoresizing.FlexibleRightMargin
    | UIViewAutoresizing.FlexibleBottomMargin;
text.ScrollEnabled = false;
text.Editable = false;
// create image
UIImage image = UIImage.FromFile("GoldenGate.jpg");
UIImageView imageView = new UIImageView(image);
// assign image to image view
imageView.Image = new UIImageView(image);
// assign to scrollview
customScrollView = new UIScrollView(this.window.Bounds);
customScrollView.AutoresizingMask = UIViewAutoresizing.FlexibleHeight
| UIViewAutoresizing.FlexibleWidth;
customScrollView.AddSubview(imageView);
customScrollView.ContentSize = imageView.Frame.Size;
customScrollView.ViewForZoomingInScrollView = delegate (UIScrollView sender)
{
    return imageView;
});
customViewController = new MyViewController();
customViewController.Add(customScrollView);
customViewController.Title(text);
window.AddSubview (customViewController.View);
```

Figure 13-3 shows the image and text rotating and re-centering to match the device orientation.

![](img/8b5a616556444d23bb432b7d662a9d57_310_0.png)

FIGURE 13-3

You can use any combination of UIViewAutoresizing values to create the layout behavior you need, and if that does not provide sufficient control you can subscribe to notifications about orientation change events and write custom code to resize and re-layout your classes manually.
