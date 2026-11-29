
```
MapType.ValueChanged += delegate
{
    if (MapType.SelectedSegment == 0)
        Map.MapType = MKMapType.Standard;
    else if (MapType.SelectedSegment == 1)
        Map.MapType = MKMapType.Satellite;
    else if (MapType.SelectedSegment == 2)
        Map.MapType = MKMapType.Hybrid;
};
Map.ShowsUserLocation = true;
Map.MapType = MonoTouch.MapKit.MKMapType.Standard; // Hybrid | Satellite
Map.Region = new MKCoordinateRegion (
    new CLLocationCoordinate2D(37.331689, -122.030731),
    new MKCoordinateSpan(0.5, 0.5));
Map.ZoomEnabled = true; // false=cannot zoom
Map.ScrollEnabled = true; // false=cannot scroll
Map.UserInteractionEnabled = true; // false=cannot even click on pin
window.MakeKeyAndVisible ();
return true;
}
}
```

![](img/8f0825854326e68f873b72966000c7ec_186_0.png)

## Annotating the Map

Adding pin markers to the map requires creating and adding MKAnnotations to the MKMapView. When using the MapKit framework from Objective-C, MKAnnotation is a protocol — a similar concept to interfaces in C# except that protocols can have optional members. In MonoTouch, protocols like MKAnnotation are modeled as abstract classes to be implemented in your application. In the case of MKAnnotation three properties are required: Coordinate, Title, and Subtitle. The subclass in Listing 7-6 adds private backing variables and a constructor to set them; however, other implementations could vary.

### LISTING 7-6: MKAnnotation subclass (Mapping04/Main.cs)

```
public class MyAnnotation : MKAnnotation
{
    private CLLocationCoordinate2D coordinate;
    private string title, subtitle;
    public override CLLocationCoordinate2D Coordinate
    {
        get { return coordinate; }
    }
    public override string Title
    {
        get { return title; }
    }
    public override string Subtitle
    {
        get { return subtitle; }
    }
    public MyAnnotation (CLLocationCoordinate2D l, string t, string s)
    {
        coordinate = l;
        title = t;
        subtitle = s;
    }
}
```

To try out MyAnnotation create a new MonoTouch application Mapping04 (which has been updated for this use), use Interface Builder to draw the controls in Figure 7-12, and connect the outlets for the MKMapView and two UIButtons.

Add the code from Listing 7-7 to Main.cs and include the MyAnnotation class where the // TODO: comment indicates. The key elements of the code are:

- A list of MyAnnotation objects is hardcoded to be used in the application. This list could be the result of a web-service call, a custom set of data in your application, or any other source of location data you can find.
- AddButton.TouchUpInside calls Map.AddAnnotationObject(), which results in the pin appearing on the map.
- CenterButton.TouchUpInside calls Map.SetCenterCoordinate(), which moves the map to show the pin in the center. The second parameter causes the change to be animated; if set to false the map just re-draws at the new location.

Map.GetViewForAnnotation allows the pin and associated callout to be customized before appearing on the map. Notice how this delegate is assigned with an equals sign rather than attached with plus-equals like the button delegates. This is an important distinction: GetViewForAnnotation is a property of the MKMapView class and not an event.

![](img/8f0825854326e68f873b72966000c7ec_188_0.png)

### FIGURE 7-12

### LISTING 7-7: Annotating the map (Mapping04/Main.cs)

```
public partial class AppDelegate : UIApplicationDelegate
{
    // This method is required in iPhoneOS 3.0
    public override void OnActivated (UIApplication application) {}
    List<MyAnnotation> pins = new List<MyAnnotation>();
    public override bool FinishedLaunching (UIApplication a, NSDictionary o)
    {
        MapType.ValueChanged += delegate
        {
            if (MapType.SelectedSegment == 0)
                Map.MapType = MKMapType.Standard;
            else if (MapType.SelectedSegment == 1)
                Map.MapType = MKMapType.Satellite;
            else if (MapType.SelectedSegment == 2)
                Map.MapType = MKMapType.Hybrid;
        };
        int pinCount = 0;
        // initialize Pins collection
        pins.Add(new MyAnnotation(new CLLocationCoordinate2D(37.2, -122.4)
        , "Annotation #1", "Red pin"));
        pins.Add(new MyAnnotation(new CLLocationCoordinate2D(37.6, -122.2)
        , "Annotation #2", "Red pin"));
        pins.Add(new MyAnnotation(new CLLocationCoordinate2D(37.4, -122.0)
        , "Annotation #3", "Red pin"));
        AddButton.TouchUpInside += delegate
        { // Add a pin
            if (pinCount < pins.Count)
                Map.AddAnnotationObject(pins[pinCount++]);
        };
        CenterButton.TouchUpInside += delegate
        { // navigate to pin location
            if (pinCount > 0)
                Map.SetCenterCoordinate(pins[pinCount - 1].Coordinate, true);
        };
        Map.GetViewForAnnotation = delegate
        (MKMapView mapView, NSObject annotation)
        {
            if (annotation is MKUserLocation) return null; // line 1
            var mapAnnotation = (MyAnnotation)annotation; // line 2
            var pinView = new MKPinAnnotationView(mapAnnotation, "mypin"); // line 3
            pinView.AnimatesDrop = true; // line 4
            pinView.CanShowCallout = true;
            //TODO: Add callouts here later
            //TODO: add pin color customisation here later
            return pinView; // line 8
        };
        Map.Region = new MKCoordinateRegion (
            new CLLocationCoordinate2D (37.331689, -122.030731)
            , new MKCoordinateSpan (0.5, 0.5));
        Map.UserLocation.Title = "You are here";
        Map.UserLocation.Subtitle = "Location of your device";
        window.MakeKeyAndVisible ();
        return true;
    }
    //TODO: MyAnnotation class goes here (Listing 7-6)
}
```

The annotation (or callout) is added by the call to `Map.AddAnnotationObject()`. `Map.GetViewForAnnotation` usually gets called soon after — it is executed every time an annotation *becomes visible* on the map in order for the relevant `View` object to be fetched so that the annotation can be placed within it. Here are some important features of the `GetViewForAnnotation` method to review:

- Line 1 returns immediately if the `annotation` parameter is of type `MKUserLocation`. This is because the method is called for *every* annotation added to the map, including the Current Location marker, which you do not want to customize.
- Line 2 casts the `annotation` parameter to a subclass of `MKAnnotation`. This is important because the type of the parameter is `NSObject`, which does not allow you to access any of the `MKAnnotation` properties required to customize the pin.
- Line 3 creates a new instance of `MKPinAnnotationView` passing the `MyAnnotation` class to provide the callout text and location information. The second parameter "mypin" is for re-using objects to save memory, which is discussed in more detail later in the chapter.
- `AnimatesDrop` determines whether the pin “drops” from the top of the screen onto the map, or just appears in place.
- `CanShowCallout` determines whether a callout appears when the pin is touched. If this is `false` the callout won’t appear, even if it has been created.
- Line 8 returns `MKPinAnnotationView` to be added to the `MKMapView`.

The finished application in Figure 7-13 shows an annotation with its callout displayed.

![](img/8f0825854326e68f873b72966000c7ec_190_0.png)

### FIGURE 7-13

> Objective-C doesn’t have the same event concept that .NET does, which is why the iPhone SDK uses the delegate class pattern to provide a mechanism to “call back” into your code. The delegate pattern has been used a number of times in this chapter for CoreLocation functionality.
>
> Early versions of MonoTouch also required MKMapKit to use a subclass of MKMapViewDelegate to handle methods like GetViewForAnnotation and RegionDidChange; however, this pattern is unfamiliar to C# programmers. The MonoTouch team is gradually making the Objective-C APIs more .NET-like by exposing .NET events and properties in place of the delegate classes.
>
> The result is the GetViewForAnnotation delegate in this example — much easier to use because no additional classes are required. The MKMapView.Delegate = MKMapViewDelegate subclass approach still works, but offers no advantage over the neater C# syntax.
>
> Over time it is likely that other areas of the iPhone SDK that use delegates will be similarly “improved” in MonoTouch by the addition of C# events.
