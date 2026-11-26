
context.SubmitChanges((ChangesSubmitted) =>
{
    if ((ChangesSubmitted.HasError)
    MeasurementData.Load();
}), null);
}

### Code snippet MeasurementLog.xaml.cs

Of course, this method is shared by both the measurements ComboBox control as well as the Click event handler of the custom measurement button. As you can see, a default unit of measure is assigned before creating the entry. You can use the first unit of measure in the collection because the MeasurementsUnits entity list was returned along with the selected measurement through the use of the custom DataLoadOptions in the LINQ query.

The final area of concern for the code behind is the image-uploading feature that is invoked when users click the update image Button control. The Click event handler needs to perform the following actions:

- Display the OpenFileDialog control, so that users can choose an image from their hard drive
- Upload the raw image bytes to the custom ASP.NET ImageUpload handler
- Add an entry to the measurement_images table
- Refresh the image currently displayed on the page.

First up on the list is the Silverlight OpenFileDialog control. Silverlight provides this useful control, so that you can give your users the ability to select and open files from their own hard drive in a Silverlight application. You want users to only be able to select from image types that are supported by Silverlight, so to be safe you should set the Filter property of the control to a filter string that allows for only .png and .jpg file types, as shown in the following code:

```
OpenFileDialog dialog = new OpenFileDialog();
dialog.Multiselect = false;
dialog.Filter = "Supported Images (*.png, *.jpg)|*.png;*.jpg|PNG Images
(*.png)|*.png|JPG Images (*.jpg)|*.jpg";
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_323_0.png)

### Code snippet MeasurementLog.xaml.cs

After opening the file, you should check the file size because the design calls for a file size restriction of no more than 500KB. The control provides some basic file information, so checking the file size is as simple as checking the Length property of the file that was selected.

```
if (dialog.File.Length > 512000)
MessageBox.Show("Only images up to 500KB are supported");
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_323_1.png)

### Code snippet MeasurementLog.xaml.cs

The next step is to modify the file name, so that it adheres to the naming conventions outlined in the design step. A simple String.Format method call that combines the selected date, user ID, and file extension will do the trick.

```
string finalFileName = "";
finalFileName = String.Format("{0}(1)_measurement_image{2}",
Globals.CurrentUser.id, Globals.SelectedDate.ToString("MM_dd_yyyy"),
dialog.File.Extension);
```

The only piece of the original file name that should remain intact is the file extension itself. After you have the proper name created, it's time to upload the raw bytes of the file to the custom ASP.NET handler created earlier. This involves making use of the WebClient class in the System.Net namespace. You just need to create a new URI to the handler and be sure to set up the query string variable to the newly created file name. The following code opens up the connection to the handler:

```
WebClient client = new WebClient();
client.OpenWriteAsync(new Uri(String.Format("http://localhost:1154/
ImageUpload.ashx?file_name={0}",
finalFileName), UriKind.Absolute));
```

Because opening the connection to the handler is an asynchronous operation, the bulk of the image-uploading code will reside in the OpenWriteCompleted event handler. In this handler, the file is opened and the raw bytes are read from the file and written out to the newly created handler connection. After the file is written to the stream, both the file and connection handlers are closed.

```
client.OpenWriteCompleted += (s, ev) =>
{
    if (ev.Error == null)
    {
        FileStream file_stream = dialog.File.OpenRead();
        byte[] image_buffer = new byte[4096];
        int bytes_read = 0;

        if (file_stream != null)
        {
            while ((bytes_read = file_stream.Read(image_buffer, 0,
            image_buffer.Length)) > 0)
                ev.Result.Write(image_buffer, 0, bytes_read);

            file_stream.Close();
            ev.Result.Close();
        }
    }
};
```

With the image upload complete, you then need to ensure that the measurement_images table is updated to reflect the new image that has been assigned to the selected entry date. This requires you to make use of the current DomainContext that was loaded earlier and submit the changes to the MeasurementImages entity list.

```csharp
context.MeasurementImages.Add(new MeasurementImage
{
    entry_date = Globals.SelectedDate,
    user_id = Globals.CurrentUser.id,
    file_name = finalFileName
});
context.SubmitChanges();
```

Finally, it's time to actually update the image that is currently being displayed to the user. Because the images will all reside in the UploadedImages directory on the web server, you should be able to simply create a new BitmapImage object pointing to the correct URI and set the Source property of the Image control to the new BitmapImage. Before creating the URI, you should set up a conditional compiler statement to ensure that during debugging you are setting the URI to the localhost:port address and that when a release mode build is created, the URI will point to the production FitnessTrackerPlus address.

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

There is one last problem with the previous code. If a user has selected a given date and uploads the wrong image file by mistake, he or she can easily click the Update Image button to upload another image. Unfortunately, only the previously uploaded image will again be displayed. This occurs because you are not changing the file name when the second image is uploaded. Because the file name has not changed, Silverlight takes it upon itself to cache the previous image. Only a complete browser refresh seems to fix the issue. Luckily, there is something else you can do in the code to help in this situation. The BitmapImage object exposes a CreateOptions property that actually will let you manipulate the default caching mechanism used for the image. So by adding one more line of code before setting the Source property of the CurrentImage control, you can be assured that the last uploaded image will always be the one displayed.

```
// This is necessary to ensure that Silverlight refreshes the image even though
// the file name remains the same
updatedImage.CreateOptions = BitmapCreateOptions.IgnoreImageCache;
CurrentImage.Source = updatedImage;
```

### Code snippet MeasurementLog.xaml.cs

Another thing to watch out for: although you have a ControlParameter set up on the DomainDataSource to take care of refreshing the measurement log entries when the user selects a new date from the GlobalCalendar control, you don't have a mechanism in place to also refresh the CurrentImage control. The following code in the SelectionChanged event handler ensures that the latest image is being displayed for the newly selected date.

```
Calendar.SelectedDatesChanged += (se, ev) =>
    {
        if (Calendar.SelectedDate.HasValue)
        {
            Globals.SelectedDate = Calendar.SelectedDate.Value;
            LoadCurrentImage();
        }
    };
```

```
private void LoadCurrentImage()
{
    context.Load<MeasurementImage>(context.GetMeasurementImageQuery(
        Globals.CurrentUser.Id, Globals.SelectedDate),
        MergeOption.OverwriteCurrentValues, (ImageLoaded) =>
    {
        if (!ImageLoaded.HasError)
        {
            IEnumerator<MeasurementImage> enumerator =
            ImageLoaded.Entities.GetEnumerator();
            enumerator.MoveNext();
            MeasurementImage image = enumerator.Current;
            if (image != null)
            {
                BitmapImage updatedImage = null;
                #if DEBUG
                updatedImage = new BitmapImage(new
                    Uri(String.Format("http://localhost:1154/UploadedImages/{0}*",
                    image.file_name), UriKind.Absolute));
                #else
                updatedImage = new BitmapImage(new
                    Uri(String.Format("http://fitnesstrackerplus.com/UploadedImages/{0}*",
                    image.file_name), UriKind.Absolute));
                #endif
                updatedImage.CreateOptions =
                BitmapCreateOptions.IgnoreImageCache;
            }
        }
    });
}
```
