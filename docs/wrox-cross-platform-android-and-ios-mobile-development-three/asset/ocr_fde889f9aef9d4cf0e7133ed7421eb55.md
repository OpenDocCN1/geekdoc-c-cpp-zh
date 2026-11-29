# # Image Scrolling

The built-in Photos application is the most used example of a UIScrollView interface. Listing 4-3 shows the code required to load a large image into a UIScrollView and enable the user to pan and zoom around it.

+   - Bounces: If true, scrolling to the edges of the image will “bounce” beyond the edge of the image before stopping.
+   - BouncesZoom: If true, when you zoom to the minimum or maximum size the content temporarily exceeds the limits before animating to the correct size.
+   - ContentSize: The true size of the content being displayed. The UIScrollView needs to know this so that it can calculate the scroll indicators’ size and position.
+   - IndicatorStyle: Use the UIScrollViewIndicatorStyle enum to select a Black or White scrollbar (or leave it as Default).
+   - MaximumZoomScale: The maximum scaling factor that can be applied to the content. The following example allows expanding the content to four times its original size.
+   - MinimumZoomScale: The minimum scaling factor that can be applied to the content. The following example allows shrinking to a quarter of its original size.
+   - ContentOffset: The current position of the content view’s top-left corner in relation to the UIScrollView, represented as a System.Drawing.PointF.
+   - ZoomScale: The current scaling applied to the content (default is 1.0). Listing 4-3 initially displays the image at 80 percent of its actual size.

The default value for MaximumZoomScale and MinimumZoomScale is 1.0, which means that if neither is set, zooming is effectively disabled.

```
LISTING 4-3: Image Viewing with UIScrollView (ScrollView01/Main.cs)

UIImage image = UIImage.FromFile("GoldenGate.jpg");
UIImageView imageView = new UIImageView(image);
MyScrollView.AddSubview(imageView);
MyScrollView.ContentSize = imageView.Frame.Size;
MyScrollView.MaximumZoomScale = 4f; // four times
MyScrollView.MinimumZoomScale = 0.25f; // one quarter size
MyScrollView.Bounces = false;
MyScrollView.BouncesZoom = false;
MyScrollView.IndicatorStyle = UIScrollViewIndicatorStyle.White;
MyScrollView.ViewForZoomingInScrollView = delegate (UIScrollView sender)
{
    // could use a higher resolution copy here
    return imageView;
};
MyScrollView.ContentOffset = new System.Drawing.PointF(250, 20);
MyScrollView.ZoomScale = 0.8f; // after assigning delegate
```