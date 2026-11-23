
```
xmlns:android="http://schemas.android.com/apk/res/android"
android:orientation="vertical"
android:layout_width="fill_parent"
android:layout_height="fill_parent" >
<TextView
    android:id="@+id/myLocationText"
    android:layout_width="fill_parent"
    android:layout_height="wrap_content"
    android:text="@string/hello"
/>
<com.google.android.maps.MapView
    android:id="@+id/myMapView"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:clickable="true"
    android:apiKey="myMapKey"
/>
</LinearLayout>
```

![](img/5eb9f29342b60beb1c2227e9ed685767_299_0.png)

FIGURE 8-5

- Running the application now should display the original geolocation text with a MapView beneath it, as shown in Figure 8-5.

- Configure the Map View and store a reference to its MapController as an instance variable. Set up the Map View display options to show the satellite and Street View and zoom in for a closer look.

```
MapController mapController;

@Override
public void onCreate(Bundle savedInstanceState)
{
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main);

    // Get a reference to the MapView
    MapView myMapView = (MapView)findViewById(R.id.myMapView);
    // Get the Map View's controller
    MapController myMapController = myMapView.getController();

    // Configure the map display options
    myMapView.setSatellite(true);
    myMapView.setStreetView(true);
    myMapView.displayZoomControls(false);

    // Zoom in
    myMapController.setZoom(17);

    LocationManager locationManager;
    String context = Context.LOCATION_SERVICE;
    locationManager = (LocationManager)getSystemService(context);

    Criteria criteria = new Criteria();
    criteria.setAccuracy(Criteria.ACCURACY_FINE);
    criteria.setAltitudeRequired(false);
    criteria.setBearingRequired(false);
    criteria.setCostAllowed(true);
    criteria.setPowerRequirement(Criteria.POWER_LOW);
    String provider = locationManager.getBestProvider(criteria, true);

    Location location =
        locationManager.getLastKnownLocation(provider);

    updateWithNewLocation(location);

    locationManager.requestLocationUpdates(provider, 2000, 10,
        locationListener);
}
```

- The final step is to modify the updateWithNewLocation method to re-center the map on the current location using the Map Controller.

```
private void updateWithNewLocation(Location location) {
    String latLongString;
    TextView myLocationText;
    myLocationText = (TextView) findViewById(R.id.myLocationText);
    String addressString = "No address found";

    if (location != null) {
        // Update the map location.
        Double geoLat = location.getLatitude() * 1E6;
        Double geoLng = location.getLongitude() * 1E6;
        GeoPoint point = new GeoPoint(geoLat.intValue(),
            geoLng.intValue());

        mapController.animateTo(point);
    }

    double lat = location.getLatitude();
    double lng = location.getLongitude();
    latLongString = "Lat: " + lat + "\nLong: " + lng;

    double latitude = location.getLatitude();
    double longitude = location.getLongitude();

    Geocoder gc = new Geocoder(this, Locale.getDefault());
    try {
        List<Address> addresses = gc.getFromLocation(latitude, longitude, 1);
        StringBuilder sb = new StringBuilder();
        if (addresses.size() > 0) {
            Address address = addresses.get(0);

            for (int i = 0; i < address.getMaxAddressLineIndex(); i++)
                sb.append(address.getAddressLine(i)).append("\n");
            sb.append(address.getLocality()).append("\n");
            sb.append(address.getPostalCode()).append("\n");
            sb.append(address.getCountryName());
        }
        addressString = sb.toString();
    } catch (IOException e) {
    } else {
    latLongString = "No location found";
    }
    myLocationText.setText("Your Current Position is:\n" +
    latLongString + "\n" + addressString);
}
```

All code snippets in this example are part of the Chapter 8 Where Am I? project, available for download at Wrox.com.

## Creating and Using Overlays

Overlays enable you to add annotations and click handling to MapViews. Each Overlay lets you draw 2D primitives, including text, lines, images, and shapes, directly onto a canvas, which is then overlaid onto a Map View.

You can add several Overlays onto a single map. All the Overlays assigned to a Map View are added as layers, with newer layers potentially obscuring older ones. User clicks are passed through the stack until they are either handled by an Overlay or registered as clicks on the Map View itself.

### Creating New Overlays

Each Overlay is a canvas with a transparent background that is layered onto a Map View and used to handle map touch events.

To add a new Overlay create a new class that extends Overlay. Override the draw method to draw the annotations you want to add, and override onTap to react to user clicks (generally made when the user taps an annotation added by this Overlay).

Listing 8-8 shows the framework for creating a new Overlay that can draw annotations and handle user clicks.

### LISTING 8-8: Creating a new Overlay

```
import android.graphics.Canvas;
import com.google.android.maps.MapView;
import com.google.android.maps.Overlay;

public class MyOverlay extends Overlay {
@Override
public void draw(Canvas canvas, MapView mapView, boolean shadow) {
if (shadow == false) {
[ ... Draw annotations on main map layer ... ]
} else {
[ ... Draw annotations on the shadow layer ... ]
}
}

@Override
public boolean onTap(GeoPoint point, MapView mapView) {
// Return true if screen tap is handled by this overlay
return false;
}
}
```

## Introducing Projections

The canvas used to draw Overlay annotations is a standard Canvas that represents the visible display surface. To add annotations based on physical locations, you need to convert between geographical points and screen coordinates.

The `Projection` class lets you translate between latitude/longitude coordinates (stored as `GeoPoints`) and x/y screen pixel coordinates (stored as `Points`).

A map's projection may change between subsequent calls to draw, so it's good practice to get a new instance each time. Get a Map View's Projection by calling `getProjection`.

```
Projection projection = mapView.getProjection();
```

Use `fromPixel` and `toPixel` methods to translate from GeoPoints to Points and vice versa.

For performance reasons, you can best use the `toPixel` Projection method by passing a Point object to be populated (rather than relying on the return value), as shown in Listing 8-9.

![](img/5eb9f29342b60beb1c2227e9ed685767_302_0.png)

### LISTING 8-9: Using map projections

```
Point myPoint = new Point();
// To screen coordinates
projection.toPixels(geoPoint, myPoint);
// To GeoPoint location coordinates
projection.fromPixels(myPoint.x, myPoint.y);
```

## Drawing on the Overlay Canvas

You handle Canvas drawing for Overlays by overriding the Overlay's `draw` handler.

The passed-in Canvas is the surface on which you draw your annotations, using the same techniques introduced in Chapter 4 for creating custom user interfaces for Views. The Canvas object includes the methods for drawing 2D primitives on your map (including lines, text, shapes, ellipses, images, etc.).

Use Paint objects to define the style and color.

Listing 8-10 uses a Projection to draw text and an ellipse at a given location.

![](img/5eb9f29342b60beb1c2227e9ed685767_302_1.png)

### LISTING 8-10: A simple Map Overlay

```
@Override
public void draw(Canvas canvas, MapView mapView, boolean shadow) {
    Projection projection = mapView.getProjection();

    Double lat = -31.960906*1E6;
    Double lng = 115.844822*1E6;
    GeoPoint geoPoint = new GeoPoint(lat.intValue(), lng.intValue());
    if (shadow == false) {
        Point myPoint = new Point();
        projection.toPixels(geoPoint, myPoint);
    }
// Create and setup your paint brush
Paint paint = new Paint();
paint.setARGB(250, 255, 0, 0);
paint.setAntiAlias(true);
paint.setFakeBoldText(true);
// Create the circle
int rad = 5;
RectF oval = new RectF(myPoint.x-rad, myPoint.y-rad,
    myPoint.x+rad, myPoint.y+rad);
// Draw on the canvas
canvas.drawOval(oval, paint);
canvas.drawText("Red Circle", myPoint.x+rad, myPoint.y, paint);
}
```

### LISTING 8-10 (continued)

> For more advanced drawing features see Chapter 11, where gradients, strokes, and filters are introduced.

## Handling Map Tap Events

To handle map taps (user clicks), override the onTap event handler within the Overlay extension class.

The onTap handler receives two parameters:

- A GeoPoint that contains the latitude/longitude of the map location tapped
- The MapView that was tapped to trigger this event

When you are overriding onTap, the method should return true if it has handled a particular tap and false to let another Overlay handle it, as shown in Listing 8-11.

### LISTING 8-11: Handling map-tap events

```
@Override
public boolean onTap(GeoPoint point, MapView mapView) {
    // Perform hit test to see if this overlay is handling the click
    if (...) { ... execute hit test ... } {
    ...
    return true;
    }
}
```
