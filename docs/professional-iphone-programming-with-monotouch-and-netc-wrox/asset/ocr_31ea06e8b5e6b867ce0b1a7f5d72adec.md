# Showing a Map

The MKMapView control provides a sophisticated user interface to present mapping data on the device with no additional coding. Once the MKMapView control has been placed on a window in Interface Builder your application immediately has the ability to display, pan, and zoom Google Maps imagery and show the current location of the device (using CoreLocation of course).

The only caveat is that because the map images are downloaded from the Internet, using MKMapView requires a network connection (either cellular data or a wireless network). The client itself does cache images so when the device is offline it will show map data for the most recently viewed location, however new map data can’t be downloaded. This is of particular interest to applications on the iPod Touch, which are less likely to be constantly networked.

MKMapView has a number of properties that control how the user can interact with it.

+   UserInteractionEnabled: When set to false the map does not respond to any user input; it cannot be scrolled or zoomed and pins (including the current user location) will not show their callout when touched. This property overrides ZoomEnabled and ScrollEnabled.

+   ZoomEnabled: When false the user cannot pinch to zoom in or out of the map, although scrolling and pin callouts will still work.

+   ScrollEnabled: When false the user cannot scroll around the map (that is, cannot change the center point from whatever is set in code). Zooming and pin callouts will still work.

+   ShowUserLocation: This is a simple property that causes the map to display a blue dot (and “accuracy halo”) if the device location can be determined. The map will also be centered and zoomed to that location. It can be set via a checkbox in Interface Builder or programmatically set on the MKMapView instance.

+   MapType: This is an enumeration that defines the types of map imagery available for display; the same three options that Internet users have become familiar with using Google Maps:

+   Standard: Road map

+   Satellite: Aerial photographic images

+   Hybrid: Aerial images overlaid with roads and place names

The following MapKit example demonstrates these properties. Create a new MonoTouch application Mapping03 and use Interface Builder to drag an MKMapView and UISegmentedControl onto the window as shown in Figure 7-11.

Then add the code from Listing 7-5 to Main.cs to wire up the map type selection and set the properties just described.

```
LISTING 7-5: Simple map display (Mapping03.Main.cs)
public partial class AppDelegate : UIApplicationDelegate
{
 public override void OnActivated (UIApplication application)
 {
 public override bool FinishedLaunching (UIApplication a, NSDictionary o)
 {
```