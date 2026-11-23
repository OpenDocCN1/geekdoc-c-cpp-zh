
parameters to load on the default page, or a relative link to the page you want loaded when the app loads as a result of the tap.

```csharp
void PushChannel_ShellToastNotificationReceived(object sender, NotificationEventArgs e)
{
    StringBuilder message = new StringBuilder();
    string relativeUri = string.Empty;

    message.AppendFormat("Received Toast {0}\n", DateTime.Now.ToShortTimeString());

    // Parse out the information that was part of the message.
    foreach (string key in e.Collection.Keys)
    {
        message.AppendFormat("{0}: {1}\n", key, e.Collection[key]);

        if (string.Compare(
            key,
            "wp:Param",
            System.Globalization.CultureInfo.InvariantCulture,
            System.Globalization.CompareOptions.IgnoreCase) == 0)
        {
            relativeUri = e.Collection[key];
        }
    }

    Dispatcher.BeginInvoke(() => MessageBox.Show(message.ToString()));
}
```

The second and more complex notification is the tile notification. With the tile notification you can update the application tile content. The XML data that you post contains fields for the title on the front of the tile, front of the tile background image, the count for the badge, the title for the back of the tile, the back of the tile background image, and string of content for the back of the tile.

> The images for the background of the tiles must be local resource URIs. The count for the badge cannot exceed 99.

The third and most developer-centric notification type is raw. With the raw notification type you can pass data directly to the app. It will not be delivered if the application is not running.

```csharp
void PushChannel_HttpNotificationReceived(object sender, HttpNotificationEventArgs e)
{
    string message;

    using (System.IO.StreamReader reader =
        new System.IO.StreamReader(e.Notification.Body))
    {
        message = reader.ReadToEnd();
    }

    Dispatcher.BeginInvoke(() =>
    {
        MessageBox.Show(String.Format("Received Notification {0}:\n{1}",
            DateTime.Now.ToShortTimeString(), message));
    });
}
```

## GPS

Windows Phone 7 has built-in functionality for leveraging the geolocation sensors in your device. Using the System.Device.Location namespace and tracking the PositionChanged event of a GeoCoordinateWatcher adds a button to your application bar that will tell you the device's distance from our local derby team, the Lansing Derby Vixens.

The Windows Phone emulator has a great interface for mocking GPS location changes while developing and debugging your app, as shown in Figure 8-20.

```csharp
GeoCoordinate DerbyVixensLocation = new GeoCoordinate(42.7337, -84.5469);
GeoCoordinateWatcher _GeoCoordinateWatcher;

private void DistanceToVixens()
{
    try
    {
        _GeoCoordinateWatcher =
            new GeoCoordinateWatcher(GeoPositionAccuracy.High)
            {
                MovementThreshold = 10 /* 10 meters. */
            };
        _GeoCoordinateWatcher.PositionChanged +=
            GeoCoordinateWatcherPositionChanged;
        _GeoCoordinateWatcher.Start();
    }
    catch
    {
    }
}

private void GeoCoordinateWatcherPositionChanged(object sender,
    GeoPositionChangedEventArgs<GeoCoordinate> e)
{
    _GeoCoordinateWatcher.PositionChanged -=
        GeoCoordinateWatcherPositionChanged;

    GeoCoordinate current =
        new GeoCoordinate(e.Position.Location.Latitude, e.Position.Location.Longitude);
    var metersFromVixens = current.GetDistanceTo(DerbyVixensLocation);
    MessageBox.Show(String.Format("{0:0.00} meters from the Lansing Derby Vixens",
        metersFromVixens));
    _GeoCoordinateWatcher.Stop();
    _GeoCoordinateWatcher.Dispose();
    _GeoCoordinateWatcher = null;
}
```

![](img/a2ee65fa12dec630c30eee1873b57f84_279_0.png)

FIGURE 8-20: Location pane

## Accelerometer

In addition to GPS, Windows Phone 7 devices are outfitted with an accelerometer. The emulator provides a 3-D interface for simulating accelerometer change events, as shown in Figure 8-21.

You can track the movement of the device by capturing the ReadingChanged event on the accelerometer. However, you need to have a delegate to call back to the UI thread if you want to display anything special based on the event. If the application can access the UI thread, the ReadingChanged event handler will call the delegate function; otherwise, it will dispatch the event on the UI thread. You must also make sure that when you are done capturing this data, you stop the accelerometer to preserve battery life.

```csharp
private void LoadAccelerometer()
{
    acc = new Accelerometer();
    acc.ReadingChanged += OnAccelerometerReadingChanged;
    acc.Start();
}

delegate void AccelerometerUITextUpdateDelegate(TextBlock accText, string text);
void AccelerometerUITextUpdate(TextBlock accText, string text)
{
    accText.Text = text;
}

void OnAccelerometerReadingChanged(object sender,
    AccelerometerReadingEventArgs e)
{
    string accelOutput = String.Format("X:{0} \n Y:{1} \n Z:{2}",
        e.X, e.Y, e.Z);
    if (accText.CheckAccess())
    {
        AccelerometerUITextUpdate(accText, accelOutput);
    }
    else
    {
        accText.Dispatcher.BeginInvoke(
            new AccelerometerUITextUpdateDelegate(AccelerometerUITextUpdate),
            accText, accelOutput);
    }
}

private void AccelerometerDataComplete()
{
    acc.Stop();
}
```

![](img/a2ee65fa12dec630c30eee1873b57f84_280_0.png)

FIGURE 8-21: Accelerometer panes

## Web Services

The Derby application is an example of leveraging data over the web to add value to your application. If you don't want to be the central repository for all data exposed to your users, you can leverage web services that exist from other vendors.

As of spring 2011, the Windows Azure Marketplace has more than 16 categories of free and premium data sets that you can consume with content ranging from real estate and mortgage information, to demographics from the U.N., to indicators from the World Bank. The data market is available at https://datamarket.azure.com/.

## SUMMARY

Although the newcomer to the space, the Windows Phone 7 platform has been working hard to implement all of the features expected by a smartphone user, without giving up the Metro design philosophy. Hopefully, you now feel comfortable in the Windows Phone 7 tooling, and can see the parallels between iOS, Android, and Windows Phone 7 when doing UI and back-end development. This chapter covered using sensors, implementing Metro-specific design patterns (such as tiles), calling out to web services, and getting your application submitted for approval to the Marketplace.

This chapter also covered getting the tools you need to develop applications for Windows Phone 7. It covered the UI design patterns found in these applications and discussed how to build your demo application using the .NET Framework and your existing web service. You learned how to leverage the sensors on the device, as well as the framework-specific implementations of offline storage. Finally, you learned the process for getting a developer account and how to prepare to distribute your application.

## Getting Started with BlackBerry

### WHAT'S IN THIS CHAPTER?

- History of BlackBerry
- Getting a BlackBerry development setup
- Creating mobile apps with BlackBerry for Java
- Creating mobile apps with Web Works
- Implementing the Derby App

As with the other chapters in this book, we do not intend to make you an expert BlackBerry developer after reading this one chapter; we simply want to give you the knowledge of the tools you need to develop a BlackBerry application. Of the other platforms discussed in this book, BlackBerry is the oldest but not necessarily the most mature. Over the past few years BlackBerry has been struggling to keep its dominance in the mobile device world, and in doing so has changed the hardware and development platforms in which applications can be created. This has created fragmentation of the BlackBerry platform, and has caused new mobile developers a great deal of grief when researching what languages and tools to use when creating a native BlackBerry application.

Because of this fragmentation of the platform (along with a few other issues you will discover as you read through this chapter), we find BlackBerry to be the most difficult platform for which to develop mobile apps. The goal of this chapter, then, is to help you understand what exactly you are getting yourself into if you have to create a BlackBerry app. This chapter explores the two recommended development paths from Research In Motion (Java and WebWorks) used to create BlackBerry applications.
