# LISTING 7-3 (continued)

```
{
var latLong = Math.Round(newLocation.Coordinate.Latitude,4)
+ "," + Math.Round(newLocation.Coordinate.Longitude,4);
app.AccuracyLabel.Text = latLong;
app.AccuracyLabel.Text = newLocation.HorizontalAccuracy.ToString();
app.TimestampLabel.Text = newLocation.Timestamp.ToString();
var dist = 0.0;
if (oldLocation != null)
{
dist = Math.Round(newLocation.DistanceFrom(oldLocation),1);
}
var text = "Location: " + latLong + Environment.NewLine;
text += "Accuracy: " + newLocation.HorizontalAccuracy
+ Environment.NewLine;
text += dist + "m from last reading" + Environment.NewLine;
text += newLocation.Timestamp + Environment.NewLine;
text += "___________"+ Environment.NewLine;
app.HistoryText.Text += text;
}
public override void UpdatedHeading
(CLLocationManager locManager, CLHeading newHeading)
{
app.HeadingLabel.Text = newHeading.TrueHeading.ToString();
app.AccuracyLabel2.Text = Math.Round
(newHeading.HeadingAccuracy,2).ToString();
}
public override void Failed (CLLocationManager locManager, NSError e)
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

The code for the AppDelegate class is shown in Listing 7-4; in addition to the button TouchUpInside handlers that can be used to start and stop location updates there are additional lines setting the DesiredAccuracy, DistanceFilter, and HeadingFilter properties.