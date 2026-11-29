# LISTING 9-3: Determining device orientation

```
void HandleOrientationTouchUpInside (object sender, EventArgs e)
{
    if ( UIDevice.CurrentDevice.GeneratesDeviceOrientationNotifications == true )
    {
        OrientationLabel.Text = UIDevice.CurrentDevice.
            GeneratesDeviceOrientationNotifications.ToString() +
            ": " + UIDevice.CurrentDevice.Orientation.ToString();
    }
}
```

Found in the DeviceSupport/Main.cs file of the download

Once it is determined that the device orientation notifications are on, the current device orientation is retrieved. In this case, it is displayed to the user.

# Determining Event-Based Orientation

The more interesting situation is when the device's orientation change notification is turned on. Once the orientation change notification is turned on, an application can monitor for events through the UIDeviceOrientationDidChangeNotification. See Listing 9-4.

# LISTING 9-4: Handling orientation change notifications

```
NSNotificationCenter.DefaultCenter.
    AddObserver ("UIDeviceOrientationDidChangeNotification",
    delegate {
        OrientationLabel.Text =
        UIDevice.CurrentDevice.Orientation.ToString(); });
```

Found in the DeviceSupport/Main.cs file of the download

In this short code example, whenever a device orientation change occurs, a message is put on the label, so that the change can be communicated to the user. Figure 9-3 shows the output of event-based orientation.

The next step in this process is to actually do something with this change in the application. When the orientation of the iPhone changes, the application may need to change. This is done by overriding the ShouldAutorotateToInterfaceOrientation method to return true. This method is overridden on the view controller that is showing the current data.

```
public override bool ShouldAutorotateToInterfaceOrientation
    (UIInterfaceOrientation toInterfaceOrientation)
{
    return(true);
}
```

![](bbox=[0.85, 0.69, 0.92, 0.91])

FIGURE 9-3