UIImagePickerControllerSourceType enumeration as SavedPhotosAlbum, PhotoLibrary, and Camera.

+   - The SavedPhotosAlbum is a list of images that have been saved from an external source, such as Safari or through another application, and have not been created from the camera.
+   - The PhotoLibrary contains all the photos that are taken with the camera and also all the photos that may be synced to the device.
+   - The Camera source triggers that the source of the image will be a picture taken straight from the camera.

> > Images taken with the camera through an application are not persisted in the other photo libraries, so it is a good idea to save the original image.

# # Creating an Image from the Camera

Using the camera to take images can be a great way of getting impromptu images from a user as and when necessary. Because iPod Touch devices do not include a camera, you need to check whether a user can use the camera functionality from within your application. The UIImagePickerController gives you the functionality to do this programmatically so you can handle the situation if it were to happen.

> > The iPhone simulator does not support the camera feature; therefore, you need to do any testing with the camera on an actual device.

To check this functionality programmatically you use the static method IsSourceTypeAvailable and pass in the source type you want to determine is available. In this example you pass in the source type Camera from the UIImagePickerControllerSourceType enumeration. Once you have successfully found out that a camera exists, you simply set the UIImagePickerController’s source type to Camera. If a camera doesn’t exist, you just show an error message. Listing 10-6 shows a way of validating the presence of a camera and displaying it.

```
LISTING 10-6: Picking an image from the camera

var cameraType = UIImagePickerControllerSourceType.Camera;
if (UIImagePickerController.IsSourceTypeAvailable(cameraType))
{
    UIImagePickerController picker = new UIImagePickerController();
    picker.SourceType = cameraType;
    picker.Delegate = new MyImagePickerDelegate(this);
    this.PresentModalViewController(picker, true);
}
else
{
    using (var alert = new UIAlertView("Whoops", "No Camera found",
```