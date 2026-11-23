# LISTING 7-4: Start and stop location updates (Mapping02/Main.cs)

```
public partial class AppDelegate : UIApplicationDelegate
{
    public override void OnActivated (UIApplicationDelegate
    CLLocationManager locationMgr;
    public override bool FinishedLaunching (UIApplication a, NSDictionary o)
    {
        StartButton.TouchUpInside += delegate
        {
            locationMgr.StartUpdatingLocation();
            if (locationMgr.HeadingAvailable)
            {
                locationMgr.StartUpdatingHeading();
            }
            StopButton.Hidden = false; StartButton.Hidden = true;
        };
        StopButton.TouchUpInside += delegate
        {
            locationMgr.StopUpdatingLocation();
            if (locationMgr.HeadingAvailable)
            {
                locationMgr.StopUpdatingHeading();
            }
            StopButton.Hidden = true; StartButton.Hidden = false;
        };
        locationMgr = new CLLocationManager();
        locationMgr.DesiredAccuracy = 10;
        locationMgr.DistanceFilter = 10;
        locationMgr.ReadingFilter = 1;
        locationMgr.Delegate = new MyLocationManagerDelegate(this);
        window.MakeKeyAndVisible ();
        return true;
    } // Delegate goes here
}
```

The output in the simulator is shown in Figure 7-9. Because the simulator only returns the same location data, this example works much better on a real device. Try changing the DesiredAccuracy and DistanceFilter values to see how the frequency and accuracy of the data is affected.

This example highlights one of the problems with using location data — the varying accuracy of readings and how your application would interpret them. Notice the code that reports distance using newLocation.DistanceFrom(oldLocation), which calculates and displays the distance in meters between this location and the last recorded location. Intuitively that might sound like an easy way to track the distance that a user has traveled (for example, how far they have walked or driven) while your application is running.

![](bbox=[0.66, 0.62, 0.93, 0.93])

FIGURE 7-9