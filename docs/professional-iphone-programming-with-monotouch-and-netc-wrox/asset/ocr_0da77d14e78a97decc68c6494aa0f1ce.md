Map_GetViewForAnnotation allows the pin and associated callout to be customized before appearing on the map. Notice how this delegate is assigned with an equals sign rather than attached with plus-equals like the button delegates. This is an important distinction: GetViewForAnnotation is a property of the MKMapView class and not an event.

Two UserLocation properties are customized, changing the text that appears when you touch the blue Current Location marker.

![](bbox=[0.15, 0.23, 0.87, 0.71])

```
LISTING 7-7: Annotating the map (Mapping04/Main.cs)
public partial class AppDelegate : UIApplicationDelegate
{
    // This method is required in iPhoneOS 3.0
    public override void OnActivated (UIApplication application) {
        List<MyAnnotation> pins = new List<MyAnnotation>();
    }
    public override bool FinishedLaunching (UIApplication a, NSDictionary o)
    {
```