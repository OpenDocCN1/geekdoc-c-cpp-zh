# MapView

The MapView is the view that displays the map in TrackLocationActivity. The layout for the activity includes <com.google.android.maps.MapView element with an android:apiKey attribute (see Listing 3-7). The API key attribute is necessary to use the map view. The key is generated from the certificate that is used to sign the APK for your app and can be obtained from the Google Maps external library homepage, which is located at http://code.google.com/android/add-ons/google-apis/maps-overview.html (see Listing 3-7).

# LISTING 3-7: TrackingLocationActivity layout

```
<com.google.android.maps.MapView
    android:id="@+id/mapView"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:clickable="true"
    android:apiKey="<app_api_key>"
    android:layout_alignParentTop="true"
    android:layout_above="@id/buttonsLayout" />
```

# OverlayItem

OverlayItem is an object that is drawn on the map. The overlay item is a container for the location data — latitude, longitude, and accuracy — that needs to be represented on the map.

The class PointOverlayItem extends OverlayItem and is used in the example app as a container for location information that is received from the Android location service. The implementation of PointOverlayItem is shown in Listing 3-8.

# LISTING 3-8: PointOverlayItem

![](bbox=[0.03, 0.58, 0.08, 0.65])

```
public class PointOverlayItem extends OverlayItem
{
    private float accuracy;

    public PointOverlayItem(double latitude, double longitude, float accuracy)
    {
        super(createGeoPoint(latitude, longitude),
        String.format("(%f, %f)", latitude, longitude),
        "");
        this.accuracy = accuracy;
    }

    private static GeoPoint createGeoPoint(double latitude, double longitude)
    {
        int e6Latitude = (int) (latitude * 1E6);
        int e6Longitude = (int) (longitude * 1E6);
        return new GeoPoint(e6Latitude, e6Longitude);
    }

    public float getAccuracy()
    {
    }
```