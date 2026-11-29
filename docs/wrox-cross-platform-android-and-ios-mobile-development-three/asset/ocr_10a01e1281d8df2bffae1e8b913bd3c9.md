# LISTING 7-12: Geocoding (Mapping06\Main.cs)

```
public partial class AppDelegate : UIApplicationDelegate
{
    // This method is required in iPhoneOS 3.0
    public override void OnActivated (UIApplication application) {}
    // http://code.google.com/apis/maps/signup.html
    public static string GoogleMapsKey = "YOU_MUST_OBTAIN_A_KEY_TO_PASTE_HERE";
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
        Map.MapType = MonoTouch.MapKit.MKMapType.Standard; // Hybrid | Satellite
        Map.Region = new MKCoordinateRegion(
            new CLLocationCoordinate2D(37.331689, -122.030731)
            , new MKCoordinateSpan(0.5, 0.5));
        Map.GetViewForAnnotation = delegate
        (MKMapView mapView, NSObject annotation)
        {
            if (annotation is MKUserLocation) return null;
            var mapAnnotation = (MyAnnotation)annotation;
            var pinView = mapView.DequeueReusableAnnotation ("search");
            if (pinView == null)
            { // create new view
                pinView = new MKPinAnnotationView(mapAnnotation, "search");
            }
            else
            { // re-use view, with new annotation
                annView.Annotation = annotation;
            }
            pinView.AnimatesDrop = true;
            pinView.PinColor = MKPinAnnotationColor.Red;
            pinView.CanShowCallout = true;
            return annView;
        };
        Search.Delegate = new MySearchBarDelegate(this);
        window.MakeKeyAndVisible ();
        return true;
    }
    // MKAnnotation from Listing 7-6
    // SearchBarDelegate from Listing 7-11...
}
```