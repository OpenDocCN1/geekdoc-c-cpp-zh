
## Colorful Annotations

The color of the pin associated with the MKAnnotation can also be customized with three small updates to the code. First, add a Color property to your MKAnnotation subclass with the following code:

```csharp
public class MyAnnotation : MKAnnotation
{
    private MKPinAnnotationColor color;
    public override MKPinAnnotationColor Color
    {
        get { return color; }
    }
    public MyAnnotation (CLLocationCoordinate2D l, string t, string s,
        MKPinAnnotationColor c)
    {
        coordinate = l;
        title = t;
        subtitle = s;
        color = c;
    }
}
```

Then initialize the example pins with a color value — currently only three colors are supported in the MKPinAnnotationColor enumeration: Purple, Green and Red.

```csharp
pins.Add(new MyAnnotation(new CLLocationCoordinate2D(37.2, -122.4),
    "Annotation #1", "Purple pin", MKPinAnnotationColor.Purple));
pins.Add(new MyAnnotation(new CLLocationCoordinate2D(37.6, -122.2),
    "Annotation #2", "Green pin", MKPinAnnotationColor.Green));
pins.Add(new MyAnnotation(new CLLocationCoordinate2D(37.4, -122.0),
    "Annotation #3", "Red pin", MKPinAnnotationColor.Red));
```

Finally, set the color in the GetViewForAnnotation delegate and the code should now display three different colored pins on the map.

```csharp
pinView.PinColor = mapAnnotation.Color;
```

## Better Performing Annotations

The preceding example adds only three annotations to the map so it is unlikely to cause memory pressure or performance issues. However, some applications will use dozens or hundreds of annotations and in those cases you don't want to create that many views if only a small portion appear on-screen at any one time.

MapKit provides for this by calling Map.GetViewForAnnotation only when an annotation is required to appear on-screen. If your data contains a large number of annotations you can safely add them all to the MKMapView — only it attempts to render them as required (that is, their Coordinate falls within the current MKMapRegion). As the map is panned and zoomed some annotations will go out of view as others come into view — MapKit also provides a facility to re-use MKPinAnnotationViews (in much the same way as table cells are re-used by UITableView in Chapter 6; and similar to virtualized list controls in Windows Presentation Foundation).

The updated GetViewForAnnotation code in Listing 7-9 shows how this works.

![](img/8b5a616556444d23bb432b7d662a9d57_196_0.png)

### Listing 7-9: Reusable annotations in GetViewForAnnotation (Mapping05/Main.cs)

```csharp
Map.GetViewForAnnotation = delegate
    {
    if (annotation is MKUserLocation) return null; // line 1
    MyAnnotation ma = annotation as MyAnnotation; // line 2
    var pinView=mapView.DequeueReusableAnnotation("mypin"); // line 3
    if (pinView == null) // line 4
    { // new object with same identifier, passing in the annotation
    pinView = new MKPinAnnotationView(ma, "mypin"); // line 5
    }
    else
    { // re-use MKPinAnnotationView with 'mypin' identifier
    pinView.Annotation = annotation; // line 7
    }
    pinView.AnimatesDrop = true; // line 8
    pinView.CanShowCallout = true;
    pinView.PinColor = ma.Color;
    return pinView;
    };
```

Changes from the previous implementation of GetViewForAnnotation are:

- Line 3 shows DequeueReusableAnnotation requesting an existing MKPinAnnotationView from the MKMapView unused object queue, using the identifier “mypin”.
- Line 5 shows the creation of a new object if null was returned (meaning there was no object to reuse). The reuseIdentifier “mypin” is passed to the new object: This is how the MKMapView distinguishes different types of views in the unused object queue.
- Line 7 shows the annotation to be displayed being assigned to a re-used view object.
- Lines 8, 9, and 10 set properties on the View before it is returned to the map for display.

To conform to Apple’s Human Interface Guidelines most mapping applications use the standard MKPinAnnotationView to place markers, which means you can use a single re-use identifier to retrieve those objects from the queue. If you create your own subclasses of MKAnnotationView, you should use different reuseIdentifier strings for each different type of view, otherwise you might get unexpected results. The code would check some property of the annotation to see what view is required and then call DequeueReusableAnnotation with the correct reuseIdentifier before trying to create the object.

## Using the Geocoding Feature

Geocoding functionality is not directly provided by any of the built-in frameworks but is a very useful feature of location-aware applications. One of the great advantages of MonoTouch is the vast array of existing .NET code and samples that you can bring to the iPhone OS. The simple Geocoder class in Listing 7-9 uses a number of familiar .NET libraries such as System.Xml, System.IO, and System.Net.

To implement the geocoding sample, create a new MonoTouch iPhone application Mapping06 and add the code from Listing 7-10 to a new C# file Geocoder.cs.

### Listing 7-10: Geocoding an address with the Google Maps API (Mapping06Geocoder.cs)

```csharp
/// <summary>
// Documentation for the service
// http://code.google.com/apis/maps/documentation/geocoding/
// </summary>
public class Geocoder
{
    /// <summary>
    // Sign up for a Google Maps key to pass in
    // http://code.google.com/apis/maps/signup.html
    // </summary>
    public string GeocoderKey
    {
        set { _GoogleMapsKey = value; }
    }

    private string _GoogleMapsKey = "";
    private string xmlString = "";
    public bool LocateGoogle(string query, out CLLocationCoordinate2D result)
    {
        string url = "http://maps.google.com/maps/geo?q={0}&output=xml&key="
            + _GoogleMapsKey;
        url = String.Format(url, query);
        XmlNodeList coords = null;
        result = new CLLocationCoordinate2D(0, 0);
        try
        {
            xmlString = GetUrl(url);
            XmlDocument xd = new XmlDocument();
            xd.LoadXml(xmlString);
            XmlNamespaceManager nsm = new XmlNamespaceManager(xd.NameTable);
            coords = xd.GetElementsByTagName("coordinates")[0];
        }
        catch { }
        string gl = "";
        if (coords != null)
        {
            string[] coordinateArray = coords.InnerText.Split(',');
            if (coordinateArray.Length > 2)
            {
                result = new CLLocationCoordinate2D(
                    Convert.ToDouble(coordinateArray[1].ToString()),
                    Convert.ToDouble(coordinateArray[0].ToString()));
                return true;
            }
        }
        return false;
    }
    private static string GetUrl(string url)
    {
        string result = string.Empty;
        System.Net.WebClient Client = new WebClient();
        using (Stream stm = Client.OpenRead(url))
        {
            StreamReader sr = new StreamReader(stm);
            result = sr.ReadToEnd();
        }
        return result;
    }
}
```

To build the user interface add a UISearchBar and MKMapView to MainWindow.xib using Interface Builder (see Figure 7-17) and create the necessary outlets.

![](img/8b5a616556444d23bb432b7d662a9d57_198_0.png)

### Figure 7-17

Like CLLocationManager the search bar requires a delegate subclass to handle events that it generates. Listing 7-11 is not a complete implementation of the UISearchBarDelegate but it implements the necessary behavior to enable searching the map. It uses the custom Geocoder (Listing 7-10) to retrieve a latitude/longitude from Google's web service, and uses the MyAnnotation subclass from Listing 7-6 to add the location to the map. Once the Geocoder class returns a location you center the map on that location and add an annotation to mark the spot.

![](img/8b5a616556444d23bb432b7d662a9d57_199_0.png)

### Listing 7-11: Basic UISearchBarDelegate (Mapping06/Main.cs)

```csharp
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
