# LISTING 10-2: Using UIImageView for Animations

```
public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    var image = UIImage.FromFile("image.png");
    var image2 = UIImage.FromFile("image2.png");
    var image3 = UIImage.FromFile("image3.png");

    var imageViewRectangle = new RectangleF(0f, 20f, image.Size.Width,
        image.Size.Height);
    var imageView = new UIImageView(image);
    imageView.Frame = imageViewRectangle;
    imageView.AnimationImages = new [] {image, image2, image3};
    imageView.AnimationDuration = 4;
    imageView.AnimationRepeatCount = 2;

    imageView.StartAnimating();

    window.AddSubview(imageView);
    window.MakeKeyAndVisible ();

    return true;
}
```

The UIImageView class also provides a way of showing a highlighted image for a set image using the Highlighted property. You will normally want to provide a highlighted image when a user touches an image. To do this you can create your own UIImageView class and override the TouchesBegan and TouchesEnded methods to set the property to true and false, respectively. You must set the UserInteractionEnabled property to true so that it listens for touches. Listing 10-3 shows the initial setup of creating a new MyImageView using the MyImageView with a UIImageView base class.

# LISTING 10-3: Overriding default UIImageView methods

```
public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    var image = UIImage.FromFile("image.png");
    var imageHighlighted = UIImage.FromFile("image2.png");

    var imageView = new MyImageView(image, imageHighlighted);
    imageView.Frame = new RectangleF(0f, 20f, image.Size.Width, image.Size.Height);
    imageView.UserInteractionEnabled = true;

    window.AddSubview(imageView);
    window.MakeKeyAndVisible ();

    return true;
}
```