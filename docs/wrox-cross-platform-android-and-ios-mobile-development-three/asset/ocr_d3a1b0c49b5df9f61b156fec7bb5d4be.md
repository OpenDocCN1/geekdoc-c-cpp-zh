# LISTING 7-1: CLLocationManagerDelegate subclass (Mapping01/Main.cs)

```
private class MyLocationManagerDelegate: CLLocationManagerDelegate
{
    private AppDelegate app;
    public MyLocationManagerDelegate (AppDelegate appd):base()
    {
        app = appd;
    }
    public override void UpdatedLocation (CLLocationManager locationMgr,
                                    CLLocation newLocation, CLLocation oldLocation)
    {
        app.LocationLabel.Text = newLocation.Coordinate.Latitude
            + ", " + newLocation.Coordinate.Longitude;
        app.AccuracyLabel.Text = newLocation.HorizontalAccuracy.ToString();
        app.TimestampLabel.Text = newLocation.Timestamp.ToString();
        locationMgr.StopUpdatingLocation(); // stop updating after the first time
        app.ActivityIndicator.StopAnimating();
        app.AddressButton.Hidden = false;
    }
    public override void UpdatedHeading (CLLocationManager locationMgr, CLHeading h)
    {
        app.HeadingLabel.Text = h.TrueHeading.ToString();
        locationMgr.StopUpdatingHeading();
        app.ActivityIndicator2.StopAnimating();
    }
    public override void Failed (CLLocationManager locationMgr, NSError e)
    {
        switch (e.Code)
        {
        case (int)CLError.LocationUnknown:
            app.LocationLabel.Text = "Failed to get location, still trying";
            break;
        case (int)CLError.Denied:
            locationMgr.StopUpdatingHeading ();
            app.ActivityIndicator.StopAnimating ();
            app.LocationLabel.Text = "Access to location denied. Stop trying.";
            break;
        case (int)CLError.Network:
            app.LocationLabel.Text = "Failed to get location, still trying";
            break;
        case (int)CLError.HeadingFailure:
            app.LocationLabel.Text =
                "Heading could not be determined (magnetic interference)";
            break;
        }
    }
}
```

This delegate class doesn't work without being assigned to a CLLocationManager and calling the StartUpdatingLocation() and StartUpdatingHeading() methods. Listing 7-2 shows how to do that — add the delegate code above where the //TODO: comment indicates.