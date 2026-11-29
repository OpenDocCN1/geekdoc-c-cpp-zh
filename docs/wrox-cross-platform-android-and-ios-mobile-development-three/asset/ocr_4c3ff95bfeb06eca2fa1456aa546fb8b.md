# LISTING 10-11 (continued)

```
{
    this.Frame = new RectangleF(0f, 0f, 320f, 480f);
    this.Transform = CGAffineTransform.MakeRotation((float)(Math.PI / 2));

    UIButton button = UIButton.FromType(UIButtonType.RoundedRect);
    button.SetTitle("Pause", UIControlState.Normal);
    button.Frame = new RectangleF(65f, 360f, 190f, 32f);
    button.TouchUpInside += delegate(object sender, EventArgs e) {
        Console.WriteLine ("Paused the video");
        mvc.mPlayer.Pause();
    });

    this.AddSubview(button);
}
}
```

Figure 10-16 shows the overlay view created in Listing 10-11.

# Picking a Video

To allow a user to pick from a list of videos that are stored on the device, you use the UIImagePickerController you became familiar with earlier in the chapter. Because the video functionality for the iPhone is very similar to the camera functionality, it's no surprise to see that the video functionality is part of the UIImagePickerController class.

![](bbox=[0.52, 0.38, 0.97, 0.6])

# FIGURE 10-16

In Listing 10-6 you used the method IsSourceTypeAvailable to determine if the device has a camera. Because video functionality is limited to the iPhone 3GS model, simply finding out if there is a camera is not enough. This is where the static method AvailableMediaTypes on the UIImagePickerController class comes in handy.

The AvailableMediaTypes method accepts a source type and returns an array of media types that the device has available. The media type of an image is public.image and the type of a video is public.movie. If the method returns the public.movie type, you can set your instance of the UIImagePickerController's MediaTypes property to only have the public.movie media type. Listing 10-12 shows the picker being set in this way.

# LISTING 10-12: Picking a video with an image picker controller

```
if (HasVideoSupport())
{
    UIImagePickerController picker = new UIImagePickerController();
    picker.SourceType = UIImagePickerControllerSourceType.PhotoLibrary;
    picker.MediaTypes = new []{"public.movie"};
    picker.Delegate = new MyImagePickerDelegate(this);
}
```