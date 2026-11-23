Like CLLocationManager the search bar requires a delegate subclass to handle events that it generates. Listing 7-11 is not a complete implementation of the UISearchBarDelegate but it implements the necessary behavior to enable searching the map. It uses the custom Geocoder (Listing 7-10) to retrieve a latitude/longitude from Google's web service, and uses the MyAnnotation subclass from Listing 7-6 to add the location to the map. Once the Geocoder class returns a location you center the map on that location and add an annotation to mark the spot.

![](bbox=[0.05, 0.24, 0.08, 0.27])

# LISTING 7-1: Basic UISearchBarDelegate (Mapping06/Main.cs)

```
public class MySearchBarDelegate : UISearchBarDelegate
{
    private AppDelegate app;
    private MyAnnotation lastResult;
    public MySearchBarDelegate (AppDelegate a)
    {
        app = a;
    }
    public override void SearchButtonClicked (UISearchBar searchBar)
    {
        var g = new Geocoder(GoogleMapsKey);
        CLLocationCoordinate2D location;
        if (g.LocateGoogle(searchBar.Text, out location))
        {
            if (lastResult != null)
            {
                app.Map.RemoveAnnotation(lastResult);
                app.Map.SetCenterCoordinate(location,true);
                var pin = new MyAnnotation(
                    location
                    , searchBar.Text
                    , location.Latitude + "," + location.Longitude
                    );
                app.Map.AddAnnotationObject(pin);
                lastResult = pin;
            }
            else
            {
                using (var alert = new UIAlertView("Not found",
                    "No match found for " + searchBar.Text, null, "OK", null))
                {
                    alert.Show();
                }
            }
        }
    }
}
```

Type Listing 7-12 into Main.cs. Note that you must sign up for a Google Maps Key at http://code.google.com/apis/maps/signup.html to use this class. When you have received your Key, paste it into the relevant spot in the code.