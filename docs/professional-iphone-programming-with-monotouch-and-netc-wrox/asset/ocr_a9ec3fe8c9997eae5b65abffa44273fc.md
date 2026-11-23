# # IMAGE PICKING AND THE SIMULATOR

The simulator by default does not contain any images. This results in your inability to select an image from the image picker. To add images you can use the built-in Safari application to select an image and save it to the simulator. Your saved images then show up in the simulator.

# # Handling a Picked Image

Once an image has been picked, you want to grab the information from the info dictionary and handle what to do with the selected image. The dictionary uses the keys UIImagePickerControllerMediaType, UIImagePickerControllerOriginalImage, UIImagePickerControllerEditedImage, UIImagePickerControllerCropRect, and UIImagePickerControllerMediaURL. The dictionary does not include all the keys listed, so you need to check if they exist before using them. The keys exist depending on whether the image is edited and whether the image is actually a video.

For now you will only be using the UIImagePickerControllerMediaType and UIImagePickerControllerOriginalImage keys because this is all the information given when you select an image from a photo album. Using the UIImagePickerControllerOriginalImage key on the info dictionary gives you back an NSObject. You need to create the key as an Objective-C style object so you have to use NSString instead of just a String since you are interacting directly with the Objective-C bindings. Because you know this is a UIImage object you can cast it to that type. To show that this is the image picked, Listing 10-5 puts the newly picked image within an image view too.

```
LISTING 10-5: Handle a picked image

public override void FinishedPickingMedia (UIImagePickerController picker,
    NSDictionary info)
{
    var originalImage = new NSString("UIImagePickerControllerOriginalImage");
    UIImage image = (UIImage) info[originalImage];
    UIImageView imageView = new UIImageView(new RectangleF(0f, 0f,
        320f, 460f));

    imageView.Image = image;
    _mvc.View.AddSubview(imageView);

    _mvc.DismissModalViewControllerAnimated(true);
    Console.WriteLine ("Did finish picking media");
}
```

Sometimes you may want to restrict what source the users get their images from when provided with an image picker. The three different source types are defined in the