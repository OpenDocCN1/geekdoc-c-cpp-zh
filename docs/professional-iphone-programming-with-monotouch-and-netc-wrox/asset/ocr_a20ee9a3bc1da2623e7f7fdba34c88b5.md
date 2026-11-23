# LISTING 10-19: A simple animation

```
public override void ViewDidLoad ()
{
    base.ViewDidLoad ();

    var label = new UILabel (new RectangleF (0f, 20f, 320f, 40f));
    label.TextAlignment = UITextAlignment.Center;
    label.Text = "Example Label";
    this.View.AddSubview (label);

    var animation = CABasicAnimation.FromKeyPath ("transform.translation.y");
    animation.To = NSNumber.FromFloat (420f);
    animation.Duration = 3;
    animation.AutoReverses = true;
    animation.Delegate = new MyAnimationDelegate (label);
    label.Layer.AddAnimation (animation, "moveToBottomAndBack");
}

...

public class MyAnimationDelegate : CAAnimationDelegate
{
    public UILabel Label { get; set; }

    public MyAnimationDelegate (UILabel label)
    {
        Label = label;
    }

    public override void AnimationStarted (CAAnimation anim)
    {
        Console.WriteLine ("Animation Started");
        Label.Text = "Animation Started";
    }

    public override void AnimationStopped (CAAnimation anim, bool finished)
    {
        Console.WriteLine ("Animation stopped.");
        Label.Text = "Animation Stopped";
    }
}
```

# Using UIView Animations

Using the basic animation class is a good way of providing simple animations to properties on a UIView. However, creating an individual animation for each property you want to modify can be quite verbose. Using static methods on the UIView class, you can animate a group of controls and properties in one animation.