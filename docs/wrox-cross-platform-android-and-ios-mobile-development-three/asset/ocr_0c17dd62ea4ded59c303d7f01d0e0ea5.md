# LISTING 13-9 (continued)

```
{
appd=app;
image = UIImage.FromFile("GoldenGate.jpg");
appd.Image.Image = image;
appd.Image.UserInteractionEnabled = true;

UITapGestureRecognizer doubletap = new UITapGestureRecognizer();
doubletap.NumberOfTapsRequired = 2;
doubletap.AddTarget(this,
new MonoTouch.ObjCRuntime.Selector("DoubleTapSelector"));
appd.Image.AddGestureRecognizer(doubletap);
}
[Export("DoubleTapSelector")]
public void DoubleTap (UIGestureRecognizer sender)
{
var locInView = sender.LocationInView(sender.View);
appd.Text.Text += "\n[DoubleTap] " + sender.State +
" Location: " + locInView.X + "," + locInView.Y;
}
public override bool ShouldAutorotateToInterfaceOrientation
(UIInterfaceOrientation toInterfaceOrientation)
{
return true;
}
}
```

When you double-tap anywhere in the image, the DoubleTap() method is called once and
the coordinates will be added to the scrolling text area. This is called a discrete gesture. The
UILongPressGestureRecognizer also represents a discrete gesture that generates only one message
to the Selector.

Similar code can be used to react to other gestures such as pinch and pan. Listings 13-10 and
13-11 show how to respond to pinch and pan, respectively. There is a very important dif-
ference between the UITapGestureRecognizer and the UIPinchGestureRecognizer and
UIPanGestureRecognizer: these latter gestures take place over time and multiple action messages
are sent to the Selector as the gesture is taking place. These are called continuous gestures and
they require more complex Selector code that checks the state property to help decide what to do
with each message and to detect when the gesture has completed (either successfully or if it fails).

# LISTING 13-10: Pinch gesture (iPad06/MyViewController.cs)

```
public Initialize ()
{
// ... image setup code ...
UIPinchGestureRecognizer pinch = new UIPinchGestureRecognizer();
pinch.AddTarget(this, new MonoTouch.ObjCRuntime.Selector("PinchSelector"));
appd.Image.AddGestureRecognizer(pinch);
}
[Export("PinchSelector")]
public void Pinch (UIGestureRecognizer sender)
```