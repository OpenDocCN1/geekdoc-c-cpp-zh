![](bbox=[0.126, 0.106, 0.513, 0.313])

![](bbox=[0.536, 0.106, 0.923, 0.313])

# LISTING 10-11: Overlaying a view on a video player

```
public MPMoviePlayerController mplayer;

public override void ViewDidLoad ()
{
    base.ViewDidLoad ();

    var button = UIButton.FromType(UIButtonType.RoundedRect);
    button.Frame = new RectangleF(0f, 20f, 320f, 40f);
    button.SetTitle("Play Video", UIControlState.Normal);
    button.TouchUpInside += delegate(object sender, EventArgs e)
    {
        PlayMovie ();
    };

    var windows = UIApplication.SharedApplication.Windows;
    if (windows.Count () > 1)
    {
        var moviePlayerWindow = UIApplication.SharedApplication.KeyWindow;
        var customView = new MyOverlayView(this);
        moviePlayerWindow.AddSubview(customView);
    }

    this.View.AddSubview(button);
}

void playMovie ()
{
    var url = NSUrl.FromFilename("video.mp4");
    mplayer = new MPMoviePlayerController(url);
    mplayer.Play ();
}

...

public class MyOverlayView : UIView
{
    public MyOverlayView (MainViewController mvc)
```