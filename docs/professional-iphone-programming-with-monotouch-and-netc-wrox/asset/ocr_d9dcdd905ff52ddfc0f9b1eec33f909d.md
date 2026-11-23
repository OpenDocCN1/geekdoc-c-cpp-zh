# UIView

Although not an exact parallel, the `UIView` class has some similar characteristics to the User Control concept in ASP.NET, WinForms, and WPF.

`UIView` is the base class of every other control in the UIKit framework — it is responsible for both rendering content to the screen and responding to touch events within its bounds. A `UIView` can also contain other `UIView` instances — which are referred to as sub-views — as in a deep hierarchy as required. The parent (or supervisor) manages its sub-views’ sizes and positions and may also respond to events that are not handled by a sub-view.

In *very simple* applications (such as many of the control-specific examples in this book) a `UIView` (or subclass) may be added directly to the `window` for display and user interaction. Most applications require more complex view handling, which is done by `UIViewController`s such as the `UINavigationController` covered in this chapter and the `UITabBarViewController` covered in Chapter 6. `UIViewController` orchestrates all the different views in your application: showing and hiding them as appropriate and resizing them when the device’s orientation changes.

As mentioned previously, an application should have only one `UIWindow`; the remainder of the views you add to your project will be a `UIView`, a `UIViewController`, or one of their subclasses. The key members to know on `UIView` are:

+   - **Bounds**: Location and size of the view in the view’s coordinate system within its frame rectangle; that is, the default origin is (0, 0) at the top left of the screen.
+   - **Frame**: Position and size of the view in the coordinate system of its containing supervisor.
+   - `UIView(frame:)`: Constructor for `UIView` that requires a `RectangleF` to set its size.
+   - `AddSubview`: Adds the supplied `UIView` instance as a sub-view to the current view. The new view is displayed on top of any existing sub-views and is positioned according to its `Frame` or `Bounds` property.

> The `Bounds` and `Frame` properties are of type `System.Drawing.RectangleF` in MonoTouch, not `CGrect` from the CoreGraphics framework (which is what the underlying Objective-C methods accept). This is one of many examples where MonoTouch makes iPhone development more familiar to .NET developers by using familiar classes wherever possible.

# DATA VIEW CONTROLS

The Interface Builder Data Views library category contains a number of different types of views, including some important classes that deserve their own chapters: `UITableView` (Chapter 6), `UIMapView` (Chapter 8), and `UIImageView`, which is covered in Chapter 10. The rest are discussed in this section.

# UIWebView

The `UIWebView` control allows you to embed web content in your application: Internet-based web sites, HTML files distributed in your application, or dynamically generated HTML strings. It is