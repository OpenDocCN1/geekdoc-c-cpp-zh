With the image upload complete, you then need to ensure that the measurement_images table is updated to reflect the new image that has been assigned to the selected entry date. This requires you to make use of the current DomainContext that was loaded earlier and submit the changes to the MeasurementImages entity list.

```
```csharp
context.MeasurementImages.Add(new MeasurementImage
{
    entry_date = Globals.SelectedDate,
    user_id = Globals.CurrentUser.id,
    file_name = finalFileName
});
context.SubmitChanges();
```
```

Finally, it's time to actually update the image that is currently being displayed to the user. Because the images will all reside in the UploadedImages directory on the web server, you should be able to simply create a new BitmapImage object pointing to the correct URI and set the Source property of the Image control to the new BitmapImage. Before creating the URI, you should set up a conditional compiler statement to ensure that during debugging you are setting the URI to the localhost:port address and that when a release mode build is created, the URI will point to the production FitnessTrackerPlus address.

```
```csharp
BitmapImage updatedImage = null;
#if DEBUG
    updatedImage = new BitmapImage(new
    Uri(String.Format("http://localhost:1154/UploadedImages/{0}",
    finalFileName), UriKind.Absolute));
#else
    updatedImage = new BitmapImage(new
    Uri(String.Format("http://fitnesstrackerplus.com/UploadedImages/{0}",
    finalFileName), UriKind.Absolute));
#endif
CurrentImage.Source = updatedImage;
```
```

There is one last problem with the previous code. If a user has selected a given date and uploads the wrong image file by mistake, he or she can easily click the Update Image button to upload another image. Unfortunately, only the previously uploaded image will again be displayed. This occurs because you are not changing the file name when the second image is uploaded. Because the file name has not changed, Silverlight takes it upon itself to cache the previous image. Only a complete browser refresh seems to fix the issue. Luckily, there is something else you can do in the code to help in this situation. The BitmapImage object exposes a CreateOptions property that actually will let you manipulate the default caching mechanism used for the image. So by adding one more line of code before setting the Source property of the CurrentImage control, you can be assured that the last uploaded image will always be the one displayed.