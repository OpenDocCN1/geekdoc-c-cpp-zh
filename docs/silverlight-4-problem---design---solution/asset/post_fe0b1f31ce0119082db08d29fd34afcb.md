
```csharp
{
    internal sealed class MeasurementMetadata
    {
        private MeasurementMetadata()
        {
        }

        public int id;

        [Required]
        [Display(Name = "Measurement Name:")]
        public string measurement_name;

        public EntitySet<MeasurementLogEntry> MeasurementLogEntries;

        [Include]
        public EntitySet<MeasurementsUnits> MeasurementsUnits;

        [Required]
        public int user_id;

        [Include]
        public MeasurementCalculator Calculator;
    }
}

[MetadataTypeAttribute(typeof(MeasurementsUnits.MeasurementsUnitsMetadata))]
public partial class MeasurementsUnits
{
    internal sealed class MeasurementsUnitsMetadata
    {
        private MeasurementsUnitsMetadata()
        {
        }

        public int id;

        public Measurement Measurement;
        public int measurement_id;

        [Include]
        public MeasurementUnit MeasurementUnit;

        public int unit_id;
    }
}
```

Code snippet MeasurementService.metadata.cs

The remaining operations required for management of both measurements and log entries are the same as you have seen in previous chapters, so I won't bother covering the details of these again here. Instead, it's time to shift the focus to the handling of the current image. Image-uploading will require a couple of major areas of code. Users will need to be able to select an image file from their local hard drive and upload the raw bytes to the web server. That piece of code will be covered in the code behind discussion. At the web server level, however, you need to have code running that will save the uploaded image to a predetermined directory. There are several ways to accomplish this task. One way is to design a web service with a specific image-uploading method. This, however, can sometimes lead to a lot of overhead for the web service payload. Another more optimized solution is to create a new generic ASP.NET request handler. For the FitnessTrackerPlus application, you will make use of the custom handler solution. If you are not familiar with custom handlers, you should be sure to check out Wrox Professional ASP.NET 3.5 in C# and VB.NET (ISBN: 978-0470187579). For your needs, you will be creating a rather trivial handler, so this shouldn't be terribly difficult. In order to get started building the handler, just right-click on the ASP.NET project and select the “add new item” option. Once the wizard is up, you will want to select a new Generic Handler, as shown in Figure 7-5.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_319_0.png)

You can go ahead and call this new handler ImageUpload.ashx. Next you need to implement the ProcessRequest method of the IHttpHandler interface. In the following code, the file name being uploaded will reside in the query string and I should be using the naming convention outlined in the design earlier. After extracting the file name, you simply create the new file in the UploadedImages directory and write the raw image file bytes that exist in the Request.InputStream object.

```csharp
[WebService(Namespace = "http://fitnesstrackerplus.com/")]
[WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
public class ImageUpload : IHttpHandler
{
    public void ProcessRequest(HttpContext context)
    {
        try
        {
            string file_name = context.Request.QueryString["file_name"];

            if (!String.IsNullOrEmpty(file_name))
            {
                // Check if file exists on server if it does delete it
                if (File.Exists(context.Server.MapPath(String.Format
                    ("~/UploadedImages/{0}", file_name))))
                    File.Delete(context.Server.MapPath(String.Format
                    ("~/UploadedImages/{0}", file_name)));

                FileStream file = File.Create(context.Server.MapPath
                    (String.Format("~/UploadedImages/{0}", file_name)));

                byte[] image_buffer = new byte[4096];
                int bytes_read = 0;

                while ((bytes_read = context.Request.InputStream.Read
                    (image_buffer, 0, image_buffer.Length)) != 0)
                    file.Write(image_buffer, 0, bytes_read);

                file.Close();
            }
        }
        catch (Exception ex)
        {
        }
    }

    public bool IsReusable
    {
        get { return false; }
    }
}
```

Code snippet ImageUpload.ashx.cs

There are two things to watch out for here:

- You must not forget to actually create the directory in the ASP.NET project structure.
- You need to ensure that the ASP.NET worker process has been given write access to this new directory. Otherwise, an exception will be thrown on any of the File operations being executed.

If you are using a shared hosting solution, you will need to work with the appropriate technical support personnel to ensure that you can create this directory with the appropriate permissions setup. When the server code to handle saving the uploaded image is complete, you then need to modify the code that returns the current image to the client. After the service code is generated by default, you are left with a GetMeasurementImages query method that returns an IQueryable object. Users should have only one image tied to any particular entry date, so you should replace this generated method with the one shown in the following code to ensure that only one image is returned for the specified entry date and user.

```csharp
public MeasurementImage GetMeasurementImage(int user_id, DateTime entry_date)
{
    return this.DataContext.MeasurementImages.Where(e => e.user_id == user_id &&
        e.entry_date.Date ==
        entry_date.Date)
        .SingleOrDefault();
}
```

Code snippet MeasurementService.cs

That pretty much takes care of the measurement log business logic, so let's move on to implementing the code behind and control event handlers including the Silverlight client code that actually will be responsible for pushing the raw uploaded image data to your newly created handler.

## User Interface Code Behind

The first thing to work on in the code behind is the Loaded event. First, you need to load all available measurements into the ComboBox control, so that users will be able to create new measurement log entries.

```csharp
context.Load<FitnessTrackerPlus.Web.Data.Measurement>(context.GetMeasurementsQuery(Globals.CurrentUser.id),
    LoadBehavior.RefreshCurrent, (MeasurementsLoaded) =>
    {
        if (!MeasurementsLoaded.HasError)
        {
            Measurements.ItemsSource = MeasurementsLoaded.Entities;
            Measurements.SelectedIndex = 0;
        }
    }, null);
```

Code snippet MeasurementLog.xaml.cs

In addition to loading the control, you need to create a new lambda expression to handle the SelectionChanged event. The lambda expression will simply make a call to the CreateMeasurementLogEntry method passing in the selected measurement.

```csharp
Measurements.SelectionChanged += (se, ev) =>
{
    FitnessTrackerPlus.Web.Data.Measurement selected = Measurements.SelectedItem
    as FitnessTrackerPlus.Web.Data.Measurement;
    if (selected.id > 0)
        CreateMeasurementLogEntry(selected);
});
```

Code snippet MeasurementLog.xaml.cs

Once again, the DomainDataSource control will be used to bind measurement log entries to the DataGrid control. The required ControlParameter for handling date selection on the GlobalCalendar control was added in the XAML code. The GetMeasurementLogEntries method still requires the current user ID as a parameter, so you will also need to manually add the user ID parameter to the DomainDataSource QueryParameters collection as shown:

```csharp
Parameter user_id = new Parameter();
user_id.ParameterName = "userId";
user_id.Value = Globals.CurrentUser.id;

// Ensure that the user_id parameter is set for the DomainDataSource control before
// the query is executed
MeasurementData.QueryParameters.Add(user_id);
```

Code snippet MeasurementLog.xaml.cs

Just as you did for the exercise log page, you will also set up a custom binding for the ProgressBar control so that it will automatically be made visible whenever the current DomainContext is loading data. You've seen this code already, so I won't bother going through it again. Just remember that in order for it to work, you must make use of the ProgressBarVisibilityConverter class to convert the bool IsLoading property to a valid Visibility value.

As far as the various event handlers required for handling Delete and Select/Deselect operations on the DataGrid, they will all be implemented the same way as they have been in the previous log pages, so there is no need to cover them again here.

Creating new log entries is very similar to what was done for the previous log pages. You've seen that the measurements ComboBox control is set up to handle the SelectionChanged event and call into the private CreateMeasurementLogEntry method, as shown in the following code:

```csharp
private void CreateMeasurementLogEntry(FitnessTrackerPlus.Web.Data.Measurement
    measurement)
{
    MeasurementLogEntry entry = new MeasurementLogEntry();
    IEnumerator units = measurement.MeasurementsUnits.GetEnumerator();
    units.MoveNext();
    entry.measurement_id = measurement.id;
    entry.entry_date = Globals.SelectedDate;
    entry.user_id = Globals.CurrentUser.id;
    entry.unit_id = (units.Current as MeasurementsUnits).unit_id;
    context.MeasurementLogEntries.Add(entry);
}
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_322_0.png)

![](img/48bd489c833bd759ce4dd6ba5f9656fe_322_1.png)
