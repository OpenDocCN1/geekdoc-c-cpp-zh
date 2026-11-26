# FIGURE 17.1 Adding a reference to the System.Device library.

![](bbox=[0.31, 0.11, 0.84, 0.45])

The first event we'll tap into is StatusChanged. A new event method will need to be created to correspond with the name of the method passed to this new event object. In this case, the example is using a string called statusText, which can be printed out from the main Draw() call. Optionally, a programmer-defined status could be set here and used elsewhere in the game:

```
watcher.StatusChanged += new EventHandler<
    <GeoPositionStatusChangedEventArgs>(watcher_StatusChanged);

void watcher_StatusChanged(object sender,
    GeoPositionStatusChangedEventArgs e)
{
    switch (e.Status)
    {
        case GeoPositionStatus.Disabled:
            statusText += "Location service has been disabled\n";
            break;
        case GeoPositionStatus.Initializing:
            statusText += "Location service is initializing\n";
            break;
        case GeoPositionStatus.NoData:
            statusText += "Location service is not returning any data\n";
            break;
        case GeoPositionStatus.Ready:
            statusText += "Location service is receiving data\n";
            break;
    }
}
```