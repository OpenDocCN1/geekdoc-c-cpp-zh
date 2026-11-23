# LISTING 10-3 (continued)

```
)
...
public class MyImageView : UIImageView
{
    public MyImageView(UIImage image, UIImage imageHighlighted) :
        base(image, imageHighlighted)
    {
    }

    public override void TouchesBegan (NSSet touches, UIEvent evt)
    {
        Console.WriteLine ("Touches began");
        this.Highlighted = true;
    }

    public override void TouchesEnded (NSSet touches, UIEvent evt)
    {
        Console.WriteLine ("Touches ended");
        this.Highlighted = false;
    }
}
```

# Picking an Image

In a lot of applications, the ability to upload an image is often used. What you want is to allow a user to upload an existing photo they have in their photo album. The UIImagePickerController is used as a modal view; this means the user only has the option of selecting an image or canceling the image picker controller.

When you create the UIImagePickerController, you'll want to define your own delegate method, which will inherit the UIImagePickerControllerDelegate class. This enables you to override methods on the class as and when you need to override the default action for the methods. The UIImagePickerControllerDelegate provides two useful methods to override and one deprecated method.

The two methods you want to override are Canceled and FinishedPickingMedia. The Canceled method returns the picker that called the method. The FinishedPickingMedia method returns the picker that called the method as well as a dictionary of info. This dictionary contains key value pairs of information about the selected image, which you use later to handle this selected image. The FinishedPickingImage method is the deprecated method; the FinishedPickingMedia method has taken over the functionality for picking both images and video.

Listing 10-4 shows how you would use the UIImagePickerController and UIImagePickerControllerDelegate to display all photos from your album.

# LISTING 10-4: Getting started with the UIImagePickerController

```
public partial class MainViewController : UIViewController
{
    public override void ViewDidLoad ()
```